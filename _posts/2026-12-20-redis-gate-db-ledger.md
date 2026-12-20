---
layout: post
title: "재고 관리로 알아보는 동시성 제어 6편"
category: engineering
tags: ["concurrency-control", "redis", "django"]
custom_js:
  - mermaid
---

[5편](/posts/waiting-queue-ticket-gate)에서는 DB 연결이 모자라서 DB 테이블로 입장 대기열을 만들었다. 번호표를 나눠 주고 입장 인원을 세는 `gate` 행 하나로 정원 90명을 지켰다. 문제는 폴링이었다. 기다리는 사람들이 자기 차례인지 계속 묻는데 실습 DB는 초당 약 12만 건에서 더 받지 못했다. 품절 뒤에도 질문은 DB까지 왔다.

이번에는 기다리는 사람을 100만 명으로 늘리고 그들이 묻는 숫자를 Redis로 옮겼다. 몇 번까지 들어갔는지, 몇 개 남았는지, 다음 번호가 몇인지 같은 숫자다. 같은 조회를 Redis는 초당 21.9만 건 받았고 조회 한 건에 쓴 서버 CPU는 PostgreSQL의 5분의 1이었다. 대신 [1편](/posts/stock-row-lock-experiments)의 문제가 다시 나왔다. Redis 명령 하나하나는 원자적이다. 그런데 남은 수를 읽고 판단해서 줄이는 일을 명령 두 개로 나누자 재고 1,000개에서 1,025개가 팔렸다. Redis가 아는 숫자는 DB와 어긋나기도 했다. 그래서 Redis는 관문으로만 쓰고 최종 기록은 DB에 남겼다. 이 설계에서 정할 것은 관문의 숫자가 틀릴 때 어느 쪽으로 틀리게 할지였다.

| 실험 | 결과 |
|---|---|
| 1. 같은 폴링 조회를 PostgreSQL과 Redis에 보내기, 연결 20개 | PostgreSQL은 초당 82,047건을 처리했고 건당 서버 CPU 18µs를 썼다. Redis는 초당 219,394건, 건당 3.8µs |
| 2. 재고 1,000개에 구매 시도 10만 번, 남은 수량을 Redis에서 줄이는 방법 네 가지 | 읽고 줄이면 1,025개가 팔렸다. `DECR`만 쓰면 1,000개는 맞았지만 값이 -99,000까지 내려가서 돌려받은 재고를 다시 팔지 못했다. Lua 스크립트와 `WATCH`는 정확했다. `WATCH`는 재시도가 16,235번 일어나 시간이 2.5~2.8배 걸렸다 |
| 3. 번호표 발급과 입장을 Redis로 옮기기 | 10만 명이 11만 번 눌러 번호 10만 개가 나왔다. 입장 작업 5개가 동시에 돌아도 주문 중 인원은 90명을 넘지 않았다 |
| 4. Redis와 DB가 어긋날 때, Django로 | Redis가 재시작하며 300개를 판 기록을 잃자 5,000명이 모두 DB까지 왔다. DB가 품절이라고 답할 때 관문을 닫자 749명으로 줄었다. 반대로 Redis에 재고를 117번 돌려주지 못하자 DB에 120개가 남았는데도 품절로 보였다 |

이 글에서는 이 네 가지를 redis-cli, redis-benchmark, pgbench, Django 코드로 재현하고 Redis와 DB에 각각 어떤 일을 맡길지 정리한다.

## 실험 환경

5편과 같은 PostgreSQL 18 컨테이너(`pg-lab`)와 Django 5.2 컨테이너를 쓰고 Redis 7.4 컨테이너(`redis-lab`)를 더했다. Redis는 설정 파일 없이 띄워서 기본값을 그대로 쓴다. Django에서는 redis-py 5.2로 Redis에 붙었다. Docker가 쓰는 VM은 CPU 2개, 메모리 4GB다.

5편에서는 pgbench를 DB와 같은 컨테이너에서 돌렸다. 이번에는 PostgreSQL과 Redis를 같은 조건에서 비교해야 해서 부하 도구를 별도 컨테이너에서 돌렸다. 요청은 Docker 네트워크를 건너가고 서버 컨테이너의 CPU 사용량은 부하 도구와 따로 잴 수 있다. 같은 폴링 조회가 5편의 약 12만 건보다 적게 나온 것은 이 차이 때문이다.

## 폴링이 묻는 숫자

5편의 폴링은 내 번호표의 상태를 DB에서 읽었다. 답을 정하는 값을 따져 보면 사람마다 다른 값은 내 번호 하나뿐이다. 나머지는 지금 몇 번까지 들어갔는지, 아직 재고가 남았는지처럼 모두가 같은 답을 받는 숫자 두 개다. 내 번호가 들어간 번호보다 작거나 같으면 입장이고 크면 그 차이가 내 앞에 남은 사람 수다. 남은 재고가 0이면 번호와 상관없이 품절이다.

