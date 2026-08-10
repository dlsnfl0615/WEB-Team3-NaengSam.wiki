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


### 5. 애초에 `markConsumedIfIssued`는 왜 조건부 UPDATE로 짰는가

`markConsumedIfIssued`는 전형적인 **조건부 UPDATE** 패턴이다.

```sql
UPDATE UploadSession s
SET s.status = CONSUMED, s.consumedDtm = CURRENT_TIMESTAMP
WHERE s.s3Key = :s3Key AND s.status = ISSUED
```

- `WHERE`절에 `status = ISSUED` 조건을 걸어서 **"ISSUED 상태 확인"과 "CONSUMED로 전환"을 한 쿼리로 묶었다.** 조회 → 검증 → 수정을 애플리케이션 레벨에서 나눠서 하지 않고, DB에 원자적으로 위임한 것.
- `consume()`이 하는 일은 "이 key가 아직 안 쓰였으면 소비 처리하고, 이미 쓰였으면 실패로 본다"는 **단순한 상태 검증+전이**이지, 여러 필드를 조합한 복잡한 비즈니스 판단이 아니다. 그리고 같은 key로 동시에 여러 요청이 들어올 수 있는 **동시성/멱등성 문제**라, 낙관적 락(버전 체크 후 재시도)보다 조건부 UPDATE가 더 단순하고 성능도 좋다.
- 반환된 rows 수(1이면 성공, 0이면 실패)만으로 즉시 판단하고, 실패했을 때만 `findByKey`로 "존재는 하는지"만 추가 확인한다.

### 6. 그래서 `clearAutomatically = true`가 붙었던 이유

`@Modifying` JPQL 벌크 쿼리는 영속성 컨텍스트를 거치지 않고 DB에 SQL을 직접 날린다. 그러면 벌크 쿼리 이전에 이미 로딩돼 있던 엔티티(여기서는 `UploadSession`)는 DB와 어긋난 stale 값을 그대로 들고 있게 된다. `clearAutomatically = true`는 이 stale read를 막으려는 방어 옵션이고, 그래서 `@Modifying` 벌크 쿼리에는 관용구처럼 따라붙는다. 즉 이 코드에서 `clearAutomatically`가 붙은 이유는 **"조건부 UPDATE를 써서" 발생한 부작용(벌크 업데이트라 영속성 컨텍스트를 우회함)을 막기 위한 조치**였다.

### 7. 그런데 왜 지금은 지워도 문제없이 작동하는가

핵심은 "영속성 컨텍스트가 연결돼 있지 않아서"가 아니라, **`consume()`의 실제 흐름에서 벌크 업데이트 이후 `UploadSession`을 컨텍스트에서 다시 읽어와 신뢰해야 하는 코드 경로가 애초에 없다는 것**이다.

```java
public boolean consume(String key) {
    if (uploadSessionRepository.markConsumedIfIssued(key) == 1) {
        return true;                 // 성공: UploadSession을 다시 조회하지 않고 바로 반환
    }
    findByKey(key);                  // 실패: "존재하는지"만 확인, status값을 근거로 뭔가 판단하지 않음
    return false;
}
```

- 성공 경로(`rows == 1`): 벌크 UPDATE의 반환값만으로 판단이 끝나고, `UploadSession` 엔티티를 다시 읽어서 뭔가를 검사하지 않는다.
- 실패 경로(`rows == 0`): `findByKey`는 "그 key가 DB에 존재하긴 하는지"를 확인하는 용도이지, 그 엔티티의 `status` 필드가 최신인지 아닌지에 의존해서 로직을 분기하지 않는다.

즉 `clearAutomatically`가 막아주려던 위험(=벌크 업데이트 뒤 stale한 `UploadSession`을 다시 읽어서 잘못 판단하는 것)이, 이 호출부에서는 **애초에 실현될 수 없는 위험**이었다. 영속성 컨텍스트 자체는 여전히 살아있고 `delivery` 같은 다른 엔티티도 계속 managed 상태로 남아있다(오히려 그게 우리가 원하는 상태). 다만 `UploadSession` 쪽에서 그 컨텍스트를 "다시 신뢰해서 읽는" 지점이 없었을 뿐이다.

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
