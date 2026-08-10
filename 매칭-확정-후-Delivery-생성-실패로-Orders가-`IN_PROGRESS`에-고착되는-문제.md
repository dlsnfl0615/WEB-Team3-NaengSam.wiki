# 매칭 확정 후 Delivery 생성 실패로 Orders가 `IN_PROGRESS`에 고착되는 문제

## 요약

부르미와 드리미의 상호 동의가 끝나면 주문은 `IN_PROGRESS`로 전이되고, 매칭 엔진이 `DeliveryService.startDelivery()`를 호출해 `DELIVERY` 행을 생성한다.

기존 구조에서는 주문 상태 변경 트랜잭션이 먼저 커밋된 뒤 별도의 트랜잭션에서 배달을 생성한다. 따라서 `startDelivery()`의 비즈니스 검증이 실패하면 `DELIVERY` 행은 생성되지 않지만, 앞서 커밋된 `ORDERS.order_cd = IN_PROGRESS`는 되돌릴 수 없다.

해결책으로 **배달 시작 전에 판단할 수 있는 비즈니스 검증을 `BoormiService.confirmDreami()`로 이관하고, `startDelivery()`는 검증이 끝난 내부 요청을 실행하는 역할만 담당**하도록 결정했다.

## 배경

매칭 엔진의 인메모리 상태는 비동기 단일 스레드에서만 변경한다. HTTP 요청 스레드는 DB 트랜잭션을 처리한 뒤 이벤트를 발행하고, 트랜잭션이 커밋된 후에만 매칭 엔진에 액션을 제출한다.

현재 상호 동의 이후의 흐름은 다음과 같다.

```text
부르미 확정 HTTP 요청
  └─ BoormiService.confirmDreami() [트랜잭션 A]
       ├─ 확정 대상과 주문 검증
       ├─ ORDERS: PENDING_BOORMI_CONFIRMATION → IN_PROGRESS
       ├─ MATCHING 이력 저장
       └─ BoormiConfirmedEvent 발행
            ↓ AFTER_COMMIT
MatchingService.onBoormiConfirmed()
  └─ 매칭 엔진 큐에 AcceptByBoormi 제출
       └─ MatchingService.applyAcceptByBoormi() [엔진 단일 스레드]
            ├─ 인메모리 오퍼: PENDING_BOORMI_CONFIRMATION → MATCHED
            ├─ DeliveryService.startDelivery() [트랜잭션 B]
            │    └─ DELIVERY 행 저장
            └─ 매칭 엔진의 드리미·오퍼·그룹 정리
```

> `MatchingStartRequestedEvent`는 주문 접수 트랜잭션이 끝난 뒤 **매칭을 시작**하기 위한 이벤트다. 상호 동의 후 **배달을 시작**하는 흐름에서는 `BoormiConfirmedEvent`가 사용된다.

## 문제 상황

기존 `startDelivery()`는 `DELIVERY` 행을 저장하기 전에 다음 비즈니스 조건을 다시 검사한다.

```java
@Transactional
public void startDelivery(UUID orderId, UUID dreamiId, UUID boormiId) {
    Orders order = orderService.getOrder(orderId);

    if (order.getOrderCd() != OrderCd.IN_PROGRESS) {
        throw new BusinessException(DeliveryErrorCode.DELIVERY_START_NOT_ALLOWED);
    }
    if (!userService.getUserInfo(dreamiId).isDreami()) {
        throw new BusinessException(DeliveryErrorCode.DREAMI_NOT_ACTIVATED);
    }

    Delivery delivery = deliveryRepository.save(Delivery.create(orderId, dreamiId, boormiId));
    alarmBoormiDeliveryStartedBySSE(delivery);
    alarmDreamiDeliveryStartedBySSE(delivery);
}
```

예를 들어 확정된 사용자가 활성 드리미가 아니면 다음과 같은 불일치가 생긴다.