모두가 같은 숫자를 읽는다면 DB에 묻지 않을 방법이 두 가지 있다. 하나는 웹 서버가 1초마다 DB에서 숫자를 한 번 읽어 메모리에 두고 폴링에 그 값으로 답하는 것이다. 읽기만 보면 이 방법이 가장 싸다. 그런데 이 숫자들은 쓰기도 한다. 번호를 하나씩 나눠 주고, 입장시킬 때마다 늘리고, 팔 때마다 줄인다. 웹 서버가 10대면 각자의 메모리에서 늘리고 줄일 수는 없다. 모든 서버가 함께 쓰고 늘리고 줄이는 연산이 겹치지 않는 저장소가 하나 필요하다. 그 자리에 Redis를 두었다.

Redis는 데이터를 메모리에 두는 키-값 서버다. 명령을 스레드 하나에서 하나씩 실행하므로 명령 하나는 다른 명령과 섞이지 않는다. `INCR`은 키의 숫자를 1 늘린 값을, `DECR`은 1 줄인 값을 돌려주고 `GET`은 값을 읽고 `MGET`은 여러 키를 한 번에 읽는다.

### PostgreSQL과 Redis에 같은 질문을 보내면

PostgreSQL에는 5편의 폴링 조회를 pgbench로, Redis에는 들어간 번호를 담은 키를 읽는 `GET`을 redis-benchmark로 보냈다. 둘 다 연결 20개로 쉬지 않고 보냈다.

```sh
pgbench -h pg-lab -U postgres -n -c 20 -j 2 -T 10 -f poll.sql shop
redis-benchmark -h redis-lab -c 20 -n 1000000 -q GET queue:admitted
```

<figure style="margin: 2rem 0;">
<svg viewBox="0 0 680 330" width="100%" role="img" aria-labelledby="poll-cmp-title poll-cmp-desc" xmlns="http://www.w3.org/2000/svg" style="display:block;height:auto;max-width:680px" font-family="Pretendard Variable, Pretendard, -apple-system, BlinkMacSystemFont, sans-serif">
<title id="poll-cmp-title">같은 폴링 조회를 PostgreSQL과 Redis에 보낸 결과</title>
<desc id="poll-cmp-desc">연결 20개로 쉬지 않고 보냈을 때 PostgreSQL은 초당 82,047건, Redis는 초당 219,394건을 처리했다. 100만 명이 5초마다 물으면 필요한 초당 20만 건 선을 Redis만 넘는다. 조회 한 건에 쓴 서버 CPU는 PostgreSQL 18마이크로초, Redis 3.8마이크로초다.</desc>
<rect x="0.5" y="0.5" width="679" height="329" fill="#090909" stroke="#303030"/>
<text x="24" y="40" fill="#f4f4f2" font-size="22" font-weight="600">같은 폴링 조회, 연결 20개</text>
<text x="24" y="80" fill="#858585" font-size="17">초당 처리한 조회</text>
<text x="24" y="114" fill="#f4f4f2" font-size="17">PostgreSQL</text>
<rect x="150" y="96" width="154.2" height="26" fill="#d27b7b"/>
<text x="312" y="115" fill="#f4f4f2" font-size="17">82,047</text>
<text x="24" y="150" fill="#f4f4f2" font-size="17">Redis</text>
<rect x="150" y="132" width="412.5" height="26" fill="#78b98c"/>
<text x="570" y="151" fill="#f4f4f2" font-size="17">219,394</text>
<line x1="526" y1="88" x2="526" y2="168" stroke="#f4f4f2" stroke-dasharray="4 4"/>
<text x="526" y="188" fill="#858585" font-size="15" text-anchor="middle">20만: 100만 명이 5초마다 물을 때</text>
<text x="24" y="232" fill="#858585" font-size="17">조회 한 건에 쓴 서버 CPU</text>
<text x="24" y="266" fill="#f4f4f2" font-size="17">PostgreSQL</text>
<rect x="150" y="248" width="425.4" height="26" fill="#d27b7b"/>
<text x="583" y="267" fill="#f4f4f2" font-size="17">18µs</text>
<text x="24" y="302" fill="#f4f4f2" font-size="17">Redis</text>
<rect x="150" y="284" width="89.3" height="26" fill="#78b98c"/>
<text x="247" y="303" fill="#f4f4f2" font-size="17">3.8µs</text>
</svg>
</figure>

| 연결 20개 | 처리한 조회 | 초당 | 서버 CPU 시간 | 건당 서버 CPU |
|---|---|---|---|---|
| PostgreSQL | 817,256건, 10초 | 82,047 | 14.82초 | 약 18µs |
| Redis | 1,000,000건, 4.6초 | 219,394 | 3.84초 | 약 3.8µs |

