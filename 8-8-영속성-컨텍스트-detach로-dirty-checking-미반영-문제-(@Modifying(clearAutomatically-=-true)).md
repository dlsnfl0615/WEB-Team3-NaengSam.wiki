# `@Modifying(clearAutomatically = true)`가 다른 도메인 엔티티를 detach시켜 상태 변경이 유실된 사례

## 증상

드리미가 픽업을 완료하면 배달 상태가 `PICKUP_NORMAL → DELIVERING`으로 바뀌어야 한다.

- API(`POST /api/v1/delivery/orders/{orderId}/pickup-finish`)는 **성공 응답**을 내려주고, 응답 DTO의 상태도 `DELIVERING`으로 보인다.
- 그런데 **DB의 `delivery.delivery_cd`는 계속 `PICKUP_NORMAL`로 남아있다.**
- 즉 "성공한 것처럼 보이는데 DB만 안 바뀌는" 조용한 데이터 유실.

동일 구조인 배달 완료(`markDelivered()`, → `DELIVERED`)에서도 같은 문제가 발생한다.

## 관련 코드

### 배달 상태 전이 (`DeliveryService`)

```java
// transition(): 상태 전이 로직에 delivery 를 넘기기 전에 이미 조회(=영속 상태로 로딩)한다
private DeliveryStatusResponseDto transition(UUID orderId, Function<Delivery, String> logic) {
    Delivery delivery = deliveryRepository.findByOrderId(orderId)   // ← 여기서 delivery 가 managed 상태가 됨
            .orElseThrow(() -> new BusinessException(DeliveryErrorCode.DELIVERY_NOT_FOUND));
    String message = logic.apply(delivery);
    return DeliveryStatusResponseDto.from(delivery, message);
}

// doPickupFinishByDreami(): 위 transition 이 넘겨준 (이미 managed 인) delivery 를 받는다
uploadSessionService.checkUpload(UploadPurpose.PICKUP_CERTIFICATION_IMAGE, dreamiId, delivery.getOrderId(), photoKey);
delivery.markDelivering();   // ← 상태 변경을 dirty checking 에 의존
pickupCertificationRepository.save(...);
```

### 업로드 세션 소비 (`UploadSessionService` → `UploadSessionRepository`)

```java
// checkUpload() 안에서 호출되는 consume()
public boolean consume(String key) {
    if (uploadSessionRepository.markConsumedIfIssued(key) == 1) {
        return true;
    }
    findByKey(key);
    return false;
}
```

```java
// 문제의 지점
@Modifying(clearAutomatically = true)   // ★
@Query("""
        UPDATE UploadSession s
        SET s.status = ...CONSUMED, s.consumedDtm = CURRENT_TIMESTAMP
        WHERE s.s3Key = :s3Key AND s.status = ...ISSUED
        """)
int markConsumedIfIssued(@Param("s3Key") String s3Key);
```

## 근본 원인 — 영속성 컨텍스트가 통째로 clear되며 `delivery`가 detach됨

### 1. `@Modifying` 벌크 쿼리와 `clearAutomatically`

`@Modifying`으로 실행하는 JPQL 벌크 UPDATE/DELETE는 **영속성 컨텍스트(1차 캐시)를 우회해 DB에 직접 SQL을 날린다.** 그래서 벌크 업데이트 이전에 이미 로딩돼 있던 엔티티는 DB와 어긋난 **낡은(stale) 값**을 그대로 들고 있게 된다.

`clearAutomatically = true`는 이 문제를 막으려는 방어적 옵션으로, 벌크 업데이트 직후 **영속성 컨텍스트 전체를 `clear()`** 한다. 이후 조회가 DB를 다시 읽어 최신값을 보게 하기 위함이며, 벌크 `@Modifying` 쿼리에 관용구처럼 붙는다.

### 2. 문제는 `clear()`가 "전체"를 비운다는 것

`clear()`는 특정 엔티티만 골라 비우지 않고 **그 순간 managed 상태인 모든 엔티티를 detach**시킨다. `consume()`이 배달 트랜잭션 한복판에서 호출되면서, 같은 영속성 컨텍스트에 들어있던 `delivery`까지 함께 detach된다.

### 3. detach된 객체의 setter는 추적되지 않는다

시간 순서:

