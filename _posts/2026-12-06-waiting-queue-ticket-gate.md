---
layout: post
title: "재고 관리로 알아보는 동시성 제어 5편"
category: engineering
tags: ["concurrency-control", "postgresql", "django"]
custom_js:
  - mermaid
---

[4편](/posts/reclaim-expired-orders-skip-locked)에서는 결제하지 않고 떠난 주문을 회수하는 작업을 여러 개 돌렸다. 작업끼리 나눠 가질 주문 행은 `SKIP LOCKED`로 나눠 잡고 모두가 함께 쓰는 재고 행은 커밋 직전에만 잡았다. 주문 자체는 [3편](/posts/payment-outside-transaction)처럼 재고를 줄이는 짧은 트랜잭션, 락 없는 결제, 결과를 반영하는 짧은 트랜잭션으로 나뉘어 있다.

이번에는 한정판 1,000개를 오픈하는 순간 10만 명이 한꺼번에 주문하는 상황을 붙였다. 락은 짧게 쥐도록 고쳐 두었지만 주문 하나는 결제를 기다리는 0.5초 동안 DB 연결 하나를 붙잡는다. 연결을 120개로 늘리자 PostgreSQL은 101번째 연결을 기다리게 하지 않고 바로 거절했다. 그래서 대기열을 DB 테이블로 만들었다. 주문 앞에 번호표를 나눠 주고 차례가 된 사람만 주문 화면에 들여보낸다. 번호표 발급은 같은 연결 90개로 주문보다 260배 많이 처리했다. 입장시키는 일은 2편의 구매 한도와 같은 문제라 번호표를 잠가도 정원을 넘었고 입장 인원을 세는 행을 따로 두어 먼저 바꿔야 지켜졌다.

| 실험 | 결과 |
|---|---|
| 1. 동시 연결을 10, 90, 120개로 늘려 주문 | 90개까지는 연결 수만큼 처리량이 늘었다. 120개는 `too many clients already`로 바로 거절됐다 |
| 2. 같은 연결 90개로 번호표만 발급 | 주문은 초당 177건, 번호표는 초당 46,336건 |
| 3. 정원 90명에 89명이 들어간 상태에서 두 요청이 동시에 입장시키기 | 그대로 두면 같은 사람을 두 번 들였고 번호표를 잠그면 91명이 됐다. 입장 인원을 세는 행을 먼저 바꾸자 90명이 지켜졌다 |
| 4. 실험 3과 번호표 확인을 Django ORM으로 | 다른 사람의 번호표나 입장 전 번호표로는 주문하지 못했다. 같은 번호표로 동시에 두 번 주문하면 하나만 통과했다 |

이 글에서는 이 상황을 pgbench 측정과 두 세션 SQL 실험, Django ORM 실험으로 재현하고 연결이 모자랄 때 DB 안에 대기열을 만드는 방법과 그 대기열에서 무엇을 잠가야 하는지 정리한다.

## 실험 환경

4편과 같은 PostgreSQL 18 컨테이너(`pg-lab`)의 `shop` 데이터베이스와 Django 5.2 컨테이너를 썼다. Docker가 쓰는 VM은 CPU 2개, 메모리 4GB다. 고객은 10만 명으로 늘렸다. 처리량을 재는 실험 1에서는 재고가 바닥나 결과가 바뀌지 않도록 재고를 100,000개로 넉넉히 두었다.

`max_connections`는 기본값 100이다. 이 중 `superuser_reserved_connections` 3개는 superuser만 쓸 수 있게 남겨 둔 자리라 일반 사용자는 97개까지 붙는다. pgbench는 superuser인 `postgres`로 붙었으므로 100개까지 받는다.

```sql
SHOW max_connections;                  -- 100
SHOW superuser_reserved_connections;   -- 3
```

## 연결을 늘리면

3편에서 쓴 pgbench 스크립트를 그대로 썼다. 고객 번호를 뽑는 범위만 10만으로 넓혔다. 첫 트랜잭션에서 재고를 줄이고 결제 대기 주문을 넣은 뒤 커밋하고 0.5초 결제를 기다렸다가 두 번째 트랜잭션에서 주문을 `success`로 바꾼다.