| 구분 | 결과 |
| --- | --- |
| 주문 트랜잭션 A | 이미 커밋되어 `ORDERS.order_cd`가 `IN_PROGRESS`로 유지됨 |
| 배달 트랜잭션 B | `DREAMI_NOT_ACTIVATED` 예외로 롤백되어 `DELIVERY` 행이 없음 |
| 매칭 엔진 | 오퍼는 이미 `MATCHED`로 바뀌었지만 예외 때문에 후속 인메모리 정리가 실행되지 않음 |

즉, DB에는 "진행 중인 주문이지만 배달 정보가 없는 상태"가 남고, 매칭 엔진에도 완료되지 않은 오퍼와 그룹이 잔존할 수 있다.

## 원인

핵심 원인은 **하나의 비즈니스 상태 전이가 서로 다른 두 트랜잭션과 인메모리 상태 변경에 걸쳐 있다는 점**이다.

- 트랜잭션 A는 `confirmDreami()`가 끝날 때 커밋된다.
- `BoormiConfirmedEvent`는 `AFTER_COMMIT` 리스너를 거쳐 매칭 엔진에 전달된다.
- `startDelivery()`는 이후 별도의 트랜잭션 B에서 실행된다.
- 트랜잭션 B의 롤백은 이미 커밋된 트랜잭션 A를 되돌릴 수 없다.
- `applyAcceptByBoormi()`는 배달 생성 후에 인메모리 정리를 수행하므로, 배달 생성 예외는 정리까지 중단시킨다.

이 구조에서 트랜잭션 B에 실패 가능한 비즈니스 검증을 두면, 검증 실패가 정상적인 거절이 아니라 복구 경로가 없는 부분 실패가 된다.

## 검토한 해결 방법

### 방법 1. `IN_PROGRESS` 전이를 Delivery에서 담당

`startDelivery()`가 `ORDERS`를 `IN_PROGRESS`로 변경하고 `DELIVERY`를 함께 저장하면 두 DB 변경은 같은 트랜잭션에서 커밋하거나 롤백할 수 있다.

하지만 배달 시작이 실패하면 주문은 `PENDING_BOORMI_CONFIRMATION`에 남는 반면, 매칭 엔진의 오퍼는 이미 `MATCHED`로 전이된 상태가 될 수 있다. 정상 복구를 위해 엔진 상태 롤백, 재처리 또는 재매칭 정책을 추가해야 하며 현재 상태 전이의 책임도 크게 바뀐다.

따라서 현재 문제에 비해 변경 범위와 복구 로직이 커서 채택하지 않았다.

### 방법 2. 이벤트 발행 없이 `confirmDreami()`에서 `startDelivery()`까지 직접 호출

DB 변경을 하나의 HTTP 요청 트랜잭션으로 묶을 수 있지만 매칭 엔진의 인메모리 상태와 DB 상태가 분리된다.

- HTTP 스레드가 DB만 갱신하면 엔진에 드리미와 오퍼가 남아 중복 오퍼 또는 유령 오퍼가 생길 수 있다.
- HTTP 스레드가 인메모리 정리까지 수행하면 엔진 단일 스레드와 동시에 비 thread-safe 자료구조를 변경하게 된다.

이는 매칭 엔진을 단일 기록자 구조로 둔 이유를 훼손하므로 채택하지 않았다.

### 방법 3. 배달 시작의 비즈니스 검증을 `confirmDreami()`로 이관

상호 동의를 확정하는 트랜잭션 A에서 실패 가능한 비즈니스 조건을 모두 확인한다. 검증이 실패하면 주문을 `IN_PROGRESS`로 바꾸거나 `BoormiConfirmedEvent`를 발행하기 전에 요청을 종료한다.

검증을 통과한 뒤 실행되는 `startDelivery()`는 신뢰된 내부 명령으로 보고, 이미 앞 단계에서 보장된 조건을 다시 검사하지 않는다.

이 방법은 다음 장점이 있다.

- 비즈니스 검증 실패 시 `ORDERS`가 `PENDING_BOORMI_CONFIRMATION`에 유지된다.
- 실패한 확정 이벤트가 매칭 엔진에 전달되지 않는다.
- 매칭 엔진의 인메모리 상태는 기존처럼 엔진 단일 스레드에서만 변경한다.
- 현재 이벤트 기반 구조와 상태 전이 책임을 유지하면서 변경 범위를 최소화한다.