```
transition()      : findByOrderId → delivery = MANAGED        [컨텍스트: {delivery}]
                          │
doPickupFinish:           ▼
  checkUpload()    : ...→ markConsumedIfIssued → clear()       [컨텍스트: {} 로 비워짐]
                                                              → delivery 는 DETACHED
  delivery.markDelivering()  : DETACHED 객체의 필드만 변경 → Hibernate가 추적 안 함
  commit → flush   : managed 엔티티만 dirty checking → delivery 없음 → UPDATE 미발생
```

Hibernate가 커밋 시점에 UPDATE를 내주는 것은 오직 **그 순간 managed 상태인 엔티티에 대한 dirty checking** 때문이다. `clear()`로 detach된 뒤에는 `delivery.markDelivering()`이 그저 자바 객체 필드값을 바꾸는 행위일 뿐이라, Hibernate가 변경 자체를 인지하지 못하고 UPDATE를 생성하지 않는다. 반면 응답 DTO는 메모리상 (detached) 객체로 만들어지므로 `DELIVERING`으로 보인다 → "성공했는데 DB만 안 바뀐" 증상.

> 순서를 "checkUpload 먼저, markDelivering 나중"으로 둬도 소용없다. `delivery`가 checkUpload 이전에(=transition에서) 이미 로딩된 이상 clear에 휩쓸리기 때문이다. detach된 객체를 다시 추적시키려면 `merge()` 하거나 DB에서 **재조회**해야 하는데, 코드는 옛 객체의 setter만 부른다.

### 4. 왜 하필 지금 드러났나

이전 픽업 흐름은 `validateScope`(읽기 전용) + `isFileUploaded`만 호출했고 `consume()`은 부르지 않았다. 리팩터로 `checkUpload()`가 `consume()`(= `markConsumedIfIssued`, `clearAutomatically = true`)를 흐름에 포함시키면서, 트랜잭션 중간에 `clear()`가 처음으로 끼어들어 버그가 표면화됐다. `clearAutomatically`는 upload 도메인 단독으로 보면 올바른 방어였지만, **다른 도메인의 트랜잭션 안에 끼어들면 그 도메인의 dirty 엔티티까지 날려버리는 "새는 추상화(leaky abstraction)"** 가 됐다.

## 교훈 / 예방책

- **`@Modifying(clearAutomatically = true)`는 "전체" 영속성 컨텍스트를 비운다.** 그 쿼리가 다른 도메인의 트랜잭션 안에서 호출될 수 있다면, 그쪽에서 아직 flush되지 않은/이후에 수정될 managed 엔티티를 조용히 detach시킬 수 있다.
- 벌크 `@Modifying` 쿼리와 **엔티티 dirty checking을 같은 트랜잭션에서 섞을 때** 특히 주의한다.
- 크로스도메인으로 호출되는 서비스/리포지토리 메서드에 `clearAutomatically`/`clear()`를 넣을 때는, 호출자가 들고 있을 수 있는 다른 엔티티에 미치는 영향을 반드시 고려한다.
- `clearAutomatically`가 막으려는 stale read가 **실제로 그 호출부에 존재하는지** 확인한다. 필요 없다면 넣지 않는다.

## 해결 방안

`markConsumedIfIssued`에서 `clearAutomatically = true`를 제거한다.

- `markConsumedIfIssued`의 유일한 호출부인 `consume()`은 벌크 업데이트 이후 그 세션의 status를 다시 읽지 않는다. (성공 시 즉시 `true` 반환, 0일 때만 `findByKey`로 "존재 여부"만 확인 — status는 검사하지 않음.)
- 즉 `clearAutomatically`가 막아주던 stale read가 이 경로엔 존재하지 않으므로 제거해도 upload 도메인 동작은 그대로이고, `delivery` detach 문제만 사라진다.

```java
@Modifying   // clearAutomatically = true 제거
@Query("""
        UPDATE UploadSession s
        SET s.status = ...CONSUMED, s.consumedDtm = CURRENT_TIMESTAMP
        WHERE s.s3Key = :s3Key AND s.status = ...ISSUED
        """)
int markConsumedIfIssued(@Param("s3Key") String s3Key);
```

### 검증 방법

1. `./gradlew build` — 컴파일 + 기존 테스트 통과.
2. 배달 시작(`PICKUP_NORMAL` 생성) → 픽업 인증 업로드 완료 → `pickup-finish` 호출 후, **새 조회로 DB의 `delivery_cd`가 `DELIVERING`인지** 확인(응답 DTO가 아니라 DB에서 확인).
3. 같은 방식으로 `finish` → `DELIVERED` 반영 확인.
4. 같은 key로 재시도 시 `consume` 멱등 동작 유지 확인.
