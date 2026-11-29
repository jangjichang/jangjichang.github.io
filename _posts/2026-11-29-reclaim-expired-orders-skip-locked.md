---
layout: post
title: "재고 관리로 알아보는 동시성 제어 4편"
category: engineering
tags: ["concurrency-control", "postgresql", "django"]
custom_js:
  - mermaid
---

[3편](/posts/payment-outside-transaction)에서는 주문에 결제를 붙이면서 트랜잭션을 결제 앞뒤로 나눴다. 주문 트랜잭션은 재고 행을 잠그고 재고를 1 줄인 뒤 주문을 결제 대기(`payment_wait`) 상태로 넣고 바로 커밋한다. 결제는 락 없이 하고 결과가 오면 두 번째 트랜잭션에서 주문을 `success`로 바꾸거나 `payment_failed`로 바꾸면서 재고를 되돌린다.

이번에는 결제하지 않고 떠난 주문을 회수하는 작업을 붙였다. 고객이 결제창을 닫으면 주문은 `payment_wait`로 남고 줄어든 재고 1개는 아무도 사지 않았는데 팔 수 없게 된다. 그래서 10분이 지난 결제 대기 주문을 만료 처리하고 재고를 되돌리는 작업을 만들고 하나가 죽어도 회수가 멈추지 않게 두 개를 동시에 돌렸다. 두 작업은 같은 주문을 집어 재고를 두 번 되돌렸다. 찾을 때 `FOR UPDATE`로 잠그자 결과는 맞았지만 뒤의 작업이 앞 작업이 끝나기를 줄 서서 기다렸다. `SKIP LOCKED`를 붙이자 두 작업이 주문을 나눠 가졌는데 둘 다 쓰는 재고 행에서는 여전히 한 줄로 섰다.

| 실험 | 두 번째 작업이 기다린 곳 | 결과 |
|---|---|---|
| 1. 락 없이 찾기 (SQL) | 주문을 바꾸는 `UPDATE` | 같은 주문을 두 번 회수해 재고가 1개 늘었다 |
| 2. 찾을 때 `FOR UPDATE` (SQL) | 주문을 찾는 `SELECT` | 결과는 맞다. 앞 작업이 커밋할 때까지 아무 일도 못 했다 |
| 3. 찾을 때 `FOR UPDATE SKIP LOCKED` (SQL) | 재고를 바꾸는 `UPDATE` | 주문은 나눠 가졌다. 재고 행에서는 한 줄로 섰다 |
| 4. 실험 3을 Django ORM으로, 재고를 되돌리는 시점 비교 | 재고를 언제 되돌리느냐에 따라 다르다 | 주문 6건을 회수하는 데 주문마다 되돌리면 5.04초, 커밋 직전에 한 번 되돌리면 3.13초 |

이 글에서는 이 상황을 두 세션 SQL 실험과 Django ORM 실험으로 재현하고 여러 작업이 같은 테이블에서 일감을 나눠 가져갈 때 무엇을 잠그고 무엇을 건너뛰어야 하는지 정리한다.

## 실험 환경

3편과 같은 PostgreSQL 18 컨테이너(`pg-lab`)의 `shop` 데이터베이스와 Django 5.2 컨테이너를 썼다. 회수 작업은 주문이 들어온 시각을 알아야 하므로 `orders`에 `created_at` 컬럼을 추가했다. 회수한 주문을 나타내는 상태로 `payment_expired`도 추가했다.

```python
from django.db.models.functions import Now


class Order(models.Model):
    class Status(models.TextChoices):
        PAYMENT_WAIT = "payment_wait"
        PAYMENT_FAILED = "payment_failed"
        SUCCESS = "success"
        PAYMENT_EXPIRED = "payment_expired"

    customer = models.ForeignKey(Customer, on_delete=models.PROTECT)
    stock = models.ForeignKey(Stock, on_delete=models.PROTECT)
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.PAYMENT_WAIT)
    created_at = models.DateTimeField(db_default=Now())

    class Meta:
        db_table = "orders"
```

3편에서 본 Django의 `default`는 파이썬에서 채우는 값이라 DB 컬럼에 기본값이 남지 않았다. Django 5.0에 생긴 `db_default`는 DB 컬럼의 기본값이 된다. 마이그레이션은 `created_at` 컬럼을 `DEFAULT (STATEMENT_TIMESTAMP())`로 만들었다. psql에서 `INSERT`할 때 이 컬럼을 빼면 그 문장이 실행된 시각이 들어간다.

실험은 재고 10개에서 고객 9가 20분 전에 1개를 주문하고 결제하지 않은 채 떠난 상태로 시작한다. 재고는 9이고 결제 대기 주문이 1건 있다. 제대로 회수하면 재고는 10으로 돌아와야 한다.