서버 CPU 시간은 서버 컨테이너가 측정 동안 쓴 CPU 시간을 cgroup에서 읽었다. PostgreSQL은 10초 동안 CPU 2개 중 1.5개를 썼다. Redis는 명령을 스레드 하나로 처리하므로 CPU 1개의 84%를 썼고 남은 CPU는 redis-benchmark가 썼다. 연결을 40개로 늘려도 PostgreSQL은 초당 79,450건, Redis는 초당 230,894건으로 거의 같았다.

Redis의 3.8µs 중 명령을 실행한 시간은 얼마 안 된다. `INFO commandstats`에 기록된 `GET`의 실행 시간은 건당 0.09µs였다. 나머지는 요청을 네트워크에서 읽고 답을 쓰는 데 들었다. 그래서 Redis도 이 VM에서 초당 약 22만 건에서 멈췄다. 100만 명이 5초마다 묻는 초당 20만 건을 겨우 받는 수준이다. Redis로 옮기면 받을 수 있는 폴링은 약 2.7배가 되지만 폴링 수 자체는 그대로다. 앞에서 말한 웹 서버 메모리 캐시는 여기서 다시 쓸모가 생긴다. 쓰기는 Redis에 하고 웹 서버는 Redis에서 1초에 한 번 읽어 둔 값으로 폴링에 답하면 Redis가 받는 읽기는 웹 서버 수 × 초당 1건이 된다. 이 방법은 이번에 돌려 보지 않았다.

## 남은 수량을 Redis에서 줄이기

폴링보다 먼저 옮길 숫자는 남은 재고다. 품절 뒤에도 요청이 DB까지 오는 것은 품절인지 아는 곳이 DB뿐이어서다. Redis에 `stock:1:left`라는 키로 남은 수량을 두고 주문 요청은 여기서 먼저 1을 줄인다. 줄이지 못하면 DB에 가지 않고 바로 품절을 돌려준다.

### 읽고 줄이면

가장 먼저 떠오르는 코드는 남은 수를 읽고 0보다 크면 줄이는 것이다. redis-cli 창 두 개로 재고 1개에 두 사람이 동시에 주문했다.

```text
1단계 - A창
SET stock:1 1
GET stock:1          -- "1"

2단계 - B창
GET stock:1          -- "1"

3단계 - A창
DECR stock:1         -- 0

4단계 - B창
DECR stock:1         -- -1
```

```mermaid
%%{init: {"themeVariables": {"noteBkgColor": "#171717", "noteTextColor": "#f4f4f2", "noteBorderColor": "#858585", "actorBkg": "#0b0b0b", "actorTextColor": "#f4f4f2", "actorBorder": "#d8d8d6", "signalColor": "#d8d8d6", "signalTextColor": "#f4f4f2"}, "sequence": {"width": 110, "actorMargin": 24, "messageFontSize": 15, "noteFontSize": 14, "actorFontSize": 15, "wrap": false}}}%%
sequenceDiagram
    accTitle: Redis에서 GET으로 읽고 DECR로 줄일 때 재고가 -1이 되는 순서
    accDescr: 재고는 1개다. A가 GET으로 1을 읽고 B도 GET으로 1을 읽는다. 둘 다 0보다 크다고 판단한다. A가 DECR해서 0이 되고 B가 DECR해서 -1이 된다. 명령 하나하나는 원자적이지만 읽기와 줄이기 사이에 다른 명령이 끼어들었다.

    participant A as 주문 A
    participant R as Redis
    participant B as 주문 B

    A->>R: 1. GET stock:1
    R-->>A: 1
    B->>R: 2. GET stock:1
    R-->>B: 1
    Note over A,B: 둘 다 남았다고 판단
    A->>R: 3. DECR stock:1
    R-->>A: 0
    rect rgba(210, 123, 123, 0.15)
    B->>R: 4. DECR stock:1
    R-->>B: -1
    end
```

1편에서 PostgreSQL로 처음 본 모양 그대로다. `GET`도 `DECR`도 각각은 원자적이다. 그런데 판단은 `GET`과 `DECR` 사이에 있었고 그 사이에 다른 클라이언트의 명령이 끼어들었다. Redis는 명령을 하나씩 처리할 뿐 명령 두 개를 묶어 주지는 않는다.

### 네 가지 방법을 10만 번으로

같은 일을 네 가지 방법으로 바꿔 가며 재고 1,000개에 구매 시도 10만 번을 스레드 50개로 보냈다. 방법마다 두 번씩 돌렸다.

| 방법 | 판 개수 | 끝난 뒤 남은 수 | 걸린 시간 |
|---|---|---|---|
| `GET`으로 읽고 0보다 크면 `DECR` | 1,020개 / 1,025개 | -20 / -25 | 1.75초 / 1.39초 |
| `DECR`만 하고 결과가 0 이상이면 성공 | 1,000개 | -99,000 | 1.26초 / 1.38초 |
| Lua 스크립트로 읽고 줄이기 | 1,000개 | 0 | 1.51초 / 1.66초 |
| `WATCH`로 읽고 `MULTI`/`EXEC`로 줄이기 | 1,000개 | 0 | 4.20초 / 4.15초, 재시도 16,235번 / 15,945번 |