```sql
\set cid random(1, 100000)
BEGIN;
SELECT qty FROM stock WHERE id = 1 FOR UPDATE;
SELECT count(*) FROM orders WHERE customer_id = :cid AND stock_id = 1 AND status IN ('payment_wait', 'success');
UPDATE stock SET qty = qty - 1 WHERE id = 1;
INSERT INTO orders (customer_id, stock_id, status) VALUES (:cid, 1, 'payment_wait') RETURNING id AS oid \gset
COMMIT;
SELECT pg_sleep(0.5);                                   -- 결제, 트랜잭션 밖
BEGIN;
UPDATE orders SET status = 'success' WHERE id = :oid;
COMMIT;
```

pgbench는 `-c`로 정한 수만큼 연결을 열고 연결마다 이 스크립트를 `-T`로 정한 시간 동안 쉬지 않고 반복한다. 연결 하나가 주문하는 사용자 한 명이다. 연결을 10, 90, 120개로 늘리며 10초씩 돌렸다.

```sh
pgbench -U postgres -n -c 10 -T 10 -f open.sql shop
pgbench -U postgres -n -c 90 -T 10 -f open.sql shop
pgbench -U postgres -n -c 120 -T 10 -f open.sql shop
```

| 연결 수 | 처리한 주문 | tps | latency average |
|---|---|---|---|
| 10 | 200건 | 19.80 | 505.1ms |
| 90 | 1,800건 | 177.24 | 507.8ms |
| 120 | 0건 | - | - |

90개까지는 연결을 늘린 만큼 처리량이 늘었고 latency는 그대로 약 0.5초였다. 결제를 트랜잭션 밖으로 빼 두어서 재고 행에서 줄을 서지 않았기 때문이다. 120개는 한 건도 처리하지 못하고 끝났다.

```text
pgbench: error: connection to server on socket "/var/run/postgresql/.s.PGSQL.5432" failed: FATAL:  sorry, too many clients already
pgbench: error: could not create connection for client 100
```

pgbench는 client 번호를 0부터 센다. 101번째 연결이 거절됐고 pgbench는 연결 하나라도 실패하면 측정을 시작하지 않는다. 웹 서버라면 101번째 요청만 오류를 받고 나머지는 계속 처리된다. 이 경우는 돌려 보지 않았다. PostgreSQL은 자리가 날 때까지 기다리게 하지 않고 바로 거절한다. 10만 명이 동시에 누르면 100명이 연결을 잡고 99,900명은 오류를 받는다. 누가 연결을 잡을지는 먼저 누른 순서가 아니라 운이다.

연결은 결제 때문에 오래 붙잡힌다. 결제하는 동안 락은 쥐지 않지만 `pg_sleep(0.5)`도 같은 연결에서 실행된다. 연결 하나가 1초에 끝내는 주문은 약 2건이고 연결 90개로 초당 177건이 나온 것도 이 때문이다.

## 번호표 나눠 주기

바로 거절하지 않으려면 은행처럼 번호표를 나눠 주고 순서대로 들여보내면 된다. 번호표를 받은 사용자는 기다리다가 차례가 오면 주문 화면에 들어가 직접 주문한다. 주문 화면에 들어와 있는 인원을 정원 N명으로 유지하면 연결을 오래 붙잡는 주문은 N명만 동시에 한다.

```mermaid
flowchart TB
    accTitle: 번호표와 입장으로 만든 대기열의 다섯 단계
    accDescr: 1단계 접수에서 접수 API가 번호표를 waiting 상태로 넣는다. 2단계 대기에서 화면이 폴링으로 내 번호표 상태를 조회한다. 3단계 입장에서 입장 작업이 gate의 주문 중 인원을 1 올리고 맨 앞 waiting 번호표를 ordering으로 바꾼다. 4단계 주문에서 주문 API가 번호표를 ordering에서 done으로 바꾸며 확인하고 3편의 선점, 결제, 결과 반영을 한다. 5단계 퇴장에서 결제가 끝나면 주문 중 인원을 1 줄인다.

    subgraph S1["1단계 · 접수"]
        direction LR
        a1(["접수 API"]) --> a2["번호표 INSERT<br/>waiting"]
    end
    subgraph S2["2단계 · 대기"]
        direction LR
        b1(["화면"]) -- 폴링 --> b2["내 번호표 상태 조회"]
    end
    subgraph S3["3단계 · 입장"]
        direction LR
        c1(["입장 작업"]) --> c2["주문 중 인원 +1"] --> c3["맨 앞 번호표<br/>waiting → ordering"]
    end
    subgraph S4["4단계 · 주문"]
        direction LR
        d1(["주문 API"]) --> d2["번호표 확인<br/>ordering → done"] --> d3["선점 → 결제<br/>→ 결과 반영"]
    end
    subgraph S5["5단계 · 퇴장"]
        direction LR
        e1(["결제가 끝나면"]) --> e2["주문 중 인원 -1"]
    end
    S1 ~~~ S2 ~~~ S3 ~~~ S4 ~~~ S5
    style c3 stroke:#78b98c
```