```sql
TRUNCATE orders RESTART IDENTITY;
INSERT INTO customer (id, name) VALUES (9, 'c9');
UPDATE stock SET qty = 9 WHERE id = 1;
INSERT INTO orders (customer_id, stock_id, status, created_at)
VALUES (9, 1, 'payment_wait', now() - interval '20 minutes');   -- id 1
```

두 세션의 문장은 psql 창 두 개에 직접 치는 대신 정해진 순서대로 보내는 Python 스크립트로 실행하고 문장마다 걸린 시간을 쟀다. A의 커밋은 B가 멈추고 몇 초 뒤에 보냈다.

## 회수 작업

회수 작업은 한 트랜잭션에서 10분이 지난 결제 대기 주문을 찾아 `payment_expired`로 바꾸고 재고를 되돌린다. 상태 변경과 재고 복원을 한 트랜잭션에 넣는 이유는 3편의 결제 실패 처리와 같다. 둘 중 하나만 반영되면 영영 팔리지 않는 재고가 생기거나 실제보다 1개를 더 팔게 된다.

```mermaid
flowchart LR
    accTitle: 회수 작업을 붙인 주문 상태
    accDescr: 주문 트랜잭션이 재고를 1 줄이고 주문을 payment_wait 상태로 넣는다. 결제가 성공하면 success, 결제가 실패하면 재고를 1 되돌리며 payment_failed가 된다. 결제 없이 10분이 지나면 회수 작업이 재고를 1 되돌리며 payment_expired로 바꾼다.

    R(["주문 트랜잭션<br/>재고 -1"]) --> W["payment_wait<br/>결제 대기"]
    W -- 결제 성공 --> S["success<br/>주문 성공"]
    W -- "결제 실패, 재고 +1" --> F["payment_failed<br/>결제 실패"]
    W -- "10분 지남, 재고 +1" --> E["payment_expired<br/>회수됨"]
    style E stroke:#78b98c
```

회수 작업이 하나뿐이면 그 작업이 죽었을 때 회수가 멈추고 버려진 주문이 한꺼번에 쌓이면 처리가 밀린다. 그래서 같은 작업을 두 개 띄웠다. 아래 실험의 A와 B는 같은 코드를 실행하는 회수 작업이다.

## 락 없이 회수 작업 두 개 돌리기

A가 주문을 찾아 만료 처리하고 아직 커밋하지 않은 사이에 B가 같은 순서로 실행했다.

```sql
-- 1. A: 회수할 주문 찾기
BEGIN;
SELECT id FROM orders
WHERE status = 'payment_wait' AND created_at < now() - interval '10 minutes';  -- id 1
-- 2. A: 만료 처리와 재고 되돌리기
UPDATE orders SET status = 'payment_expired' WHERE id = 1;    -- UPDATE 1
UPDATE stock SET qty = qty + 1 WHERE id = 1;                  -- UPDATE 1
-- 3. B: 회수할 주문 찾기
BEGIN;
SELECT id FROM orders
WHERE status = 'payment_wait' AND created_at < now() - interval '10 minutes';  -- 바로 id 1
-- 4. B
UPDATE orders SET status = 'payment_expired' WHERE id = 1;    -- 결과가 나오지 않고 멈춘다
-- 5. A
COMMIT;                                                       -- 이 순간 B에 UPDATE 1이 뜬다
-- 6. B
UPDATE stock SET qty = qty + 1 WHERE id = 1;                  -- UPDATE 1
COMMIT;
```

```mermaid
%%{init: {"themeVariables": {"noteBkgColor": "#171717", "noteTextColor": "#f4f4f2", "noteBorderColor": "#858585", "actorBkg": "#0b0b0b", "actorTextColor": "#f4f4f2", "actorBorder": "#d8d8d6", "signalColor": "#d8d8d6", "signalTextColor": "#f4f4f2"}, "sequence": {"width": 110, "actorMargin": 24, "messageFontSize": 15, "noteFontSize": 14, "actorFontSize": 15, "wrap": false}}}%%
sequenceDiagram
    accTitle: 락 없이 회수 작업 두 개가 같은 주문을 회수하는 순서
    accDescr: 작업 A가 일반 SELECT로 주문 1을 찾고 상태를 바꾸고 재고를 1 되돌린다. 커밋 전에 작업 B가 같은 SELECT를 실행하면 기다리지 않고 0.4ms 만에 주문 1을 받는다. B가 주문 1을 바꾸려는 UPDATE는 A의 락을 5,003ms 기다리고, A가 커밋하자 id = 1 조건을 다시 통과해 UPDATE 1이 된다. B도 재고를 1 되돌려 마지막 재고는 11이다.

    participant A as 작업 A
    participant D as DB
    participant B as 작업 B

    A->>D: 1. SELECT
    D-->>A: 주문 1
    A->>D: 2. 주문 1 만료, 재고 +1
    B->>D: 3. SELECT
    D-->>B: 0.4ms 만에 주문 1<br/>커밋 전 값 payment_wait
    B->>D: 4. UPDATE … WHERE id = 1
    rect rgba(210, 123, 123, 0.15)
    Note over D,B: A의 락을 기다린다<br/>5,003ms
    A->>D: 5. COMMIT
    end
    D-->>B: UPDATE 1
    B->>D: 6. 재고 +1, COMMIT
    Note over A,B: 마지막 재고 11
```

