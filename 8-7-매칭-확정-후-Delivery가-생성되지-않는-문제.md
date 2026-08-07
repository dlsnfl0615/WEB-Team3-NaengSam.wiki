# [2026-08-07] 매칭 확정 후 Delivery가 생성되지 않는 고아 Order 문제

## 개요

매칭이 완료되면 주문 상태를 `IN_PROGRESS`로 변경하고 해당 주문의 `Delivery` 행을 생성한다.

이 과정에서 `Delivery` 생성이 예외로 실패하면 주문만 `IN_PROGRESS`로 남을 수 있었다. 이후 배달 관련 API는
`Delivery`를 찾지 못하고, 활성 주문 수 집계에는 계속 포함되므로 사용자가 새 배달을 시작하지 못하는 고아 주문이 된다.

## 기대하는 불변식

다음 조건은 항상 함께 만족해야 한다.

> `ORDERS.order_cd = IN_PROGRESS`인 주문에는 정확히 하나의 `DELIVERY` 행이 존재해야 한다.

따라서 주문 상태 전이와 Delivery 생성은 각각 독립적인 성공으로 취급하면 안 된다.
이번 `AFTER_COMMIT` 이벤트 적용은 이 불변식을 깨뜨리던 커밋 시점 경쟁 조건을 제거하지만, 커밋 이후 Delivery 생성 실패까지
막아 불변식을 완전히 보장하는 것은 아니다.

## 문제가 발생한 흐름

```mermaid
sequenceDiagram
    participant Client as 확정 요청
    participant OrderTx as 주문 트랜잭션
    participant Engine as 매칭 엔진 스레드
    participant DeliveryTx as 배송 트랜잭션

    Client->>OrderTx: 드리미 최종 확정
    OrderTx->>OrderTx: Order를 IN_PROGRESS로 변경
    OrderTx->>Engine: acceptByBoormi 작업 제출
    Note over OrderTx,Engine: 이 시점에는 주문 트랜잭션이 아직 커밋 전일 수 있음
    Engine->>DeliveryTx: startDelivery 호출
    DeliveryTx-->>Engine: 예외 발생 및 Delivery 롤백
    Engine->>Engine: 예외를 로그로 남기고 작업 종료
    OrderTx->>OrderTx: Order 변경 커밋
```

매칭 엔진은 별도 스레드에서 동작한다. 따라서 `DeliveryService.startDelivery()`에 `@Transactional`이 있어도 주문을
변경한 트랜잭션에 참여하지 않고 새로운 트랜잭션을 시작한다.

이 구조에서는 다음 두 문제가 모두 발생할 수 있다.

### 1. 주문 커밋 전 Delivery 생성 시도

매칭 엔진이 빠르게 작업을 가져가면 주문 트랜잭션이 커밋되기 전에 `startDelivery()`가 실행된다. 이때 다른 트랜잭션에서는
아직 주문 상태가 `PENDING_BOORMI_CONFIRMATION`으로 보이기 때문에 배달 시작 상태 검증에 실패할 수 있다.

### 2. 주문 커밋 후 Delivery 생성 실패

주문이 정상적으로 `IN_PROGRESS`로 커밋된 뒤에도 드리미 활성 상태 검증, 사용자 조회, DB 제약조건 등의 이유로 Delivery
트랜잭션이 실패할 수 있다. 이 경우 Delivery만 롤백되고 이미 커밋된 주문 상태는 되돌아가지 않는다.

또한 매칭 엔진은 소비 스레드가 종료되지 않도록 액션 실행 중 발생한 예외를 잡아 로그만 남긴다. 실패한 작업을 다시 수행할
내구성 있는 재시도 수단이 없으므로 고아 주문이 영구적으로 남는다.

## 원인

직접적인 원인은 주문 트랜잭션 안에서 커밋을 기다리지 않고 `acceptByBoormi()`를 호출해 인메모리 액션을 제출한 것이다.

- `Order`의 `IN_PROGRESS` 전이와 `Matching` 저장은 요청 스레드의 트랜잭션에서 처리한다.
- `Delivery` 생성은 매칭 엔진의 별도 스레드와 별도 트랜잭션에서 처리한다.
- 인메모리 액션은 DB 커밋 전에 제출될 수 있다.
- Delivery 생성 실패가 앞서 커밋된 Order에 전파되지 않는다.
- 실패한 매칭 액션을 복구할 영속 이벤트나 재시도 상태가 없다.

`@Transactional`은 스레드를 넘어 전파되지 않는다. 두 메서드에 각각 `@Transactional`을 선언하더라도 서로 다른 스레드에서
실행된다면 하나의 원자적 작업이 되지 않는다.

## 적용할 해결 방향

`ApplicationEventPublisher`로 매칭 확정 이벤트를 발행하고, `@TransactionalEventListener`의 `AFTER_COMMIT` 단계에서
`acceptByBoormi()`를 호출한다.