번호표는 테이블의 행 하나다. 번호는 따로 만들지 않고 자동으로 늘어나는 `id`를 쓴다.

```python
class Ticket(models.Model):
    class Status(models.TextChoices):
        WAITING = "waiting"
        ORDERING = "ordering"
        DONE = "done"

    customer = models.ForeignKey(Customer, on_delete=models.PROTECT)
    status = models.CharField(max_length=20, choices=Status.choices, db_default=Status.WAITING)
    created_at = models.DateTimeField(db_default=Now())

    class Meta:
        db_table = "ticket"
```

Django의 `BigAutoField`는 PostgreSQL에서 `id bigint GENERATED BY DEFAULT AS IDENTITY` 컬럼이 된다. identity 컬럼은 내부에 시퀀스를 하나 만들고 행을 넣을 때마다 시퀀스의 다음 값을 쓴다. 시퀀스는 `nextval()`을 부를 때마다 겹치지 않는 다음 숫자를 주는 객체다. 다른 트랜잭션이 커밋하기를 기다리지 않으므로 동시에 여러 연결이 번호를 받아도 줄을 서지 않는다. 대신 트랜잭션을 롤백해도 이미 준 번호는 되돌리지 않아서 번호 중간이 빌 수 있다. 번호표는 순서만 맞으면 되니 문제가 없다.

### 번호표 발급은 얼마나 빠를까

번호표 한 장을 발급하는 스크립트를 실험 1과 같은 연결 90개로 10초 돌렸다.

```sql
\set cid random(1, 100000)
INSERT INTO ticket (customer_id) VALUES (:cid) RETURNING id;
```

| 연결 90개, 10초 | 연결 하나가 한 건에 붙잡히는 시간 | 처리한 건수 | tps |
|---|---|---|---|
| 주문 | 507.8ms | 1,800건 | 177 |
| 번호표 발급 | 1.94ms | 462,448건 | 46,336 |

10초 동안 번호표 462,448장을 나눠 줬고 번호는 1부터 462,448까지 빠짐없이 이어졌다. 연결 수는 같고 연결 하나를 붙잡는 시간만 약 260분의 1로 줄었는데 처리량이 약 260배가 됐다. 3편에서는 락을 쥔 시간이 처리량을 정했다. 연결도 같다. 연결이 100개뿐이면 주문처럼 연결을 오래 쓰는 일은 정해진 수만큼만 동시에 하고 번호표 발급처럼 짧은 일만 모두에게 바로 해 준다.

## 입장시키기

남은 일은 번호표를 `waiting`에서 `ordering`으로 바꾸는 입장이다. 처음 떠올린 방법은 주문 중인 인원을 세고 정원보다 적으면 맨 앞 대기자를 들이는 것이다. 입장 작업도 4편의 회수 작업처럼 하나가 죽어도 멈추지 않게 여러 개를 돌린다.

```sql
BEGIN;
SELECT count(*) FROM ticket WHERE status = 'ordering';    -- 90보다 적으면
UPDATE ticket SET status = 'ordering'
WHERE id = (SELECT id FROM ticket WHERE status = 'waiting' ORDER BY id LIMIT 1);
COMMIT;
```

[2편](/posts/purchase-limit-lock-target)에서 1인당 한도를 확인할 때도 이렇게 세고, 비교하고, 바꿨다. 정원은 90명, 번호표 1~89번이 `ordering`, 90~99번이 `waiting`인 상태로 시작했다. 두 세션 A와 B는 같은 코드를 실행하는 입장 작업이다. 문장은 정해진 순서대로 보내는 Python 스크립트로 실행했고 A의 커밋은 B가 멈추고 3초 뒤에 보냈다.

### 그대로 두면