B의 첫 `SELECT`는 0.4ms 만에 주문 1을 돌려줬다. A가 주문 1을 바꾸고 아직 커밋하지 않은 때였다. B는 주문을 바꾸는 4번 `UPDATE`에서 멈췄고 A가 커밋하자 5,003ms 만에 `UPDATE 1`을 받았다. 마지막 재고는 11이다. 버려진 주문은 1건인데 재고가 2개 늘었으니 실제로는 없는 1개를 팔게 된다.

PostgreSQL의 기본 격리 수준인 READ COMMITTED에서 일반 `SELECT`는 락을 잡지도 기다리지도 않는다. 문장이 시작하기 전에 커밋된 값을 읽으므로 B는 A가 바꾸기 전 값인 `payment_wait`를 봤다. `UPDATE`는 바꿀 행의 락을 잡아야 해서 A의 커밋을 기다렸다. 기다린 뒤에는 `WHERE` 조건만 최신 값으로 다시 확인하는데 4번의 조건은 `id = 1`뿐이었다. A가 상태를 바꿨어도 id는 그대로라 조건을 통과했다.

1편에서 재고 1개에 주문 두 건이 들어왔을 때와 같은 모양이다. 그때도 판단에 쓴 값은 기다리지 않는 `SELECT`로 읽었고 기다린 것은 그다음 `UPDATE`였다. 막는 방법도 1편의 두 가지가 그대로 통한다. 하나는 4번에 `AND status = 'payment_wait'`를 붙여 `UPDATE 0`이면 재고를 되돌리지 않는 것이고 다른 하나는 찾을 때부터 잠그는 것이다. 여러 작업이 일감을 나눠 갖게 해 주는 `SKIP LOCKED`는 `SELECT`의 잠금 절에 붙는 옵션이라 이 글에서는 두 번째 방법으로 간다.

## 찾을 때 FOR UPDATE로 잠그기

1번과 3번의 `SELECT`에 `FOR UPDATE`를 붙였다. B는 3번에서 주문이 나왔을 때만 만료 처리와 재고 되돌리기를 한다.

```sql
-- 1. A
BEGIN;
SELECT id FROM orders
WHERE status = 'payment_wait' AND created_at < now() - interval '10 minutes'
FOR UPDATE;                                                   -- id 1, 주문 1의 락을 잡는다
-- 2. A
UPDATE orders SET status = 'payment_expired' WHERE id = 1;
UPDATE stock SET qty = qty + 1 WHERE id = 1;
-- 3. B
BEGIN;
SELECT id FROM orders
WHERE status = 'payment_wait' AND created_at < now() - interval '10 minutes'
FOR UPDATE;                                                   -- 결과가 나오지 않고 멈춘다
-- 4. A
COMMIT;                                                       -- 이 순간 B에 빈 결과가 뜬다
-- 5. B: 처리할 주문이 없다
COMMIT;
```

```mermaid
%%{init: {"themeVariables": {"noteBkgColor": "#171717", "noteTextColor": "#f4f4f2", "noteBorderColor": "#858585", "actorBkg": "#0b0b0b", "actorTextColor": "#f4f4f2", "actorBorder": "#d8d8d6", "signalColor": "#d8d8d6", "signalTextColor": "#f4f4f2"}, "sequence": {"width": 110, "actorMargin": 24, "messageFontSize": 15, "noteFontSize": 14, "actorFontSize": 15, "wrap": false}}}%%
sequenceDiagram
    accTitle: 찾을 때 FOR UPDATE로 잠근 회수 작업 두 개의 순서
    accDescr: 작업 A가 SELECT FOR UPDATE로 주문 1을 잠그고 상태를 바꾸고 재고를 1 되돌린다. 작업 B의 SELECT FOR UPDATE는 주문 1의 락을 5,003ms 기다린다. A가 커밋하자 B는 상태 조건을 최신 값으로 다시 확인하고, 주문 1이 이미 payment_expired라서 빈 결과를 받는다. B는 커밋만 하고 마지막 재고는 10이다.

    participant A as 작업 A
    participant D as DB
    participant B as 작업 B

    A->>D: 1. SELECT … FOR UPDATE
    D-->>A: 주문 1, 주문 1 행 락
    A->>D: 2. 주문 1 만료, 재고 +1
    B->>D: 3. SELECT … FOR UPDATE
    rect rgba(210, 123, 123, 0.15)
    Note over D,B: A의 락을 기다린다<br/>5,003ms
    A->>D: 4. COMMIT
    end
    D-->>B: 빈 결과<br/>주문 1은 이미 payment_expired
    B->>D: 5. COMMIT
    Note over A,B: 마지막 재고 10
```