읽고 줄이는 방법은 20~25개를 더 팔았다. Python 스레드는 GIL 때문에 한 번에 하나만 실행되므로 웹 서버 여러 대가 동시에 보낼 때보다 끼어들 틈이 적다. 그런데도 더 팔렸다.

`DECR`만 쓰는 방법은 판 개수가 정확했다. `DECR`은 줄인 뒤의 값을 돌려주므로 줄이는 일과 결과를 확인하는 일이 명령 하나에 들어 있다. 결과가 0 이상이면 내가 재고 하나를 가져간 것이고 음수면 늦은 것이다. 이 방법이 정확한 것은 판 개수뿐이었다. 실패한 99,000번도 값을 줄였기 때문에 끝난 뒤 값은 -99,000이다. 3편에서 결제에 실패하면 재고를 1 돌려줬다. 여기에 `INCR`로 1을 돌려주면 -98,999가 되고 다음 사람의 `DECR`은 -99,000을 받아 실패한다. 돌려받은 1개는 다시 팔리지 않는다.

```text
SET stock:1 -99000
INCR stock:1         -- -98999, 결제 실패로 1개를 돌려줬다
DECR stock:1         -- -99000, 다음 사람은 실패한다
```

### Lua 스크립트로 읽고 줄이기

남은 수를 확인하는 일과 줄이는 일을 Redis 안에서 한 번에 하려면 Lua 스크립트를 쓴다. `EVAL`로 보낸 스크립트는 Redis 안에서 실행되고 Redis는 스크립트 하나를 명령 하나처럼 다룬다. Redis 문서는 스크립트가 도는 동안 서버의 다른 작업이 모두 멈춘다고 설명한다. 그래서 스크립트 안의 `GET`과 `DECR` 사이에는 다른 명령이 끼어들 수 없다.

```lua
-- TAKE: 남았으면 1 줄이고 남은 수를, 없으면 -1을 돌려준다
local qty = tonumber(redis.call('GET', KEYS[1]))
if qty and qty > 0 then
  return redis.call('DECR', KEYS[1])
end
return -1
```

1편에서 재고를 지킨 조건부 `UPDATE ... WHERE qty > 0`과 같은 일을 한다. 조건을 확인하는 곳과 값을 바꾸는 곳이 같아서 확인한 조건이 바꾸는 순간까지 유지된다. 0에서 멈추므로 결제 실패로 `INCR`한 1개는 다음 사람이 가져간다.

```text
SET stock:1 0
INCR stock:1                       -- 1, 결제 실패로 1개를 돌려줬다
EVALSHA <TAKE의 SHA1> 1 stock:1    -- 0, 다음 사람이 가져갔다
EVALSHA <TAKE의 SHA1> 1 stock:1    -- -1, 품절
```

스크립트는 비싸지 않았다. redis-benchmark로 100만 번씩 보냈을 때 `DECR`은 초당 218,484건, 스크립트는 초당 227,894건으로 차이가 없었다. Redis 안에서 실행한 시간만 보면 `DECR`은 0.07µs, 스크립트는 0.98µs로 14배지만 둘 다 네트워크 처리 시간에 묻힌다. 다만 스크립트가 도는 동안 다른 모든 요청이 기다리므로 스크립트는 지금처럼 키 몇 개만 읽고 쓰는 짧은 것만 둔다.

### WATCH로 읽고 줄이기

`WATCH`는 낙관적 락이다. 키를 `WATCH`한 뒤 값을 읽고 `MULTI`와 `EXEC` 사이에 바꿀 명령을 모아 보낸다. 그 사이 다른 클라이언트가 키를 바꿨으면 `EXEC`는 아무것도 실행하지 않고 실패하며 클라이언트는 처음부터 다시 한다. redis-py에서는 이렇게 쓴다.

```python
with r.pipeline() as p:
    while True:
        try:
            p.watch("stock:1")
            if int(p.get("stock:1")) <= 0:
                p.unwatch()
                return False
            p.multi()
            p.decr("stock:1")
            p.execute()  # 그 사이 stock:1이 바뀌었으면 WatchError
            return True
        except redis.WatchError:
            continue
```

결과는 정확했다. 대신 1,000개를 파는 동안 `EXEC`가 16,235번 실패해서 다시 했고 시간은 Lua보다 2.5~2.8배 걸렸다. 모두가 같은 키 하나를 바꾸는 상황에서 낙관적 락은 서로 계속 깨뜨린다. `WATCH`는 바꾸기 전에 애플리케이션이 다른 데이터를 보고 판단해야 하고 충돌이 드문 경우에 맞다. 오픈 순간 모두가 줄이는 재고 키는 그 반대라서 Lua로 했다.