```sql
-- 1. A
BEGIN;
SELECT count(*) FROM ticket WHERE status = 'ordering';   -- 89
-- 2. B
BEGIN;
SELECT count(*) FROM ticket WHERE status = 'ordering';   -- 89
-- 3. A
UPDATE ticket SET status = 'ordering'
WHERE id = (SELECT id FROM ticket WHERE status = 'waiting' ORDER BY id LIMIT 1);  -- 90번, UPDATE 1
-- 4. B
UPDATE ticket SET status = 'ordering'
WHERE id = (SELECT id FROM ticket WHERE status = 'waiting' ORDER BY id LIMIT 1);  -- 결과가 나오지 않고 멈춘다
-- 5. A
COMMIT;                                                   -- 이 순간 B에 90번, UPDATE 1이 뜬다
-- 6. B
COMMIT;
```

B의 4번 `UPDATE`는 3,007ms 기다린 뒤 `UPDATE 1`을 받았다. 그런데 바꾼 번호표가 A와 같은 90번이었다. 마지막에 `ordering`은 90명이고 91번은 그대로 기다린다. B는 한 명을 들였다고 알지만 새로 들어온 사람은 없다.

4편에서 락 없이 회수 작업 두 개를 돌렸을 때도 같은 일이 있었다. B의 서브쿼리는 기다리지 않고 커밋된 값을 읽어서 A가 바꾸는 중인 90번을 `waiting`으로 봤다. 바깥 `UPDATE`는 90번의 락을 기다렸다가 A가 커밋한 뒤 조건을 다시 확인했는데 조건이 `id = 90`뿐이라 통과했다.

### 번호표를 잠그면

같은 번호표를 집지 않도록 서브쿼리에 `FOR UPDATE`를 붙였다.

```sql
UPDATE ticket SET status = 'ordering'
WHERE id = (SELECT id FROM ticket WHERE status = 'waiting' ORDER BY id LIMIT 1 FOR UPDATE);
```

```mermaid
%%{init: {"themeVariables": {"noteBkgColor": "#171717", "noteTextColor": "#f4f4f2", "noteBorderColor": "#858585", "actorBkg": "#0b0b0b", "actorTextColor": "#f4f4f2", "actorBorder": "#d8d8d6", "signalColor": "#d8d8d6", "signalTextColor": "#f4f4f2"}, "sequence": {"width": 110, "actorMargin": 24, "messageFontSize": 15, "noteFontSize": 14, "actorFontSize": 15, "wrap": false}}}%%
sequenceDiagram
    accTitle: 번호표를 FOR UPDATE로 잠근 입장 작업 두 개의 순서
    accDescr: 정원 90명에 89명이 주문 중이다. 작업 A와 B가 모두 주문 중 인원을 89로 센다. A가 맨 앞 대기 번호표 90번을 잠가 ordering으로 바꾼다. B의 서브쿼리는 90번의 락을 3,004ms 기다리고, A가 커밋하자 상태 조건을 다시 확인해 90번을 건너뛰고 91번을 ordering으로 바꾼다. 마지막에 주문 중 인원은 91명이다.

    participant A as 작업 A
    participant D as DB
    participant B as 작업 B

    A->>D: 1. count(*)
    D-->>A: 89
    B->>D: 2. count(*)
    D-->>B: 89
    A->>D: 3. 90번 FOR UPDATE, ordering
    B->>D: 4. 맨 앞 waiting FOR UPDATE
    rect rgba(210, 123, 123, 0.15)
    Note over D,B: 90번의 락을 기다린다<br/>3,004ms
    A->>D: 5. COMMIT
    end
    D-->>B: 91번, ordering
    B->>D: 6. COMMIT
    Note over A,B: 주문 중 91명, 정원 90명
```

이번에는 B가 90번에서 3,004ms 기다린 뒤 상태 조건을 다시 확인해 90번을 건너뛰고 91번을 들였다. 같은 사람을 두 번 들이는 문제는 사라졌다. 대신 `ordering`이 91명이 되어 정원을 넘었다.

잠근 것은 번호표인데 판단에 쓴 값은 1번과 2번에서 센 인원 수였다. 두 작업 모두 89명을 보고 한 자리가 남았다고 판단했고 그 판단은 아무도 막지 않았다. 2편에서 주문 행을 먼저 잠갔을 때도 이렇게 한도를 넘었다. 그때도 잠근 행과 판단에 쓴 값이 달랐다.