이번에는 B의 3번 `SELECT … FOR UPDATE`가 멈췄다. A가 1번에서 주문 1의 락을 잡았기 때문이다. A가 커밋하자 5,003ms 만에 빈 결과가 돌아왔다. B는 처리할 주문이 없어 커밋만 했고 마지막 재고는 10이다.

B도 기다린 뒤 조건을 다시 확인했다. 실험 1과 다른 점은 다시 확인한 조건에 `status = 'payment_wait'`가 들어 있다는 것이다. A가 커밋한 최신 값은 `payment_expired`라서 주문 1은 조건에서 빠졌다. PostgreSQL 문서도 잠금 절은 조건을 만족하던 행을 잠그지만 그 뒤에 바뀌어 조건을 만족하지 않게 된 행은 돌려주지 않는다고 설명한다.

### 주문이 여러 건이면

결과는 맞았지만 B는 5초 동안 아무 일도 하지 못했다. 버려진 주문이 여러 건일 때도 그런지 보려고 주문을 4건으로 늘리고 작업마다 2건씩 가져가게 했다.

```sql
SELECT id FROM orders
WHERE status = 'payment_wait' AND created_at < now() - interval '10 minutes'
ORDER BY id LIMIT 2
FOR UPDATE;
```

A는 주문 1, 2를 가져갔다. B는 A가 커밋할 때까지 3,003ms를 기다린 뒤 주문 3, 4를 받았다. A가 커밋하자 1, 2는 상태가 바뀌어 조건에서 빠졌고 B는 그다음 행인 3, 4를 잠가 가져왔다. 결과는 맞다. 하지만 B가 기다린 1, 2는 어차피 B가 처리하지 않을 주문이었다. 회수 작업을 몇 개 띄우든 모두 맨 앞의 주문부터 잠그려 하므로 앞 작업이 커밋할 때까지 줄을 선다. 동시에 일하는 작업은 결국 하나다.

## SKIP LOCKED로 나눠 갖기

`SKIP LOCKED`는 잠금 절에 붙이는 옵션으로, 바로 잠글 수 없는 행을 기다리지 않고 건너뛴다. 비슷한 옵션인 `NOWAIT`은 건너뛰지 않고 바로 오류를 낸다. `NOWAIT`은 이번에 돌려 보지 않았다.

주문 4건으로 시작해 작업마다 2건씩 `FOR UPDATE SKIP LOCKED`로 가져갔다. 고객 9, 10, 11, 12가 1개씩 주문하고 모두 떠난 상태라 재고는 6이다.

```sql
-- 1. A
BEGIN;
SELECT id FROM orders
WHERE status = 'payment_wait' AND created_at < now() - interval '10 minutes'
ORDER BY id LIMIT 2
FOR UPDATE SKIP LOCKED;                                       -- 1, 2
-- 2. A
UPDATE orders SET status = 'payment_expired' WHERE id IN (1, 2);
UPDATE stock SET qty = qty + 2 WHERE id = 1;
-- 3. B
BEGIN;
SELECT id FROM orders
WHERE status = 'payment_wait' AND created_at < now() - interval '10 minutes'
ORDER BY id LIMIT 2
FOR UPDATE SKIP LOCKED;                                       -- 바로 3, 4
-- 4. B
UPDATE orders SET status = 'payment_expired' WHERE id IN (3, 4);  -- 바로 UPDATE 2
UPDATE stock SET qty = qty + 2 WHERE id = 1;                  -- 결과가 나오지 않고 멈춘다
-- 5. A
COMMIT;                                                       -- 이 순간 B에 UPDATE 1이 뜬다
-- 6. B
COMMIT;
```