## 입장도 Redis로

남은 재고를 Redis로 옮기고 보니 5편의 번호표와 입장도 같은 종류의 숫자였다. 번호표 발급은 다음 번호를 하나씩 나눠 주는 일이고 입장은 정원 안에서 들어간 번호를 늘리는 일이다. 둘 다 Redis로 옮겼다. 키는 다섯 개다.

| 키 | 값 | 바꾸는 곳 |
|---|---|---|
| `queue:last` | 마지막으로 나눠 준 번호 | 번호표 발급 |
| `queue:ticket:{고객}` | 그 고객의 번호 | 번호표 발급 |
| `queue:admitted` | 여기까지 입장했다는 번호 | 입장 |
| `queue:ordering` | 지금 주문 중인 인원 | 입장, 결제가 끝날 때 |
| `stock:1:left` | 남은 재고 | 주문, 결제 실패 |

번호표는 한 사람에게 하나만 준다. 5편에서는 같은 사람이 여러 번 누르면 번호표를 여러 장 받았다. 이번에는 고객의 번호가 이미 있으면 그 번호를 돌려주고 없을 때만 `INCR`로 새 번호를 받는다. 확인과 발급 사이에 같은 고객의 다른 요청이 끼어들면 번호를 두 개 받으므로 이것도 스크립트로 묶었다.

```lua
-- ISSUE: KEYS[1] = queue:last, KEYS[2] = queue:ticket:{고객}
local n = redis.call('GET', KEYS[2])
if n then return tonumber(n) end
n = redis.call('INCR', KEYS[1])
redis.call('SET', KEYS[2], n)
return n
```

입장은 5편에서 `gate` 행을 조건부 `UPDATE`로 바꾸던 일이다. 판단에 쓰는 값인 주문 중 인원과 그 값을 바꾸는 일을 한 스크립트에 넣었다. 이번에는 한 명씩 들이지 않고 빈 자리만큼 한 번에 들인다. 번호표가 순서대로 나가므로 들어간 번호만 늘리면 그 앞 번호는 모두 입장한 것이다.

```lua
-- ADMIT: KEYS = queue:ordering, queue:admitted, queue:last / ARGV[1] = 정원
local ordering = tonumber(redis.call('GET', KEYS[1]) or '0')
local admitted = tonumber(redis.call('GET', KEYS[2]) or '0')
local last = tonumber(redis.call('GET', KEYS[3]) or '0')
local n = math.min(tonumber(ARGV[1]) - ordering, last - admitted)
if n <= 0 then return 0 end
redis.call('INCRBY', KEYS[1], n)
redis.call('INCRBY', KEYS[2], n)
return n
```

폴링은 `MGET` 한 번으로 내 번호, 들어간 번호, 남은 재고를 읽고 답을 계산한다. DB에는 가지 않는다. 입장한 사람이 주문 화면에 들어올 때는 내 번호가 들어간 번호 안인지 확인하고 `SET queue:used:{고객} 1 NX`로 표시한다. `NX`는 키가 없을 때만 값을 쓰는 옵션이라 같은 번호로 두 번째 들어오면 실패한다. 5편에서 번호표를 `done`으로 바꾸며 한 번만 주문하게 한 것과 같은 역할이다.

```mermaid
flowchart LR
    accTitle: Redis가 숫자를 맡고 DB가 주문을 맡는 흐름
    accDescr: 번호표 발급, 폴링, 입장, 주문 화면 진입, 재고 관문은 Redis에서 끝난다. 폴링은 MGET 한 번으로 답한다. 재고 관문에서 TAKE가 성공한 요청만 PostgreSQL의 선점 트랜잭션으로 간다. 결제가 끝나면 DB에 결과를 쓰고 실패했으면 Redis에도 재고를 돌려준다.

    u(["사용자"]) --> issue["번호표 발급<br/>ISSUE"]
    u --> poll["폴링<br/>MGET"]
    adm(["입장 작업"]) --> admit["입장<br/>ADMIT"]
    u --> enter["주문 화면 진입<br/>SET NX"]
    enter --> take{"재고 관문<br/>TAKE"}
    take -- "-1" --> sold["품절 응답"]
    take -- "성공" --> db[("PostgreSQL<br/>선점 · 결제 결과")]
    subgraph redis["Redis"]
        issue
        poll
        admit
        enter
        take
    end
    style take stroke:#78b98c
    style db stroke:#78b98c
```