주문 확정 트랜잭션 안에서는 DB 상태만 변경하고 매칭 엔진 액션을 직접 제출하지 않는다. 트랜잭션이 정상적으로 커밋된 이후에만
리스너가 호출되므로, 매칭 엔진은 커밋된 `IN_PROGRESS` 주문을 기준으로 `startDelivery()`를 수행할 수 있다.

```mermaid
sequenceDiagram
    participant Client as 확정 요청
    participant Tx as 주문 확정 트랜잭션
    participant DB
    participant Publisher as Event Publisher
    participant Listener as AFTER_COMMIT 리스너
    participant Engine as 매칭 엔진
    participant DeliveryTx as 배송 트랜잭션

    Client->>Tx: 드리미 최종 확정
    Tx->>DB: Order를 IN_PROGRESS로 변경
    Tx->>DB: Matching 저장
    Tx->>Publisher: MatchingConfirmedEvent 발행
    alt 주문 확정 트랜잭션 롤백
        Tx->>DB: Order와 Matching 롤백
        Note over Publisher,Listener: AFTER_COMMIT 리스너는 실행되지 않음
    else 주문 확정 트랜잭션 커밋
        Tx->>DB: Order와 Matching 커밋
        Publisher->>Listener: 커밋 이후 이벤트 전달
        Listener->>Engine: acceptByBoormi 작업 제출
        Engine->>Engine: 오퍼를 MATCHED로 변경
        Engine->>DeliveryTx: startDelivery 호출
        alt Delivery 생성 성공
            DeliveryTx->>DB: Delivery 생성 및 커밋
            Engine->>Engine: 인메모리 오퍼와 제안 그룹 정리
        else Delivery 생성 실패
            DeliveryTx->>DeliveryTx: 롤백
            Engine->>Engine: 예외 로그 기록, 그룹은 남음
        end
    end
```

구조적으로는 다음 순서를 따른다.

1. 주문 소유권, 주문 상태, 확정할 드리미를 검증한다.
2. 주문에 드리미를 배정하고 `IN_PROGRESS`로 변경한다.
3. 매칭 성사 이력을 저장한다.
4. `ApplicationEventPublisher`로 매칭 확정 이벤트를 발행한다.
5. 주문 확정 트랜잭션을 커밋한다.
6. `AFTER_COMMIT` 리스너에서 `matchingService.acceptByBoormi(offerId)`를 호출한다.
7. 매칭 엔진이 오퍼를 `MATCHED`로 변경하고 `startDelivery()`를 실행한다.
8. Delivery 생성에 성공하면 인메모리 오퍼와 제안 그룹을 정리한다.

구현 형태는 다음과 같다.

```java
@Transactional
public void confirmDreami(UUID boormiId, UUID orderId, UUID offerId) {
    // 주문 및 오퍼 검증
    // Order를 IN_PROGRESS로 변경
    // Matching 이력 저장

    eventPublisher.publishEvent(new MatchingConfirmedEvent(offerId));
}

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void acceptByBoormiAfterCommit(MatchingConfirmedEvent event) {
    matchingService.acceptByBoormi(event.offerId());
}
```

이벤트는 트랜잭션 내부에서 발행되지만 리스너는 커밋 이후에 실행된다. 주문 확정 트랜잭션이 롤백되면
`acceptByBoormiAfterCommit()`은 호출되지 않는다.

### 해결되는 문제

- 매칭 엔진이 주문 커밋 전에 `startDelivery()`를 실행하는 경쟁 조건
- 별도 트랜잭션에서 아직 `PENDING_BOORMI_CONFIRMATION`인 주문을 읽어 배달 시작 검증에 실패하는 문제
- 주문 확정 트랜잭션이 롤백됐는데 인메모리 오퍼만 `MATCHED`로 변경되는 문제

### 남아 있는 위험

이 방식은 Order와 Delivery를 하나의 트랜잭션으로 묶는 방식이 아니다. 주문이 정상 커밋된 후 다음과 같은 이유로
`startDelivery()`가 실패하면 Order는 여전히 `IN_PROGRESS`로 남을 수 있다.

- 드리미 활성 상태 검증 실패
- 사용자 또는 주문 조회 실패
- Delivery 저장 중 DB 예외
- 애플리케이션 종료로 인한 인메모리 액션 유실

현재 매칭 엔진은 오퍼를 `MATCHED`로 변경한 다음 `startDelivery()`를 호출한다. Delivery 생성에서 예외가 발생하면 제안 그룹은
정리되지 않지만 오퍼 상태는 이미 `MATCHED`이므로 동일한 수락 액션을 단순 재실행할 수 없다.