```mermaid
%%{init: {"themeVariables": {"noteBkgColor": "#171717", "noteTextColor": "#f4f4f2", "noteBorderColor": "#858585", "actorBkg": "#0b0b0b", "actorTextColor": "#f4f4f2", "actorBorder": "#d8d8d6", "signalColor": "#d8d8d6", "signalTextColor": "#f4f4f2"}, "sequence": {"width": 110, "actorMargin": 24, "messageFontSize": 15, "noteFontSize": 14, "actorFontSize": 15, "wrap": false}}}%%
sequenceDiagram
    accTitle: SKIP LOCKED로 주문을 나눠 가진 회수 작업 두 개의 순서
    accDescr: 작업 A가 SKIP LOCKED로 주문 1, 2를 잠그고 상태를 바꾸고 재고를 2 되돌린다. 작업 B의 SELECT는 A가 잠근 1, 2를 건너뛰고 0.7ms 만에 주문 3, 4를 잠가 받는다. B는 주문 3, 4의 상태를 바로 바꾸지만 재고를 되돌리는 UPDATE에서 A가 쥔 재고 행 락을 3,005ms 기다린다. A가 커밋하자 B도 끝나고 마지막 재고는 10이다.

    participant A as 작업 A
    participant D as DB
    participant B as 작업 B

    A->>D: 1. SELECT … SKIP LOCKED
    D-->>A: 주문 1, 2 행 락
    A->>D: 2. 주문 1, 2 만료<br/>재고 +2, 재고 행 락
    B->>D: 3. SELECT … SKIP LOCKED
    D-->>B: 0.7ms 만에 주문 3, 4 행 락<br/>1, 2는 건너뛴다
    B->>D: 4. 주문 3, 4 만료 0.2ms
    B->>D: 재고 +2
    rect rgba(210, 123, 123, 0.15)
    Note over D,B: 재고 행 락을 기다린다<br/>3,005ms
    A->>D: 5. COMMIT
    end
    D-->>B: UPDATE 1
    B->>D: 6. COMMIT
    Note over A,B: 마지막 재고 10
```

B의 3번 `SELECT`는 0.7ms 만에 주문 3, 4를 돌려줬다. A가 잠근 1, 2는 건너뛰었다. 주문 3, 4의 상태를 바꾸는 `UPDATE`도 0.2ms 만에 끝났다. 그런데 재고를 되돌리는 `UPDATE`에서 멈췄고 A가 커밋하자 3,005ms 만에 끝났다. 마지막 재고는 10이고 주문 4건은 모두 `payment_expired`다.

주문 행은 작업끼리 나눠 가질 수 있다. 주문 1, 2는 A만, 3, 4는 B만 처리하면 된다. 재고 행은 그럴 수 없다. 어느 주문을 회수하든 같은 재고 행 하나를 바꿔야 하고 A는 2번에서 재고를 바꾼 뒤 커밋할 때까지 그 락을 쥐고 있었다. `SKIP LOCKED`는 나눠 가질 수 있는 행에서만 기다림을 없앤다.

PostgreSQL 문서는 `SKIP LOCKED`가 일관되지 않은 데이터를 보여 준다고 경고한다. 잠긴 행이 결과에서 빠지기 때문이다. 그래서 일반적인 조회에는 맞지 않고 여러 작업이 대기열처럼 쓰는 테이블에서 일감을 나눌 때 쓰라고 한다. 회수 작업이 바로 그 경우다. 주문 수를 세거나 재고를 확인하는 조회에 붙이면 잠긴 행이 빠진 결과를 정답처럼 받게 된다.

검색 색인을 outbox로 옮긴 [글](/posts/search-indexing-with-transactional-outbox)에서 outbox 테이블의 대기 행을 가져와 색인하는 relay가 쓴 것도 이 문법이었다. 그 글에는 relay가 하나뿐이라 두 relay를 동시에 돌려 본 적이 없다고 적었다. 실험 3이 그 상황이다.

## Django ORM으로 옮기기

실험 3을 Django 코드로 옮겼다. `select_for_update(skip_locked=True)`가 `FOR UPDATE SKIP LOCKED`를 붙인다. 재고는 주문을 모두 만료 처리한 뒤 커밋 직전에 한 번에 되돌린다.

```python
import time
from datetime import timedelta

from django.db import transaction
from django.db.models import F
from django.utils import timezone

EXPIRE_AFTER = timedelta(minutes=10)
WORK_SECONDS = 0  # 주문 하나를 처리하는 데 걸리는 시간. 비교 실험에서만 1초로 바꾼다


def expire(order):
    time.sleep(WORK_SECONDS)
    Order.objects.filter(id=order.id).update(status=Order.Status.PAYMENT_EXPIRED)


def find_expired(stock_id, batch, skip_locked):
    return list(
        Order.objects.select_for_update(skip_locked=skip_locked)
        .filter(
            stock_id=stock_id,
            status=Order.Status.PAYMENT_WAIT,
            created_at__lt=timezone.now() - EXPIRE_AFTER,
        )
        .order_by("id")[:batch]
    )


def reclaim(stock_id, batch, skip_locked=True):
    with transaction.atomic():
        orders = find_expired(stock_id, batch, skip_locked)
        for order in orders:
            expire(order)
        if orders:
            Stock.objects.filter(id=stock_id).update(qty=F("qty") + len(orders))
        return [order.id for order in orders]
```

