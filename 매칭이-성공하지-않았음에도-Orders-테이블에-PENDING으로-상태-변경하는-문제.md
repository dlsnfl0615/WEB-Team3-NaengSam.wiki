## 개요

여러 드리미가 같은 주문(오퍼)에 동시에 "수락" 버튼을 누르면, 이미 확정된 주문을 나중에 커밋된(선착순에서 진) 트랜잭션이 되돌려버리는 동시성 버그가 있었습니다. 부하테스트 기준 200건 중 4건(약 1%)에서 재현됐고, 그중 1건은 실제로 배달이 시작되지 않는 서비스 장애로 이어졌습니다.

원인은 `DreamiService.acceptOffer()`가 주문의 현재 상태를 확인하지 않고 무조건 상태를 전이시키던 read-check-write 레이스였습니다. `OrderRepository.findByOrderId`에 `PESSIMISTIC_WRITE` 락을 걸어 check-then-act를 직렬화하는 방식으로 해결했습니다.

이 문서는 이 버그가 왜 발생했는지, 어떤 해결책들을 검토했는지, 왜 비관적 락을 최종적으로 선택했는지를 처음 이 코드를 보는 사람도 따라올 수 있게 정리합니다.

## 배경 지식: 오퍼(제안)와 수락 흐름

이 프로젝트에서 배달원을 "드리미", 주문자를 "부르미"라고 부릅니다. 매칭은 다음 순서로 진행됩니다.

1. 부르미가 주문을 등록하면 매칭 엔진(`MatchingService`, 인메모리)이 주변의 온라인 드리미들에게 **오퍀(제안, `MatchOffer`)**을 발송합니다. 하나의 주문에는 여러 드리미에게 동시에 제안이 나갈 수 있습니다(`OrderOfferGroup`이 한 주문에 걸린 제안들을 묶어서 관리).
2. 드리미들은 각자의 화면에서 이 제안을 보고 **선착순으로** 수락 버튼을 누를 수 있습니다. 즉 같은 주문에 대해 여러 드리미가 거의 동시에 `POST /api/v1/dreami/offers/{offerId}/accept`를 호출할 수 있는 구조입니다.
3. 한 드리미가 수락하면 주문은 `PENDING_BOORMI_CONFIRMATION`(부르미의 최종 확인 대기) 상태가 되고, 부르미가 확정하면 `IN_PROGRESS`(배달 중)로 넘어갑니다.
4. 나머지 드리미들에게는 "마감됨"을 엔진이 뒤늦게 알려줍니다.

문제는 3번 단계, **"여러 드리미의 수락 요청이 동시에 들어왔을 때 DB에 무슨 일이 벌어지는가"**에 있었습니다.

`Orders` 엔티티의 상태(`order_cd`)는 다음과 같습니다.

```java
public enum OrderCd {
    MATCHING,                     // 매칭 중 (제안 발송됨, 아직 아무도 수락 전)
    PENDING_BOORMI_CONFIRMATION,  // 드리미가 수락하고 부르미가 수락할 때까지 대기
    IN_PROGRESS,                  // 배달(또는 픽업) 중
    WAITING_CONFIRMATION,         // 사용 X
    COMPLETED,                    // 배달 완료
    CANCELLED,                    // 취소됨
    CLAIM_REVIEW                  // 클레임 리뷰 중
}
```

## 1. 문제: 상태를 확인하지 않는 무조건 쓰기

### 1.1 문제가 된 코드

수정 전 `DreamiService.acceptOffer()`는 다음과 같았습니다(`123cd76b`의 부모 커밋 기준).

```java
@Transactional
public void acceptOffer(UUID offerId, UUID dreamiId) {
    if (!matchingService.isDreamiOfferOwner(offerId, dreamiId)) {
        throw new BusinessException(MatchingErrorCode.NOT_OFFER_OWNER);
    }
    UUID orderId = matchingService.findOrderIdByOfferId(offerId)
            .orElseThrow(() -> new BusinessException(OrderErrorCode.ORDER_NOT_FOUND));
    Orders order = orderRepository.findById(orderId)
            .orElseThrow(() -> new BusinessException(OrderErrorCode.ORDER_NOT_FOUND));

    order.markPendingBoormiConfirmation();   // MATCHING인지 확인 없이 무조건 전이

    eventPublisher.publishEvent(new DreamiAcceptedEvent(offerId));
}
```