Django 코드로 확인했다. 10만 명이 번호표를 받고 그중 1만 명이 한 번 더 눌러 요청은 11만 번이었다. 스레드 50개로 1.84초 걸렸고 마지막 번호는 100,000, 서로 다른 번호도 100,000개였다. 입장 작업 5개를 3초 동안 동시에 돌리고 스레드 3개가 주문 중인 사람을 계속 내보냈다. 그동안 10,065번까지 입장했고 주문 중 인원은 한 번도 90명을 넘지 않았다. 1번 고객의 폴링은 입장, 90,000번 고객은 앞에 81,416명이 남았다는 답을 받았다. 1번 고객이 주문 화면에 두 번 들어오면 두 번째는 실패했고 입장 전인 90,000번 고객도 실패했다. 남은 재고를 0으로 바꾸자 90,000번 고객의 폴링은 품절을 받았다.

## Redis는 관문, DB는 원장

여기까지 보면 DB에서 하던 일을 거의 다 Redis로 옮길 수 있을 것 같다. 그래도 주문과 재고의 최종 기록은 DB에 남겼다. 이 글에서는 최종 기록을 원장이라고 부른다. 결제가 끝난 주문과 실제 남은 재고는 원장에만 있다. Redis는 그 앞에서 대부분의 요청을 빨리 돌려보내는 관문이다. 관문을 지난 요청은 3편과 같은 선점 트랜잭션에서 재고 행을 잠그고 한 번 더 확인한다.

이렇게 나눈 이유는 Redis의 숫자가 원장과 어긋날 수 있어서다. 어긋나는 방향은 두 가지다.

### Redis가 기억을 잃으면

Redis는 데이터를 메모리에 둔다. 기본 설정은 일정 조건마다 메모리 전체를 디스크에 스냅샷으로 저장하는 RDB 방식이다. 스냅샷 이후에 바뀐 값은 프로세스가 갑자기 죽으면 사라진다.

```text
SET stock:1:left 1000
BGSAVE                     -- 이 시점의 스냅샷을 디스크에 저장
DECR stock:1:left          -- 300번 반복, 700
docker kill --signal KILL redis-lab
docker start redis-lab
GET stock:1:left           -- "1000"
```

300개를 판 기록이 사라지고 재고가 1,000개로 돌아왔다. 명령마다 로그를 남기는 AOF를 켜고(`--appendonly yes`) 같은 실험을 하면 700이 남았다. AOF의 기본 정책은 1초마다 디스크에 쓰는 것이어서 Redis 문서에 따르면 서버가 통째로 멈추면 최대 1초 치를 잃을 수 있다. 문서는 복제도 비동기라서 장애로 복제 서버가 주 서버를 대신할 때 이미 성공을 돌려준 쓰기를 잃을 수 있다고 설명한다. 복제와 장애 전환은 이번에 돌려 보지 않았다. 설정으로 잃는 양을 줄일 수는 있어도 0으로 만들려면 PostgreSQL처럼 커밋할 때마다 디스크에 써야 한다. 그러면 Redis를 쓰는 이유인 속도가 사라진다.

### 관문이 원장보다 넉넉할 때

Redis가 재시작해서 재고를 1,000개로 기억하는데 원장에는 700개가 남은 상황을 만들었다. 고객 5,000명이 스레드 50개로 주문했다. 처음 코드는 원장이 주문을 거절하면 이유를 따지지 않고 관문에서 가져간 1개를 Redis에 돌려줬다. 구매 한도를 넘어 거절된 주문의 재고는 돌려주는 게 맞아서 그렇게 썼다.

| 원장이 거절했을 때 | 판 개수 | DB 재고 | Redis 남은 수 | DB까지 간 요청 |
|---|---|---|---|---|
| 이유와 상관없이 Redis에 1개를 돌려준다 | 700개 | 0 | 300 | 5,000건 |
| 원장이 품절이면 Redis를 0으로 맞춘다 | 700개 | 0 | 0 | 749건 |

어느 쪽도 더 팔지는 않았다. 관문이 틀려도 원장이 재고 행을 잠그고 다시 확인했기 때문이다. 차이는 DB까지 간 요청 수였다. 첫 번째 코드에서는 DB가 품절이라고 거절할 때마다 Redis에 1개가 돌아갔다. Redis는 300에서 줄지 않았고 5,000명 모두가 관문을 지나 DB까지 왔다. 관문이 없는 것과 같다. 두 번째 코드는 원장이 품절이라고 답하면 Redis 값을 0으로 바꿨다. DB까지 온 요청은 749건이다. 700건이 팔렸고 나머지 49건은 DB가 처음 품절이라고 답하기 전에 이미 관문을 지난 요청이었다.

### 관문이 원장보다 빡빡할 때

반대 방향은 Redis가 원장보다 적게 아는 경우다. 결제에 실패하면 원장에서 재고를 되돌리고 Redis에도 1개를 돌려준다. 원장을 되돌린 직후에 프로세스가 죽으면 Redis에는 돌려주지 못한다. 재고 1,000개, 고객 5,000명, 결제 실패 20%로 돌리면서 결제 실패의 절반은 원장만 되돌리고 멈추게 했다.