### 입장 인원을 세는 행을 먼저 바꾸기

2편에서는 그 상품을 사는 주문이 모두 거쳐 가는 재고 행을 먼저 잠갔다. 입장에는 그런 행이 없어서 하나 만들었다. `gate` 테이블의 행 하나에 지금 주문 중인 인원과 정원을 둔다.

```python
class Gate(models.Model):
    ordering = models.IntegerField(default=0)
    capacity = models.IntegerField()

    class Meta:
        db_table = "gate"
```

입장시킬 때는 이 행부터 바꾼다. 정원 확인은 [1편](/posts/stock-row-lock-experiments)에서 재고를 줄일 때처럼 `UPDATE`의 조건에 넣었다. `UPDATE 1`일 때만 맨 앞 대기자를 들이고 `UPDATE 0`이면 아무것도 하지 않는다.

```sql
-- 1. A
BEGIN;
UPDATE gate SET ordering = ordering + 1
WHERE id = 1 AND ordering < capacity;                     -- UPDATE 1, ordering 90
-- 2. A
UPDATE ticket SET status = 'ordering'
WHERE id = (SELECT id FROM ticket WHERE status = 'waiting' ORDER BY id LIMIT 1 FOR UPDATE);  -- 90번
-- 3. B
BEGIN;
UPDATE gate SET ordering = ordering + 1
WHERE id = 1 AND ordering < capacity;                     -- 결과가 나오지 않고 멈춘다
-- 4. A
COMMIT;                                                   -- 이 순간 B에 UPDATE 0이 뜬다
-- 5. B: 들일 자리가 없다
COMMIT;
```

B는 `gate` 행에서 3,006ms 기다린 뒤 `UPDATE 0`을 받았다. 마지막에 `ordering`은 90명, `gate`도 90/90이다. B도 기다린 뒤 조건을 다시 확인했다. 이번에는 판단에 쓰는 값인 인원 수가 잠긴 행 안에 있어서 다시 확인한 조건 `ordering < capacity`가 A가 커밋한 90으로 계산됐다.

| 입장 방법 | B가 기다린 곳 | 주문 중 인원 |
|---|---|---|
| 세고 맨 앞 대기자를 바꾼다 | 90번 번호표 | 90명. B는 90번을 한 번 더 바꿨다 |
| 세고 맨 앞 대기자를 `FOR UPDATE`로 잠근다 | 90번 번호표 | 91명 |
| `gate` 행을 조건부 `UPDATE`로 먼저 바꾼다 | `gate` 행 | 90명 |

`gate` 행은 모든 입장 작업이 한 줄로 서는 행이다. 다만 입장은 1ms도 걸리지 않는 짧은 트랜잭션이고 결제처럼 밖의 응답을 기다리며 쥐는 락이 아니다.

### 주문 중 인원은 언제 줄이나

`gate.ordering`을 올리기만 하면 정원이 금방 찬다. 주문 화면에 들어간 사람이 나갈 때 주문 중 인원을 1 줄여야 다음 사람이 들어온다. 연결을 오래 붙잡는 것은 결제이므로 결제가 끝날 때 줄인다. 결제에 성공하거나 실패해서 3편의 두 번째 트랜잭션이 실행될 때, 재고가 없거나 한도를 넘어 주문하지 못했을 때가 그렇다.

나머지는 들어왔다가 그냥 떠난 사람이다. 결제창을 닫고 떠난 주문은 4편의 회수 작업이 `payment_expired`로 바꾼다. 이때 주문 중 인원도 같이 줄여야 한다. 주문 화면에 들어와 주문하지 않고 떠난 사람도 주문 중 인원에 계속 세어진다. 4편에서 결제 대기 주문이 재고를 붙잡던 것과 같은 모양이라 푸는 방법도 같다. 입장한 시각을 기록해 두고 오래된 `ordering` 번호표를 회수 작업이 `SKIP LOCKED`로 나눠 가져간다. `gate` 행은 모두가 함께 쓰는 행이니 커밋 직전에 회수한 수만큼 한 번 줄인다. 이 회수는 이번에 돌려 보지 않았다.

## 링크를 공유하면