따라서 **방법 3을 최종 해결 방향으로 채택했다.**

## 적용 원칙

### `confirmDreami()`에서 검증할 조건

- 요청한 부르미가 주문 소유자인가
- 주문이 `PENDING_BOORMI_CONFIRMATION` 상태인가
- `offerId`에 대응하는 확정 대상 드리미가 존재하는가
- 확정 대상 사용자가 확정 시점에 활성 드리미인가

활성 드리미 검증은 반드시 `order.confirmDreami(dreamiId)` 호출과 `BoormiConfirmedEvent` 발행보다 먼저 수행한다.

```java
UUID dreamiId = matchingService.findDreamiIdByOfferId(offerId)
        .orElseThrow(() -> new BusinessException(OrderErrorCode.NO_DREAMI_TO_CONFIRM));

if (!userService.getUserInfo(dreamiId).isDreami()) {
    throw new BusinessException(DeliveryErrorCode.DREAMI_NOT_ACTIVATED);
}

order.confirmDreami(dreamiId);
// 매칭 이력 저장 후 BoormiConfirmedEvent 발행
```

이 결정에서 "활성 드리미"의 기준 시점은 **배달 레코드 생성 시점이 아니라 부르미의 최종 확정 시점**이다.

### `startDelivery()`의 책임

`startDelivery()`는 다음 작업만 수행한다.

- 전달받은 `orderId`, `dreamiId`, `boormiId`로 `Delivery` 생성
- `DELIVERY` 행 저장
- 부르미와 드리미에게 배달 시작 SSE 요청

`ORDERS`의 `IN_PROGRESS` 상태와 활성 드리미 여부는 앞선 확정 흐름이 보장하는 선행 조건으로 취급한다. 동일한 비즈니스 검증을 `startDelivery()`에서 다시 수행하지 않는다.

## 기대 결과

```text
[검증 실패]
confirmDreami() 검증 실패
  → 주문 상태 변경 없음
  → 매칭 이력 저장 없음
  → BoormiConfirmedEvent 발행 없음
  → 엔진 상태 변경 없음
  → DELIVERY 생성 시도 없음

[검증 성공]
confirmDreami() 커밋
  → 주문 IN_PROGRESS
  → AFTER_COMMIT 이벤트로 엔진 액션 실행
  → DELIVERY 생성
  → 엔진 인메모리 상태 정리
```

## 검증 항목

- 비활성 드리미 확정 시 `DREAMI_NOT_ACTIVATED` 예외가 발생한다.
- 비활성 드리미 확정 시 주문이 `PENDING_BOORMI_CONFIRMATION`에 머문다.
- 비활성 드리미 확정 시 매칭 이력이 저장되지 않고 `BoormiConfirmedEvent`도 발행되지 않는다.
- 정상 확정 시 주문이 `IN_PROGRESS`로 바뀌고 확정된 `dreamiId`가 저장된다.
- 정상 확정 이벤트 처리 후 주문에 대응하는 `DELIVERY` 행이 한 건 생성된다.
- 정상 배달 시작 후 매칭 엔진에서 드리미, 오퍼, 주문 제안 그룹이 정리된다.

## 남는 한계

이 결정은 `DREAMI_NOT_ACTIVATED` 같은 **예측 가능한 비즈니스 검증 실패**로 주문이 고착되는 문제를 해결한다. 다음 상황까지 원자적으로 보장하는 것은 아니다.

- `DELIVERY` 저장 시 DB 장애 또는 제약 조건 위반
- 주문 커밋 직후 프로세스가 종료되어 이벤트 처리가 유실되는 경우
- 매칭 엔진 큐 제출 실패

이러한 장애까지 보장해야 한다면 이벤트 영속화(Transactional Outbox), 재시도, 배달 생성의 멱등성 및 `IN_PROGRESS` 주문과 `DELIVERY` 누락을 탐지하는 복구 절차를 별도로 검토해야 한다.