`CaptureQueriesContext`로 두 번째 작업이 보낸 SQL을 확인하면 실험 3과 같은 순서다. 조건의 시각은 DB의 `now()`가 아니라 파이썬에서 계산한 값이 들어간다.

```sql
BEGIN
SELECT "orders"."id", "orders"."customer_id", "orders"."stock_id", "orders"."status", "orders"."created_at" FROM "orders" WHERE ("orders"."created_at" < '2026-11-29 14:37:11.589966+00:00'::timestamptz AND "orders"."status" = 'payment_wait' AND "orders"."stock_id" = 1) ORDER BY "orders"."id" ASC LIMIT 3 FOR UPDATE SKIP LOCKED
UPDATE "orders" SET "status" = 'payment_expired' WHERE "orders"."id" = 4
UPDATE "orders" SET "status" = 'payment_expired' WHERE "orders"."id" = 5
UPDATE "orders" SET "status" = 'payment_expired' WHERE "orders"."id" = 6
UPDATE "stock" SET "qty" = ("stock"."qty" + 3) WHERE "stock"."id" = 1
COMMIT
```

### 재고는 언제 되돌릴까

실험 3에서 A는 재고를 바꾼 뒤 3초 동안 커밋하지 않았다. 회수 작업이 재고를 바꾼 뒤에도 할 일이 남아 있으면 같은 일이 생긴다. 3편에서 결제 실패를 처리한 되돌리기처럼 주문 하나마다 상태를 바꾸고 재고를 1 되돌리는 코드가 그렇다.

```python
def reclaim_restore_each(stock_id, batch):
    with transaction.atomic():
        orders = find_expired(stock_id, batch, skip_locked=True)
        for order in orders:
            expire(order)
            Stock.objects.filter(id=stock_id).update(qty=F("qty") + 1)
        return [order.id for order in orders]
```

회수할 주문이 쌓이면 한 번에 여러 건을 가져와 처리하게 된다. 주문 하나를 처리하는 데 시간이 드는 상황을 흉내 내려고 `WORK_SECONDS`를 1로 두어 `expire()`가 주문마다 1초를 쉬게 했다. 버려진 주문 6건을 스레드 두 개가 3건씩 회수했고 B는 A보다 0.1초 늦게 시작했다. 세 방식 모두 마지막 재고는 10이었다.

| 방식 | A가 끝난 시각 | B가 끝난 시각 | B가 기다린 곳 |
|---|---|---|---|
| `FOR UPDATE`, 재고는 커밋 직전에 한 번 | 3.02초 | 6.03초 | 주문을 찾는 `SELECT`에서 A가 커밋할 때까지 |
| `SKIP LOCKED`, 재고는 주문마다 | 3.02초 | 5.04초 | 첫 재고 `UPDATE`에서 A가 커밋할 때까지 |
| `SKIP LOCKED`, 재고는 커밋 직전에 한 번 | 3.03초 | 3.12초 | 거의 없음 |