`isDreamiOfferOwner`는 "이 제안이 나에게 온 것인가"만 확인할 뿐, 그 제안이 지금도 살아있는 상태(`OFFERED`)인지는 보지 않습니다. 그리고 `order.getOrderCd()`가 이미 `PENDING_BOORMI_CONFIRMATION`이든 `MATCHING`이든 상관없이 항상 `markPendingBoormiConfirmation()`을 호출해 상태를 덮어씁니다.

### 1.2 왜 위험한가 — 동시성 시나리오

선착순에서 진 드리미(늦게 커밋되는 트랜잭션)도 이 코드를 그대로 통과하기 때문에, 두 트랜잭션이 서로의 결과를 모르는 채로 같은 주문을 각자 갱신하게 됩니다.

```mermaid
sequenceDiagram
    participant D1 as 드리미 A (선착순 승자)
    participant D2 as 드리미 B (선착순 패자, 늦게 커밋)
    participant DB as ORDERS 테이블
    participant BR as 부르미

    D1->>DB: (Tx-A) 주문 조회 → order_cd = MATCHING
    D2->>DB: (Tx-B) 주문 조회 → order_cd = MATCHING (같은 스냅샷)
    D1->>DB: (Tx-A) markPendingBoormiConfirmation() → PENDING_BOORMI_CONFIRMATION, dreami_id=A
    D1->>DB: (Tx-A) commit
    BR->>DB: 부르미 확정 → order_cd = IN_PROGRESS, dreami_id=A 유지
    Note over DB: 이 시점에 배달(DELIVERY)이 이미 생성됨
    D2->>DB: (Tx-B) markPendingBoormiConfirmation() 실행 (여전히 자기 스냅샷 기준)
    D2->>DB: (Tx-B) commit — dirty checking이 Tx-B가 읽었던 낡은 값 전체를 덮어씀
    Note over DB: order_cd가 다시 PENDING_BOORMI_CONFIRMATION으로,<br/>dreami_id가 null로 되돌아감 (전체 컬럼 UPDATE)
    Note over DB,BR: DELIVERY는 이미 생성돼 살아있는데<br/>ORDERS만 되감겨 두 테이블이 불일치
```

이 시나리오에서 두 가지가 겹쳐서 피해를 키웁니다.

- **check-then-act에 락이 없음**: Tx-A와 Tx-B가 같은 `MATCHING` 스냅샷을 동시에 읽고, 둘 다 "통과"로 판단합니다. 나중에 커밋되는 쪽이 최종 승자가 되어버립니다.
- **전체 컬럼 dirty-checking UPDATE**: `Orders`에 `@Version`도 `@DynamicUpdate`도 없어서, Hibernate는 변경된 컬럼만이 아니라 엔티티의 **모든 컬럼**을 UPDATE에 포함시킵니다. Tx-B는 자기 트랜잭션이 시작될 때 읽은 낡은 스냅샷(`dreami_id=null`, `order_cd=MATCHING`이었다가 코드로 바꾼 `PENDING_BOORMI_CONFIRMATION`)을 그대로 갖고 있다가, 커밋 시점에 그 낡은 값들까지 통째로 다시 써버립니다. 그 결과 Tx-A가 이미 확정해놓은 `dreami_id=A`, `order_cd=IN_PROGRESS`까지 함께 지워집니다.

## 2. 이 문제로 실제 발생한 장애