| 상황 | 판 개수 | DB 재고 | Redis 남은 수 |
|---|---|---|---|
| Redis에 117번 돌려주지 못했다 | 880개 | 120 | 3 |
| 원장 기준으로 Redis를 다시 맞춘 뒤 고객 3,000명이 더 주문 | 1,000개 | 0 | 0 |

DB에는 120개가 남았는데 Redis는 3개라고 안다. 3개가 팔리고 나면 사용자는 품절 화면을 보고 117개는 팔리지 않는다. 이 오류는 아무도 알려 주지 않는다. 사용자는 품절을 의심하지 않고 서버에는 오류 로그가 남지 않는다. 원장의 재고를 Redis에 다시 쓰자 남은 120개가 팔렸다. 이번에는 진행 중인 주문이 없을 때 맞췄다. 판매 중에 맞추려면 관문은 지났지만 아직 커밋하지 않은 주문을 계산에 넣어야 하는데 이것은 돌려 보지 않았다.

두 방향을 나란히 놓으면 차이가 분명하다. 관문이 넉넉하게 틀리면 DB가 일을 더 하지만 결과는 맞는다. 빡빡하게 틀리면 DB는 편하지만 팔아야 할 재고가 남고 아무도 모른다. 그래서 관문은 넉넉한 쪽으로 틀리게 두었다. 원장이 마지막에 다시 확인하고 원장이 품절이라고 답할 때만 관문을 닫는다. 관문을 잘못 닫은 경우는 원장 기준으로 다시 맞춘다.

## Django로 옮기기

재고 관문과 주문을 Django 코드로 옮겼다. Lua 스크립트는 redis-py의 `register_script`로 등록한다. 선점 트랜잭션은 3편의 `reserve()`와 같고 품절이면 관문을 닫는 줄과 한도 초과일 때 재고를 돌려주는 줄이 더해졌다.

```python
import redis
from django.db import transaction
from django.db.models import F

r = redis.Redis(host="redis-lab", decode_responses=True)

TAKE = r.register_script(
    """
local qty = tonumber(redis.call('GET', KEYS[1]))
if qty and qty > 0 then
  return redis.call('DECR', KEYS[1])
end
return -1
"""
)


def take(stock_id):
    return TAKE(keys=[f"stock:{stock_id}:left"]) >= 0


def give_back(stock_id):
    r.incr(f"stock:{stock_id}:left")


def reserve(customer_id, stock_id):
    if not take(stock_id):
        return None  # 품절. DB에 가지 않는다
    with transaction.atomic():
        stock = Stock.objects.select_for_update().get(id=stock_id)
        if stock.qty <= 0:
            r.set(f"stock:{stock_id}:left", 0)  # 원장이 품절이면 관문을 닫는다
            return None
        bought = Order.objects.filter(
            customer_id=customer_id,
            stock_id=stock_id,
            status__in=[Order.Status.PAYMENT_WAIT, Order.Status.SUCCESS],
        ).count()
        if bought >= LIMIT:
            transaction.on_commit(lambda: give_back(stock_id))  # 재고 문제가 아니니 돌려준다
            return None
        Stock.objects.filter(id=stock_id).update(qty=F("qty") - 1)
        return Order.objects.create(
            customer_id=customer_id, stock_id=stock_id, status=Order.Status.PAYMENT_WAIT
        )


def complete(order, paid):
    checkout.complete(order, paid)  # 원장 먼저
    if not paid:
        give_back(order.stock_id)
```

`complete()`는 원장을 먼저 커밋하고 Redis에 돌려준다. 앞의 "관문이 원장보다 빡빡할 때"는 이 두 줄 사이에서 프로세스가 죽은 경우다. 순서를 바꾸면 죽었을 때 넉넉한 쪽으로 틀리지만 다른 문제가 생긴다. Redis에 먼저 돌려준 1개를 다른 사람이 가져가면 원장은 아직 재고를 되돌리기 전이라 품절이라고 답한다. 그러면 관문이 닫히고 곧이어 원장에 1개가 돌아온다. Redis에는 원장에 이미 있는 재고만 돌려주도록 원장을 먼저 두었다. 어느 순서든 두 저장소를 한 번에 바꿀 수는 없어서 어긋남은 남는다. 그래서 원장 기준으로 다시 맞추는 일이 따로 필요하다.

고객 5,000명이 재고 1,000개를 사고 결제가 20% 실패하게 돌렸다. 991개가 팔렸고 DB 재고와 Redis 남은 수는 둘 다 9였다. 9개는 5,000명이 모두 지나간 뒤에 결제 실패로 돌아온 재고다. DB까지 온 요청은 1,262건으로 판매 991건과 결제 실패 271건을 더한 수다. 나머지 3,738명은 Redis에서 품절을 받고 DB에 오지 않았다.