따라서 이번 변경은 커밋 시점 경쟁 조건을 우선 제거하는 해결책이다. 커밋 이후 Delivery 생성 실패까지 자동 복구하려면
`startDelivery()`의 멱등성, 실패 상태 기록, 재시도 또는 고아 주문 복구 작업을 별도로 설계해야 한다.

## 멱등성과 DB 안전장치

재시도나 동시 요청으로 한 주문에 Delivery가 여러 개 생성되는 것을 막으려면 `DELIVERY.order_id`에 유니크 제약조건이
필요하다.

```sql
ALTER TABLE DELIVERY
    ADD CONSTRAINT UQ_DELIVERY_ORDER_ID UNIQUE (order_id);
```

애플리케이션에서도 동일 주문의 Delivery가 이미 존재할 때 기존 성공으로 처리할지, 명확한 중복 요청 예외를 반환할지 정책을
정해야 한다. 어떤 정책을 선택하더라도 최종 방어선은 DB 유니크 제약조건이어야 한다.

## 선택하지 않은 해결책

### Delivery 실패 시 Order를 다시 되돌리는 보상 처리

보상 처리 자체가 실패할 수 있고, 이미 실행된 인메모리 상태 변경이나 알림까지 함께 복원하기 어렵다. 같은 DB 안에서 처리할
수 있는 작업이므로 사후 보상보다 단일 트랜잭션이 단순하고 안전하다.

### Delivery 생성 이벤트를 직접 발행

Delivery 생성 자체를 이벤트 리스너가 직접 담당하면 매칭 엔진의 단일 스레드 직렬화 흐름을 우회하게 된다. 현재 구조에서는
매칭 확정 이벤트만 발행하고, `AFTER_COMMIT` 리스너가 매칭 엔진에 `acceptByBoormi()` 액션을 제출하도록 책임을 유지한다.

### 예외 발생 시 무조건 재시도

비활성 드리미처럼 재시도로 해결되지 않는 비즈니스 오류가 있고, 멱등성과 유니크 제약 없이 재시도하면 중복 Delivery를 만들 수
있다.

### 고아 주문 정리 스케줄러만 추가

운영 안전망으로는 의미가 있지만 원자성 문제를 해결하지 못한다. 스케줄러가 멈추거나 복구에 실패하면 고아 주문이 다시 남는다.

## 검증 항목

서비스 단위 테스트만으로는 실제 Spring 프록시와 트랜잭션 커밋 시점을 검증하기 어렵기 때문에 통합 테스트가 필요하다.

- 주문 확정 트랜잭션 안에서는 `acceptByBoormi()`가 호출되지 않는지 확인
- 주문 확정 트랜잭션이 커밋된 후 `acceptByBoormi()`가 정확히 한 번 호출되는지 확인
- 주문 확정 트랜잭션이 롤백되면 `acceptByBoormi()`가 호출되지 않는지 확인
- 매칭 엔진의 `startDelivery()`가 커밋된 `IN_PROGRESS` 주문을 조회하는지 확인
- 정상 처리 시 Order가 `IN_PROGRESS`이고 Delivery가 정확히 한 건인지 확인
- 같은 확정 요청을 반복하거나 동시에 보내도 Delivery가 한 건만 존재하는지 확인
- Delivery 생성 실패 시 오퍼는 `MATCHED`, 제안 그룹은 미정리 상태로 남는지 확인
- Delivery 생성 실패 후 재시도 또는 운영 복구 대상이 식별되는지 확인

## 운영 데이터 점검

이미 발생한 고아 주문은 다음 쿼리로 찾을 수 있다.

```sql
SELECT o.order_id,
       o.boormi_id,
       o.dreami_id,
       o.order_cd
FROM ORDERS o
LEFT JOIN DELIVERY d ON d.order_id = o.order_id
WHERE o.order_cd = 'IN_PROGRESS'
  AND d.delivery_id IS NULL;
```

조회된 주문은 일괄적으로 상태를 변경하기 전에 매칭 이력, 결제 상태, 드리미 활성 상태를 함께 확인해야 한다. 실제 업무 상태에
따라 Delivery 생성을 재시도하거나 주문을 확정 대기 상태로 복구하는 방식이 달라질 수 있다.

## 결론

이번 문제의 직접적인 원인은 주문 확정 트랜잭션이 커밋되기 전에 비동기 매칭 액션을 제출해, 별도 스레드가 아직 반영되지 않은
주문 상태를 조회할 수 있었던 것이다.

이번에 적용할 핵심 원칙은 다음과 같다.

> 주문 트랜잭션에서는 매칭 확정 이벤트만 발행하고, 인메모리 `acceptByBoormi()` 액션은 DB 커밋 이후에 제출한다.

이벤트 기반 처리로 커밋 전 실행 경쟁은 제거할 수 있다. 다만 커밋 이후 Delivery 생성 실패는 별도의 복구 과제로 남으므로,
멱등성 및 재시도 전략과 운영 점검을 함께 준비해야 한다.