입장한 사용자의 화면에는 주문 버튼이 생긴다. 주문 화면의 주소를 다른 사람에게 보내면 그 사람은 기다리지 않고 주문할 수 있을까. 화면을 보여 줄지 말지만 정했다면 그렇다. 주소는 누구나 알 수 있으니 입장했는지는 주문 API가 요청을 받을 때마다 확인해야 한다.

`ticket`에 `customer_id`를 둔 이유가 여기 있다. 주문 API는 로그인한 사용자의 번호표인지, 그 번호표가 `ordering`인지를 확인한다. 링크를 받은 사람은 로그인한 사용자가 달라서 걸러지고 대기 중인 사람이 주소를 직접 쳐서 들어와도 번호표가 `waiting`이라 걸러진다. 폴링도 같은 조건으로 조회해서 남의 번호표 상태를 볼 수 없게 했다.

확인은 따로 `SELECT`하지 않고 주문 트랜잭션의 첫 문장에서 조건부 `UPDATE`로 한다. 번호표를 `done`으로 바꾸며 확인하므로 한 번호표로는 한 번만 주문할 수 있다.

```sql
BEGIN;
UPDATE ticket SET status = 'done'
WHERE id = 90 AND customer_id = 90 AND status = 'ordering';   -- UPDATE 0이면 거절하고 끝낸다
-- 3편의 선점: 재고 행 FOR UPDATE, 한도 확인, 재고 -1, 결제 대기 주문 INSERT
COMMIT;
```

같은 사용자가 탭 두 개로 동시에 주문해도 하나만 `UPDATE 1`을 받는다. 다른 탭은 앞 탭이 커밋하기 전이면 번호표의 락을 기다렸다가 `status = 'ordering'`을 다시 확인해 `UPDATE 0`을 받는다. 입장시키기에서 본 첫 번째 방법처럼 `SELECT`로 확인하고 따로 바꾸면 두 탭이 모두 `ordering`을 보고 통과할 수 있다.

## Django ORM으로 옮기기

발급, 입장, 상태 조회, 번호표를 확인하는 선점을 Django 코드로 옮겼다. `reserve()`와 `complete()`는 3편 코드에 번호표 확인과 주문 중 인원 줄이기를 더했다.

```python
from django.db import transaction
from django.db.models import F

GATE_ID = 1


def issue(customer_id):
    return Ticket.objects.create(customer_id=customer_id).id


def admit():
    with transaction.atomic():
        seated = Gate.objects.filter(id=GATE_ID, ordering__lt=F("capacity")).update(
            ordering=F("ordering") + 1
        )
        if not seated:
            return None
        ticket = (
            Ticket.objects.select_for_update()
            .filter(status=Ticket.Status.WAITING)
            .order_by("id")
            .first()
        )
        if ticket is None:  # 대기자가 없으면 올린 인원을 되돌린다
            transaction.set_rollback(True)
            return None
        Ticket.objects.filter(id=ticket.id).update(status=Ticket.Status.ORDERING)
        return ticket.id


def status(ticket_id, customer_id):
    return (
        Ticket.objects.filter(id=ticket_id, customer_id=customer_id)
        .values_list("status", flat=True)
        .first()
    )


def leave():
    Gate.objects.filter(id=GATE_ID).update(ordering=F("ordering") - 1)


def reserve(ticket_id, customer_id, stock_id):
    with transaction.atomic():
        used = Ticket.objects.filter(
            id=ticket_id, customer_id=customer_id, status=Ticket.Status.ORDERING
        ).update(status=Ticket.Status.DONE)
        if not used:
            return None
        stock = Stock.objects.select_for_update().get(id=stock_id)
        bought = Order.objects.filter(
            customer_id=customer_id,
            stock_id=stock_id,
            status__in=[Order.Status.PAYMENT_WAIT, Order.Status.SUCCESS],
        ).count()
        if bought >= LIMIT or stock.qty <= 0:
            leave()  # 살 수 없으면 주문 중 인원을 바로 줄인다
            return None
        Stock.objects.filter(id=stock_id).update(qty=F("qty") - 1)
        return Order.objects.create(
            customer_id=customer_id, stock_id=stock_id, status=Order.Status.PAYMENT_WAIT
        )


def complete(order, paid):
    with transaction.atomic():
        if paid:
            Order.objects.filter(id=order.id).update(status=Order.Status.SUCCESS)
        else:
            Order.objects.filter(id=order.id).update(status=Order.Status.PAYMENT_FAILED)
            Stock.objects.filter(id=order.stock_id).update(qty=F("qty") + 1)
        leave()
```