- 부하테스트 200건 중 4건(≈1%)에서, 이미 `IN_PROGRESS`로 확정된 주문이 나중에 커밋된 패자 트랜잭션에 의해 `order_cd=PENDING`(정확히는 `PENDING_BOORMI_CONFIRMATION`), `dreami_id=null`로 되돌아갔습니다. 이때 `DELIVERY`는 이미 생성되어 살아있는데 `ORDERS`만 되감겨 두 테이블 사이 정합성이 깨졌습니다.
- 그중 1건은 되감기가 **배달 시작 처리보다 먼저** 발생했습니다. 매칭 엔진이 주문을 재조회했을 때 `IN_PROGRESS`가 아니라고 판단해 배달 자체가 시작되지 않는 실제 서비스 장애로 이어졌습니다.
- 나머지 사례들은 SSE `DELIVERY_STARTED_*` 알림이 드리미/부르미에게 전달되지 않는 현상으로 나타났습니다. 이는 별개의 SSE 버그가 아니라, `ORDERS` 상태가 예상과 다르게 되감긴 결과로 알림 발송 조건이 성립하지 않아 생긴 이 문제의 하위 증상입니다.

## 3. 검토한 해결책과 트레이드오프

동시성 문제를 해결하는 5가지 방식을 비교했습니다.

#### ① if 조건문 가드 (락 없이 상태만 확인)

```java
if (order.getOrderCd() != OrderCd.MATCHING) {
    throw new BusinessException(MatchingErrorCode.NOT_ACCEPTABLE_STATUS);
}
```

- 장점: 구현이 가장 간단합니다.
- 단점: 확인(check)과 쓰기(write) 사이에는 여전히 시간차가 있습니다. 두 트랜잭션이 "진짜 동시에" `MATCHING`을 읽으면 둘 다 이 if문을 통과해버립니다. 즉 근본 원인인 레이스 자체를 막지 못합니다.

#### ② 낙관적 락 (`@Version`)

- 장점: JPA 표준 방식이고, 엔티티 중심 코드 스타일을 유지할 수 있습니다.
- 단점: `Orders`에 버전 컬럼을 추가하는 스키마 변경이 필요합니다. 게다가 충돌은 즉시 알 수 있는 게 아니라 **커밋(flush) 시점**에야 `OptimisticLockException`으로 터지는데, 이걸 잡아서 비즈니스 예외로 변환하는 처리가 따로 필요합니다. 지금 구조(수락 즉시 커밋 → `AFTER_COMMIT` 이벤트로 매칭 엔진에 제출)와 맞물리면 예외 처리 지점이 하나 더 생겨 복잡도가 늘어납니다.

#### ③ 비관적 락 (`@Lock(PESSIMISTIC_WRITE)`)

- 장점: 락을 잡은 트랜잭션이 끝날 때까지 나머지는 대기하고, 대기가 끝나면 최신 상태를 다시 읽게 되므로 확실하게 순차 처리됩니다. 이해하기도 쉽습니다.
- 단점: 락을 기다리는 대기 행렬이 생깁니다. 경합하는 드리미 수가 많아질수록 대기 비용이 늘어납니다(다만 이 서비스에서는 한 주문에 경합하는 드리미 수 자체가 작아 문제되지 않습니다 — 5번 참고).

#### ④ `@DynamicUpdate`

- 장점: "낡은 스냅샷이 다른 컬럼까지 덮어쓰는" 증상, 즉 앞의 시나리오에서 Tx-B가 `dreami_id`까지 지워버리는 부분을 완화할 수 있습니다.
- 단점: ③(비관적 락)을 채택하면 락 안에서 항상 최신값을 다시 읽고 검증하므로, 애초에 낡은 스냅샷으로 쓰는 상황 자체가 발생하지 않습니다. 즉 ③과 함께 쓰면 불필요한 대증요법입니다.

#### ⑤ 조건부 UPDATE (`WHERE order_cd='MATCHING'`인 네이티브 쿼리)

```sql
UPDATE ORDERS
SET order_cd = 'PENDING_BOORMI_CONFIRMATION', dreami_id = :dreamiId
WHERE order_id = :orderId AND order_cd = 'MATCHING'
```