<figure class="reclaim-timeline-figure" style="margin: 2rem 0;">
<svg viewBox="0 0 680 452" width="100%" role="img" aria-labelledby="reclaim-timeline-title reclaim-timeline-desc" xmlns="http://www.w3.org/2000/svg" style="display:block;height:auto;max-width:680px" font-family="Pretendard Variable, Pretendard, -apple-system, BlinkMacSystemFont, sans-serif">
<title id="reclaim-timeline-title">회수 작업 두 개가 주문 6건을 3건씩 회수할 때 방식별로 걸린 시간</title>
<desc id="reclaim-timeline-desc">가로축은 0초부터 6초까지의 시간이다. 주문 하나를 처리하는 데 1초가 걸리고 작업 B는 0.1초 늦게 시작한다. FOR UPDATE에 재고를 커밋 직전에 한 번 되돌리면 B는 A가 커밋하는 3.02초까지 기다린 뒤 주문 4~6을 처리해 6.03초에 끝난다. SKIP LOCKED에 재고를 주문마다 되돌리면 A가 1초에 잡은 재고 행 락을 3.02초까지 쥐고, B는 첫 주문을 처리한 1.1초부터 3.02초까지 재고 행을 기다려 5.04초에 끝난다. SKIP LOCKED에 재고를 커밋 직전에 한 번 되돌리면 두 작업이 재고 행 락을 마지막 몇 ms만 쥐고 B는 3.12초에 끝난다.</desc>
<rect x="0.5" y="0.5" width="679" height="451" fill="#090909" stroke="#303030"/>
<text x="24" y="34" fill="#f4f4f2" font-size="17" font-weight="600">FOR UPDATE, 재고는 커밋 직전에 한 번</text>
<text x="24" y="65" fill="#f4f4f2" font-size="15">작업 A</text>
<rect x="120" y="48" width="241.6" height="24" fill="#d8d8d6" fill-opacity="0.22" stroke="#d8d8d6"/>
<text x="128" y="65" fill="#f4f4f2" font-size="13">주문 1~3 처리</text>
<rect x="358.6" y="74" width="3" height="5" fill="#f4f4f2"/>
<text x="24" y="103" fill="#f4f4f2" font-size="15">작업 B</text>
<rect x="128" y="86" width="233.6" height="24" fill="#d27b7b" fill-opacity="0.35"/>
<text x="136" y="103" fill="#f4f4f2" font-size="13">대기</text>
<rect x="361.6" y="86" width="240.8" height="24" fill="#d8d8d6" fill-opacity="0.22" stroke="#d8d8d6"/>
<text x="369.6" y="103" fill="#f4f4f2" font-size="13">주문 4~6 처리</text>
<rect x="599.4" y="112" width="3" height="5" fill="#f4f4f2"/>
<text x="610" y="103" fill="#858585" font-size="14">6.03초</text>
<text x="24" y="152" fill="#f4f4f2" font-size="17" font-weight="600">SKIP LOCKED, 재고는 주문마다</text>
<text x="24" y="183" fill="#f4f4f2" font-size="15">작업 A</text>
<rect x="120" y="166" width="241.6" height="24" fill="#d8d8d6" fill-opacity="0.22" stroke="#d8d8d6"/>
<text x="128" y="183" fill="#f4f4f2" font-size="13">주문 1~3 처리</text>
<rect x="200" y="192" width="161.6" height="5" fill="#f4f4f2"/>
<text x="24" y="221" fill="#f4f4f2" font-size="15">작업 B</text>
<rect x="128" y="204" width="80" height="24" fill="#d8d8d6" fill-opacity="0.22" stroke="#d8d8d6"/>
<text x="136" y="221" fill="#f4f4f2" font-size="13">주문 4</text>
<rect x="208" y="204" width="153.6" height="24" fill="#d27b7b" fill-opacity="0.35"/>
<text x="216" y="221" fill="#f4f4f2" font-size="13">재고 행 대기</text>
<rect x="361.6" y="204" width="161.6" height="24" fill="#d8d8d6" fill-opacity="0.22" stroke="#d8d8d6"/>
<text x="369.6" y="221" fill="#f4f4f2" font-size="13">주문 5, 6 처리</text>
<rect x="361.6" y="230" width="161.6" height="5" fill="#f4f4f2"/>
<text x="531.2" y="221" fill="#858585" font-size="14">5.04초</text>
<text x="24" y="270" fill="#f4f4f2" font-size="17" font-weight="600">SKIP LOCKED, 재고는 커밋 직전에 한 번</text>
<text x="24" y="301" fill="#f4f4f2" font-size="15">작업 A</text>
<rect x="120" y="284" width="242.4" height="24" fill="#d8d8d6" fill-opacity="0.22" stroke="#d8d8d6"/>
<text x="128" y="301" fill="#f4f4f2" font-size="13">주문 1~3 처리</text>
<rect x="359.4" y="310" width="3" height="5" fill="#f4f4f2"/>
<text x="24" y="339" fill="#f4f4f2" font-size="15">작업 B</text>
<rect x="128" y="322" width="241.6" height="24" fill="#d8d8d6" fill-opacity="0.22" stroke="#d8d8d6"/>
<text x="136" y="339" fill="#f4f4f2" font-size="13">주문 4~6 처리</text>
<rect x="366.6" y="348" width="3" height="5" fill="#f4f4f2"/>
<text x="378" y="339" fill="#858585" font-size="14">3.12초</text>
<line x1="120" y1="372" x2="640" y2="372" stroke="#858585"/>
<line x1="120" y1="372" x2="120" y2="379" stroke="#858585"/>
<text x="120" y="398" fill="#858585" font-size="14" text-anchor="middle">0초</text>
<line x1="200" y1="372" x2="200" y2="379" stroke="#858585"/>
<text x="200" y="398" fill="#858585" font-size="14" text-anchor="middle">1초</text>
<line x1="280" y1="372" x2="280" y2="379" stroke="#858585"/>
<text x="280" y="398" fill="#858585" font-size="14" text-anchor="middle">2초</text>
<line x1="360" y1="372" x2="360" y2="379" stroke="#858585"/>
<text x="360" y="398" fill="#858585" font-size="14" text-anchor="middle">3초</text>
<line x1="440" y1="372" x2="440" y2="379" stroke="#858585"/>
<text x="440" y="398" fill="#858585" font-size="14" text-anchor="middle">4초</text>
<line x1="520" y1="372" x2="520" y2="379" stroke="#858585"/>
<text x="520" y="398" fill="#858585" font-size="14" text-anchor="middle">5초</text>
<line x1="600" y1="372" x2="600" y2="379" stroke="#858585"/>
<text x="600" y="398" fill="#858585" font-size="14" text-anchor="middle">6초</text>
<rect x="120" y="420" width="18" height="14" fill="#d8d8d6" fill-opacity="0.22" stroke="#d8d8d6"/>
<text x="144" y="432" fill="#858585" font-size="14">주문 처리, 주문마다 1초</text>
<rect x="330" y="420" width="18" height="14" fill="#d27b7b" fill-opacity="0.35"/>
<text x="354" y="432" fill="#858585" font-size="14">대기</text>
<rect x="420" y="425" width="18" height="5" fill="#f4f4f2"/>
<text x="444" y="432" fill="#858585" font-size="14">재고 행 락을 쥔 구간</text>
</svg>
</figure>