`.update()`는 바꾼 행 수를 돌려준다. `admit()`의 `seated`와 `reserve()`의 `used`가 SQL 실험의 `UPDATE 1`과 `UPDATE 0`이다. `leave()`는 4편에서 정한 대로 트랜잭션의 마지막에 부른다.

`CaptureQueriesContext`로 `admit()`이 보낸 SQL을 확인하면 실험과 같은 순서다.

```sql
BEGIN
UPDATE "gate" SET "ordering" = ("gate"."ordering" + 1) WHERE ("gate"."id" = 1 AND "gate"."ordering" < ("gate"."capacity"))
SELECT "ticket"."id", "ticket"."customer_id", "ticket"."status", "ticket"."created_at" FROM "ticket" WHERE "ticket"."status" = 'waiting' ORDER BY "ticket"."id" ASC LIMIT 1 FOR UPDATE
UPDATE "ticket" SET "status" = 'ordering' WHERE "ticket"."id" = 90
COMMIT
```

스레드 두 개로 세 가지를 확인했다. 결제는 0.5초로 두었다.

| 상황 | 결과 |
|---|---|
| 정원 90명에 89명이 들어간 상태에서 `admit()` 두 개를 동시에. A는 2초 동안 커밋하지 않는다 | A가 90번을 들였다. B는 `gate` 행에서 기다린 뒤 `None`. 주문 중 90명 |
| 고객 500이 고객 90의 번호표로 주문한다 | `reserve()`가 `None`. 고객 500으로 90번 상태를 조회하면 `None` |
| 대기 중인 91번이 주문한다 | `reserve()`가 `None` |
| 고객 90이 90번 번호표로 동시에 두 번 주문한다 | 한쪽은 0.01초 만에 거절, 다른 쪽은 0.51초에 결제 성공. 주문 1건, 재고 1개 감소, 주문 중 인원 1 감소 |

거절된 탭이 보낸 SQL은 세 줄이었다. 번호표를 바꾸는 `UPDATE`가 0건이라 재고 행은 잠그지도 않았다.

```sql
BEGIN
UPDATE "ticket" SET "status" = 'done' WHERE ("ticket"."customer_id" = 90 AND "ticket"."id" = 90 AND "ticket"."status" = 'ordering')
COMMIT
```

## 폴링이 남는다

번호표를 받은 화면은 자기 차례가 됐는지 서버에 계속 묻는다. 이렇게 일정 간격으로 묻는 방식을 폴링이라고 한다. 사용자 수와 간격을 곱하면 초당 조회 수가 나온다. 10만 명이 5초마다 물으면 초당 2만 건, 1초마다 물으면 초당 10만 건이다.

위의 `status()`가 보내는 것과 같은 조회를 pgbench의 `-R` 옵션으로 초당 건수를 정해 돌렸다. 주문 스크립트를 연결 70개로 함께 돌려 폴링이 주문을 방해하는지도 봤다. 폴링은 연결 20개를 썼다.

```sql
\set tid random(1, 100000)
SELECT status FROM ticket WHERE id = :tid;
```

| 요구사항 | 필요한 조회 | 결과 |
|---|---|---|
| 10만 명, 5초 간격 | 초당 2만 건 | 초당 19,974건, 0.09ms. 컨테이너 CPU 59%. 주문 tps 138.8로 폴링이 없을 때(137.8)와 같다 |
| 10만 명, 1초 간격 | 초당 10만 건 | 초당 100,099건, 0.28ms. CPU 184%로 코어 2개를 거의 다 썼다. 주문 tps 136.0 |
| 100만 명, 5초 간격 | 초당 20만 건 | 초당 약 12만 건이 최대였다. 처리하지 못한 조회가 쌓여 예정보다 최대 4.3초 늦어졌다 |
| 10만 명, 5초 간격, 조회마다 새 연결 | 초당 2만 건 | 초당 1,710건. 연결을 맺는 데만 평균 1.16ms가 들었다 |

10만 명이 연결 10만 개를 쓰는 것은 아니다. 사용자는 웹 서버에 요청하고 웹 서버는 열어 둔 DB 연결 몇 개를 돌려 쓴다. 조회 하나가 연결을 0.1~0.3ms만 쥐니 연결 20개로 초당 10만 건까지 받았다. 실험 2의 번호표 발급처럼 폴링도 연결을 짧게 쥐어서 적은 연결로 많이 처리한다.