- 장점: 확인과 쓰기가 완전히 원자적입니다(DB가 보장). 스키마 변경이 필요 없고, 영향받은 행 수(0 또는 1)로 성공/실패를 즉시 판단할 수 있습니다. 이 코드베이스의 다른 곳(`UploadSessionRepository.markConsumedIfIssued`)에서 이미 쓰이는 패턴이기도 합니다.
- 단점: 영속성 컨텍스트(JPA가 관리하는 엔티티 캐시)를 **우회**하는 방식입니다. 지금 `acceptOffer`는 같은 트랜잭션에서 다른 엔티티를 함께 건드리지 않으므로 당장은 안전하지만, 나중에 이 메서드에 로직이 추가되어 같은 트랜잭션 안에서 다른 엔티티를 함께 다루게 되면, 네이티브 UPDATE와 영속성 컨텍스트 사이의 불일치로 인한 위험이 재발할 수 있습니다. 실제로 이런 계열의 사고가 이 프로젝트에 이미 한 번 있었습니다 — 7번에서 다룹니다.

### "락만 걸면 해결되는 것 아닌가?"에 대한 확인

락을 도입할 때 흔히 하는 오해가 있습니다. **락은 "동시에 들어오지 못하게" 순서를 강제할 뿐, 락을 잡은 다음에 무엇을 할지는 여전히 코드가 판단해야 합니다.** 아래 두 시나리오를 비교하면 그 차이가 드러납니다.

```mermaid
sequenceDiagram
    participant A as 드리미 A
    participant B as 드리미 B
    participant DB as ORDERS (락 대상 행)

    rect rgb(255, 235, 235)
    Note over A,B,DB: 시나리오 1 — 락만 걸고 여전히 무조건 쓰기 (틀린 방식)
    A->>DB: 락 획득
    A->>DB: 상태 확인 없이 PENDING으로 값 수정
    A->>DB: 락 해제 (커밋)
    B->>DB: (A가 끝날 때까지 대기) 락 획득
    B->>DB: 상태 확인 없이 PENDING으로 값 수정 → A의 결과를 그대로 덮어씀
    B->>DB: 락 해제 (커밋)
    Note over DB: 순서만 강제됐을 뿐, 문제가 그대로 재현됨
    end

    rect rgb(230, 245, 230)
    Note over A,B,DB: 시나리오 2 — 락 + 락 안에서 재확인 (채택한 방식)
    A->>DB: 락 획득 (FOR UPDATE로 조회)
    A->>DB: 상태 확인 → MATCHING 맞음
    A->>DB: PENDING으로 수정 후 락 해제 (커밋)
    B->>DB: (A가 끝날 때까지 대기) 락 획득 (FOR UPDATE로 다시 조회)
    B->>DB: 상태 확인 → 이번엔 A가 바꿔놓은 최신값이 보임 (MATCHING 아님)
    B->>A: "MATCHING 아님" 판정 → 쓰지 않고 ALREADY_ACCEPTED_BY_OTHER 예외
    end
```

즉 핵심은 락 자체가 아니라, **락을 잡은 뒤 최신 상태를 다시 확인(재확인)하고 나서야 쓴다**는 순서입니다.

## 4. 최종 선택: 비관적 락 + 재확인

**⑤ 비관적 락(`@Lock(PESSIMISTIC_WRITE)`)을 채택했습니다.** 나머지 후보들을 탈락시킨 이유를 정리하면:

- **① if 조건문 가드** — 탈락. 확인과 쓰기 사이의 시간차를 없애지 못해 진짜 동시성 케이스를 막지 못합니다. 근본 해결이 아닙니다.
- **② 낙관적 락(`@Version`)** — 탈락. 스키마 변경이 필요하고, 충돌이 커밋 시점에야 예외로 드러나 `OptimisticLockException`을 비즈니스 예외로 바꾸는 처리가 별도로 필요합니다. 수락 즉시 커밋 후 `AFTER_COMMIT` 이벤트를 발행하는 지금 구조와 맞물려 복잡도만 늘어납니다.
- **③ 조건부 UPDATE** — 탈락. 원자성 자체는 확실하고 스키마 변경도 없지만, 영속성 컨텍스트를 우회하는 방식이라 "지금은 안전하지만 나중에 로직이 늘어나면 재발할 수 있는 숨은 전제조건"을 코드에 남깁니다. 지금 당장 되는 것과, 계속 안전한 것은 다른 문제라고 판단했습니다.
- **④ `@DynamicUpdate`** — 탈락(불필요). ⑤를 채택하면 락 안에서 항상 최신값을 재확인하므로, 낡은 스냅샷으로 다른 컬럼을 덮어쓰는 상황 자체가 발생하지 않아 따로 쓸 이유가 없습니다.
- **⑤ 비관적 락** — **채택**. 이유는 다음과 같습니다.
  1. **영속성 컨텍스트를 우회하지 않음**: 엔티티를 정상적으로 로드하고, 정상적인 dirty-checking으로 flush합니다. ③이 갖는 "미래에 재발할 수 있는 stale-read 지뢰"가 구조적으로 존재하지 않습니다.
  2. **이미 이 코드베이스에서 검증된 패턴**: `DreamiRepository.findByDreamiId`가 같은 목적(인증 재제출의 check-then-act 직렬화)으로 이미 이 방식을 쓰고 있습니다. 새로운 개념을 들여오는 게 아니라 기존 컨벤션을 재사용하는 선택입니다.
  3. **스키마 변경 불필요**: ②와 달리 컬럼을 추가하지 않습니다.
  4. **락 대기 비용이 이 시나리오에서는 무시할 수준**: 한 주문에 실제로 경합하는 드리미 수는 소수이고, 임계구역(상태 하나를 바꾸는 짧은 트랜잭션)도 짧습니다. 대기 시간은 길어야 수십~수백 밀리초로, 오퍼의 TTL(30초)과는 비교가 안 되는 수준입니다.
  5. **가독성**: check-then-act가 자바 코드에 그대로 드러납니다(`if (order.getOrderCd() != MATCHING) throw ...`). SQL의 `WHERE` 절 안에 암묵적으로 숨어 있는 ③보다 다음 사람이 읽고 이해하기 쉽습니다.

### 4.1 실제 구현

리포지토리에 락을 걸었습니다(`OrderRepository.java:44-45`).

```java
// 드리미의 제안 수락 check-then-act를 직렬화하기 위해 비관적 쓰기 락으로 조회한다(트랜잭션 안에서만 사용).
// 여러 드리미가 동시에 같은 주문을 수락해도, 먼저 락을 잡은 트랜잭션이 끝날 때까지 나머지는 대기했다가
// 최신 상태(이미 MATCHING이 아님)를 다시 읽게 되므로 read-check-write 레이스가 닫힌다.
@Lock(LockModeType.PESSIMISTIC_WRITE)
Optional<Orders> findByOrderId(UUID orderId);
```

그리고 락을 잡은 뒤 상태를 재확인하도록 `DreamiService.acceptOffer()`를 고쳤습니다. 현재(후속 강화까지 반영된) 전체 코드는 다음과 같습니다(`DreamiService.java:132-163`).

```java
@Transactional
public void acceptOffer(UUID offerId, UUID dreamiId) {
    if (!matchingService.isDreamiOfferOwner(offerId, dreamiId)) {
        throw new BusinessException(MatchingErrorCode.NOT_OFFER_OWNER);
    }
    if (!matchingService.isDreamiOfferAcceptable(offerId, dreamiId)) {
        throw new BusinessException(MatchingErrorCode.OFFER_EXPIRED);
    }
    UUID orderId = matchingService.findOrderIdByOfferId(offerId)
            .orElseThrow(() -> new BusinessException(OrderErrorCode.ORDER_NOT_FOUND));
    Orders order = orderRepository.findByOrderId(orderId)
            .orElseThrow(() -> new BusinessException(OrderErrorCode.ORDER_NOT_FOUND));

    // 락을 잡은 뒤 재확인 — 다른 드리미가 먼저 커밋해 이미 MATCHING이 아니게 됐을 수 있다.
    if (order.getOrderCd() == OrderCd.PENDING_BOORMI_CONFIRMATION) {
        if (dreamiId.equals(order.getDreamiId()) && offerId.equals(order.getPendingOfferId())) {
            // 본인이 이미 성공시킨 "바로 이 offerId"의 재시도(더블클릭/네트워크 재시도) — 멱등하게 조용히 반환한다.
            return;
        }
        throw new BusinessException(MatchingErrorCode.ALREADY_ACCEPTED_BY_OTHER);
    }

    if (order.getOrderCd() != OrderCd.MATCHING) {
        throw new BusinessException(MatchingErrorCode.NOT_ACCEPTABLE_STATUS);
    }

    order.markPendingBoormiConfirmation(dreamiId, offerId);

    // 엔진은 수락 즉시 부르미에게 확인 팝업을 보내고, 부르미의 확정은 주문이 PENDING_BOORMI_CONFIRMATION 인지
    // 검사하므로 커밋 후에 제출해야 한다. 커밋 후 처리는 MatchingService 의 리스너가 담당한다.
    eventPublisher.publishEvent(new DreamiAcceptedEvent(offerId));
}
```