`FOR UPDATE`만 쓰면 B는 A가 주문 3건을 다 처리할 때까지 기다린 뒤에야 자기 주문을 찾았다. 두 작업이 차례로 일해서 6초가 걸렸다.

`SKIP LOCKED`에 재고를 주문마다 되돌리면 B는 첫 주문을 A와 동시에 처리했다. 하지만 A는 첫 주문을 처리한 1초 무렵 재고 행 락을 잡아 커밋하는 3.02초까지 쥐고 있었다. B는 첫 주문을 처리한 뒤 재고 `UPDATE`에서 그동안 기다렸다. 주문을 나눠 가졌는데도 1초만 빨라졌다.

재고를 커밋 직전에 한 번 되돌리면 두 작업이 재고 행 락을 쥐는 시간은 마지막 몇 ms뿐이다. 두 작업이 거의 동시에 끝났고 전체 시간은 3.13초로 절반이 됐다. 3편에서 본 것처럼 같은 행을 잠그는 작업은 한 줄로 서고 걸리는 시간을 정하는 것은 그 락을 쥔 시간이다. 3편에서는 결제하는 동안 쥔 재고 행 락이었고 이번에는 주문을 처리하는 동안 쥔 재고 행 락이었다.

## 정리

3편에서 남은 결제 대기 주문을 정리하려고 회수 작업을 만들고 두 개를 동시에 돌렸다. 일반 `SELECT`는 다른 트랜잭션이 바꾸는 중인 행도 기다리지 않고 커밋된 값을 읽어서 두 작업이 같은 주문을 집었다. 뒤의 `UPDATE`는 기다린 뒤 `WHERE id = 1`만 다시 확인해서 같은 주문을 두 번 회수했고 재고가 1개 늘었다.

찾을 때 `FOR UPDATE`로 잠그자 기다린 작업이 상태 조건을 다시 확인해 이미 회수된 주문을 건너뛰었다. 결과는 맞았지만 모든 작업이 맨 앞 주문부터 잠그려 해서 한 줄로 섰다. `SKIP LOCKED`를 붙이자 남이 잠근 주문을 건너뛰고 다음 주문을 가져가 두 작업이 동시에 일했다. 다만 이 옵션은 대기열처럼 쓰는 테이블에서 일감을 나눌 때만 쓴다.

주문은 나눠 가질 수 있지만 재고 행은 모두가 함께 쓴다. 재고를 주문마다 되돌리면 첫 주문에서 잡은 재고 행 락을 커밋까지 쥐어 주문을 나눈 효과가 대부분 사라졌다. 커밋 직전에 한 번 되돌리자 회수 시간이 절반이 됐다. 이 재고 행은 회수 작업만 쓰는 게 아니다. 1편부터 모든 주문 트랜잭션이 이 행을 잠갔다. 한정판 1,000개를 오픈하는 순간 10만 명이 몰리면 모두가 이 행 하나에 줄을 선다. 다음 글에서는 오픈하는 순간 요청이 몰리는 상황을 다룬다.

작업끼리 나눠 가질 행은 `SKIP LOCKED`로 나눠 잡고 모두가 함께 쓰는 행은 커밋 직전에만 잡는다.

## 참고

- [PostgreSQL 18 문서: SELECT의 잠금 절](https://www.postgresql.org/docs/18/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [PostgreSQL 18 문서: Read Committed Isolation Level](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED)
- [Django 5.2 문서: select_for_update()](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#select-for-update)
- [Django 5.2 문서: Field.db_default](https://docs.djangoproject.com/en/5.2/ref/models/fields/#db-default)