연결을 돌려 쓰지 않으면 이야기가 달라진다. 조회마다 연결을 새로 맺으면 초당 1,710건에 그쳐 10만 명의 5초 폴링도 받지 못했다. Django는 기본값 `CONN_MAX_AGE = 0`에서 요청이 끝날 때마다 연결을 닫는다. 폴링을 DB로 받으려면 `CONN_MAX_AGE`로 연결을 유지하거나 PgBouncer 같은 커넥션 풀러를 앞에 둬야 한다.

이 숫자는 좋은 조건에서 잰 값이다. pgbench가 DB와 같은 컨테이너에서 돌아 네트워크와 웹 서버를 거치지 않았고 CPU 사용률에는 pgbench 자신도 들어 있다. 그래도 크기는 가늠할 수 있다. 이 실습 DB는 10만 명의 5초 폴링은 여유 있게 받고 1초 폴링은 겨우 받고 100만 명의 5초 폴링은 받지 못했다. 받을 수 있는 경우에도 대부분 "아직"이라는 같은 답을 주려고 DB CPU를 쓴다.

1,000개가 다 팔린 뒤도 문제다. 접수 API는 계속 번호표를 주고 받은 사람은 계속 묻는다. 답은 이미 "품절"로 정해졌는데 그 답을 주려고 DB까지 간다.

## 정리

한정판 1,000개를 오픈하는 순간 10만 명이 주문하는 상황을 붙였다. 결제를 트랜잭션 밖으로 빼 두어서 락에서는 줄을 서지 않았지만 주문은 결제하는 동안 DB 연결을 붙잡았다. 연결 90개까지는 처리량이 연결 수만큼 늘었고 100개를 넘는 연결은 기다리지 못하고 바로 거절됐다.

그래서 번호표를 나눠 주고 정원만큼만 주문 화면에 들이는 대기열을 DB 테이블로 만들었다. 번호표 발급은 짧아서 같은 연결로 주문보다 260배 많이 처리했다. 입장은 2편의 한도 확인과 같은 문제였다. 번호표를 잠가도 판단에 쓴 인원 수는 보호받지 못해 정원을 넘었고 인원 수를 담은 `gate` 행을 조건부 `UPDATE`로 먼저 바꿔야 정원이 지켜졌다. 주문 API는 로그인한 사용자의 `ordering` 번호표를 조건부 `UPDATE`로 소비해서 링크 공유와 중복 주문을 막았다.

이 설계는 사람이 늘면 폴링에서 먼저 무너진다. 100만 명이 5초마다 물으면 초당 20만 건인데 이 실습 DB는 초당 약 12만 건에서 더 받지 못했다. 1,000개가 다 팔린 뒤에도 접수와 폴링은 계속 DB까지 온다.

그런데 이 질문들이 묻는 값은 거의 같다. 지금 몇 번까지 들어갔는지, 아직 남았는지다. 수십만 명이 숫자 두세 개를 읽으려고 원장까지 내려간다. 디스크에 기록하고 트랜잭션으로 지키는 그 원장이다. 이 숫자들을 원장 밖 메모리에 두고 명령 하나로 읽고 줄일 수 있다면 DB는 실제로 주문하는 사람만 받으면 된다. 다음 글에서는 DB 앞에서 이 숫자들을 빠르게 답하는 방법을 다룬다.

연결을 늘릴 수 없으면 연결을 오래 쓰는 사람의 수를 정하고 그 수는 판단에 쓰는 값이 담긴 행 하나로 지킨다.

## 참고

- [PostgreSQL 18 문서: Connections and Authentication](https://www.postgresql.org/docs/18/runtime-config-connection.html)
- [PostgreSQL 18 문서: Identity Columns](https://www.postgresql.org/docs/18/ddl-identity-columns.html)
- [PostgreSQL 18 문서: Sequence Manipulation Functions](https://www.postgresql.org/docs/18/functions-sequence.html)
- [PostgreSQL 18 문서: pgbench](https://www.postgresql.org/docs/18/pgbench.html)
- [Django 5.2 문서: Persistent connections](https://docs.djangoproject.com/en/5.2/ref/databases/#persistent-connections)
- [Django 5.2 문서: update()](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#update)