`findByOrderId(orderId)`를 호출하는 순간 해당 행에 DB 락이 걸립니다. 뒤이어 도착한 다른 드리미의 요청은 앞의 트랜잭션이 커밋될 때까지 이 지점에서 대기하고, 대기가 끝나면 이미 바뀐 최신 상태(`PENDING_BOORMI_CONFIRMATION`)를 다시 읽게 되므로 무조건 통과하는 일이 없어집니다.

## 5. 최초 수정 이후의 후속 강화

최초 수정(`123cd76b`)은 레이스 자체는 막았지만 이후 두 차례 더 다듬어졌습니다.

### 5.1 에러 세분화 — "다른 드리미 선점"과 "그 외 수락 불가 상태" 구분 (`25e74747`)

최초 수정은 `MATCHING`이 아니면 무조건 `ALREADY_ACCEPTED_BY_OTHER`를 던졌습니다. 그런데 주문이 취소되거나 완료된 경우처럼 다른 드리미와 전혀 무관한 상태까지 "다른 드리미가 선점했다"고 잘못 안내하는 문제가 있었습니다. 그래서 `PENDING_BOORMI_CONFIRMATION`(다른 드리미가 선점한 경우)과 그 외 비-`MATCHING` 상태(`NOT_ACCEPTABLE_STATUS`)를 분리했습니다.

### 5.2 멱등 처리 — 본인의 재시도는 조용히 통과 (`c9bda365`)

더블클릭이나 네트워크 재시도로 같은 드리미가 같은 오퍼를 두 번 수락 요청하면, 이미 자신이 성공시킨 요청인데도 "다른 드리미가 선점했다"는 잘못된 에러가 나갔습니다. `markPendingBoormiConfirmation`이 수락한 드리미의 id를 `Orders.dreami_id`에 기록해두게 하고(부르미가 거절하면 `rejectDreami()`가 다시 비웁니다), 재시도 시 `dreami_id`가 본인이면 예외 없이 조용히 반환하도록 고쳤습니다. 이후 같은 드리미의 "이전 성공 재시도"와 "그 사이 새로 발급된 다른 오퍼"를 구분하기 위해, `dreamiId` 일치만이 아니라 지금 확정 대기 중인 `pendingOfferId`까지 함께 일치하는지 보도록 한 번 더 다듬어졌습니다(`2d25c2cc`).

### 5.3 만료된 오퍼 자체를 걸러내는 방어선 (`isDreamiOfferAcceptable`)

`isDreamiOfferOwner`는 "이 제안이 나에게 온 것인가"만 확인하므로, 매칭 엔진이 이미 타임아웃으로 `DREAMI_EXPIRED` 처리한 오래된 오퍼여도 대상 드리미만 일치하면 통과해버립니다. `isDreamiOfferAcceptable`은 여기에 더해 제안의 상태가 아직 `OFFERED`인지, TTL이 지나지 않았는지까지 확인해, DB를 건드리기 전에 이미 만료된 제안의 수락을 커밋 전 단계에서 차단합니다. 이는 `ORDERS` 테이블의 레이스와는 별개로, 매칭 엔진(인메모리) 쪽 상태와 DB 쪽 상태가 서로 다른 시점에 만료될 수 있다는 점을 보완하는 방어선입니다.