5편에서 `CaptureQueriesContext`로 SQL을 확인했듯이 Redis에 간 명령은 `MONITOR`로 확인했다. 주문 하나에서 Redis에 간 명령은 이렇다.

```text
"EVALSHA" "4efe27a9…" "1" "stock:1:left"
"SCRIPT" "LOAD" "\nlocal qty = tonumber(redis.call('GET', KEYS[1]))…"
"EVALSHA" "4efe27a9…" "1" "stock:1:left"
[0 lua] "GET" "stock:1:left"
[0 lua] "DECR" "stock:1:left"
```

redis-py는 스크립트 본문 대신 SHA1 해시로 `EVALSHA`를 먼저 보낸다. Redis에 그 스크립트가 없으면 `SCRIPT LOAD`로 올리고 다시 보낸다. Redis를 재시작하면 올려 둔 스크립트가 사라지는데 이 동작 덕분에 따로 처리할 일이 없다. `[0 lua]`로 표시된 두 줄은 스크립트 안에서 실행된 명령이다. 그 뒤 DB에는 3편과 같은 선점 SQL이 갔다.

```sql
BEGIN
SELECT "stock"."id", "stock"."qty" FROM "stock" WHERE "stock"."id" = 1 LIMIT 21 FOR UPDATE
SELECT COUNT(*) AS "__count" FROM "orders" WHERE ("orders"."customer_id" = 7 AND "orders"."status" IN ('payment_wait', 'success') AND "orders"."stock_id" = 1)
UPDATE "stock" SET "qty" = ("stock"."qty" - 1) WHERE "stock"."id" = 1
INSERT INTO "orders" ("customer_id", "stock_id", "status", "created_at") VALUES (7, 1, 'payment_wait', DEFAULT) RETURNING "orders"."id", "orders"."created_at"
COMMIT
```

## 정리

100만 명이 기다리는 상황에서 폴링과 품절 뒤 요청이 묻는 숫자를 Redis로 옮겼다. 같은 조회를 Redis는 PostgreSQL보다 2.7배 많이 받았고 한 건에 쓴 서버 CPU는 5분의 1이었다. 웹 서버 여러 대가 함께 늘리고 줄여야 하는 숫자라서 웹 서버 메모리가 아니라 Redis에 두었다. 읽기만 하는 폴링은 그 앞에 웹 서버 캐시를 더 두면 줄일 수 있다.

Redis 명령은 하나씩 원자적이지만 1편의 문제를 대신 풀어 주지는 않는다. 읽고 판단하고 줄이는 일이 명령 두 개로 나뉘면 재고 1,000개에서 1,025개가 팔렸다. `DECR` 하나로 판단하면 판 개수는 맞았지만 음수로 내려간 값이 돌려받은 재고를 삼켰다. 확인과 변경을 Lua 스크립트 하나에 넣어야 PostgreSQL의 조건부 `UPDATE`와 같은 보장을 받았다. `WATCH`도 정확했지만 모두가 같은 키를 바꾸는 순간에는 재시도가 16,235번 일어났다. 번호표 발급과 입장도 같은 방법으로 Redis에 옮겼다.

Redis의 숫자는 원장과 어긋난다. 재시작하면 과거로 돌아가고 돌려주는 도중 프로세스가 죽으면 원장보다 적어진다. 넉넉하게 틀리면 DB가 일을 더 하고 빡빡하게 틀리면 팔 수 있는 재고가 조용히 남는다. 그래서 Redis는 넉넉한 쪽으로 틀리는 관문으로 두고 원장이 마지막에 다시 확인하게 했다. 원장이 품절이라고 답할 때만 관문을 닫고 잘못 닫힌 관문은 원장 기준으로 다시 맞춘다.

이번에 쓴 코드에는 아직 위험이 하나 남아 있다. 결제 실패를 처리하는 `complete()`는 원장과 Redis에 재고를 1개씩 돌려준다. 결제사가 실패 결과를 두 번 보내거나 응답을 받지 못한 서버가 다시 시도하면 어떻게 될까. 같은 주문으로 `complete()`를 두 번 부르자 DB 재고는 999에서 1,000을 지나 1,001이 됐고 Redis도 똑같이 1,001이 됐다. 1,000개 한정판이 1,001개가 된다. 다음 글에서는 같은 요청이 두 번 와도 한 번만 처리되게 하는 방법을 다룬다.

빠른 저장소에는 자주 묻는 숫자를 두고 틀려도 되는 쪽으로 틀리게 한다. 틀리면 안 되는 기록은 원장에 남긴다.

## 참고

- [Redis 문서: Scripting with Lua](https://redis.io/docs/latest/develop/programmability/eval-intro/)
- [Redis 문서: Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
- [Redis 문서: Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Redis 문서: Redis replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
- [Redis 문서: INCR](https://redis.io/docs/latest/commands/incr/)
- [redis-py 문서](https://redis.readthedocs.io/en/stable/)