## 6. 조건부 UPDATE(③)를 배제한 이유를 뒷받침하는 실제 사례

3번에서 조건부 UPDATE 방식을 "지금은 안전하지만 나중에 재발할 수 있는 숨은 전제조건"이라는 이유로 탈락시켰습니다. 이 판단은 추상적인 우려가 아니라, 이 프로젝트에 실제로 있었던 사고에 근거합니다.

업로드 도메인의 `UploadSessionRepository.markConsumedIfIssued`는 조건부 UPDATE(③과 같은 계열의 패턴)로 세션 상태를 원자적으로 전이시킵니다.

```java
/**
 * status가 ISSUED일 때만 CONSUMED로 원자적으로 전이시킨다. 동시에 같은 key로 호출돼도 이 조건부 UPDATE 자체가
 * DB row-lock으로 원자적이라, 딱 한 트랜잭션만 1을 받고 나머지는 0을 받는다.
 *
 * @return 이번 호출로 전이시켰으면 1, 이미 CONSUMED거나 존재하지 않으면 0
 */
@Modifying
@Query("""
        UPDATE UploadSession s
        SET s.status = com.naengsam.quick.domain.upload.entity.UploadSessionCd.CONSUMED,
            s.consumedDtm = CURRENT_TIMESTAMP
        WHERE s.s3Key = :s3Key
          AND s.status = com.naengsam.quick.domain.upload.entity.UploadSessionCd.ISSUED
        """)
int markConsumedIfIssued(@Param("s3Key") String s3Key);
```

이 자체는 원자적이고 문제가 없습니다. 문제는 `@Modifying`에 `clearAutomatically = true`를 켰을 때 발생했습니다. 이 옵션은 JPQL `UPDATE`를 실행한 뒤 **영속성 컨텍스트 전체를 비웁니다(clear)**. 그런데 같은 트랜잭션 안에서 이 쿼리와는 무관한 `Delivery` 엔티티를 이미 로드해서 필드를 바꿔둔 상태였다면, 그 `Delivery` 엔티티도 함께 detach되어 버립니다. detach된 엔티티에 가한 변경은 이후 flush에도 반영되지 않고, **예외도 없이 조용히 사라집니다.** 실제로 이 때문에 픽업 완료 처리가 반영되지 않는 버그가 있었고, 회귀 테스트로 남아 있습니다(`UploadSessionRepositoryIntegrationTest.java:24-27`).

```java
/**
 * markConsumedIfIssued 가 같은 트랜잭션의 다른(이미 로드된) 엔티티를 영속성 컨텍스트에서 detach시키지 않는지 검증한다.
 * clearAutomatically를 켜면 이 쿼리와 무관한 Delivery까지 detach돼, 이후 그 엔티티에 가한 변경(dirty checking)이
 * 조용히 사라진다(예외 없음) — 픽업 완료 처리가 반영되지 않는 실제 버그의 재현.
 */
```

`acceptOffer`가 조건부 UPDATE(③)로 구현되었다면 지금은 다른 엔티티를 함께 건드리지 않으니 당장은 안전합니다. 하지만 이 사례가 보여주듯, "영속성 컨텍스트를 우회하는 코드가 지금은 안전하다"는 판단은 그 메서드에 로직이 추가되는 순간 깨질 수 있는 전제입니다. 비관적 락(⑤)은 영속성 컨텍스트를 그대로 쓰기 때문에 이런 종류의 위험이 애초에 존재하지 않습니다.

## 참고

- 최초 수정 커밋: `123cd76b` (BE/Fix : 여러 드리미가 동시에 오퍼 수락 시 발생하는 read-check-write 레이스 수정)
- 후속 강화 커밋: `25e74747`(에러 세분화), `c9bda365`(멱등 처리), `2d25c2cc`(pendingOfferId 점검 보강)
- 관련 팀 문서: [docs/hyeonseo/dreami/overview.md](https://github.com/softeerbootcamp-8th/WEB-Team3-NaengSam/blob/develop/docs/hyeonseo/dreami/overview.md) 4번 섹션(오퍼 수락/거절)
