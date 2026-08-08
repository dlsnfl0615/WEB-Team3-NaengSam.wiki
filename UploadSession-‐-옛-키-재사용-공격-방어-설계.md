
## 1. 막으려는 공격 시나리오

프리사인드 URL 기반 업로드에서, "S3에 파일이 존재하는가"만으로 검증하면 다음 공격이 성립한다.

1. 공격자가 과거에 `abc` 키로 **민증 사진**을 업로드해 둔다. (S3에 `abc` 객체 존재)
2. 이후 서버가 **픽업 완료 사진**을 받기 위해 새 업로드 키 `def`를 발급한다.
3. 공격자는 `def`에는 아무것도 올리지 않고, 기존 `abc` 키로 **픽업 완료 검증**을 요청한다.
4. 서버가 "S3의 `abc`에 이미 파일이 있으니 업로드 완료"라고 판단하면 → **픽업이 위조로 통과**된다.

즉, **"파일 존재 여부"만으로 검증하면 아무 목적의 옛 키나 갖다 붙여 다른 검증을 통과**시킬 수 있다.
이를 막기 위해 `UploadSession`을 도입했다.

## 2. 방어 아이디어

검증할 때 **key 문자열이나 S3 존재 여부를 먼저 믿지 않는다.**
발급 시점에 각 키가 어떤 맥락으로 만들어졌는지를 DB(`UploadSession`)에 기록해 두고,
검증할 때 **그 맥락(목적·소유자·대상 리소스)이 지금 요청과 일치하는지**를 먼저 확인한다.

키 하나는 다음 3가지에 묶인다.

| 바인딩 | 필드 | 의미 |
| --- | --- | --- |
| 목적 | `purpose` | 민증 / 픽업 / 배달 등 무엇을 위한 키인가 |
| 소유자 | `boormiId` | 이 키를 발급받은 사용자 본인인가 |
| 대상 리소스 | `resourceId` | 이 주문(orderId) 용도로 발급된 키인가 (필요한 목적만) |

## 3. 구현

### 3.1 엔티티 — 발급 맥락 기록

`UploadSession` 은 프리사인드 URL 1회 발급을 나타낸다.

```java
public static UploadSession create(UploadPurpose purpose, UUID boormiId, UUID resourceId, String s3Key) {
    UploadSession session = new UploadSession();
    session.uploadSessionId = UUID.randomUUID();
    session.boormiId = boormiId;      // 소유자
    session.purpose = purpose;        // 목적
    session.resourceId = resourceId;  // 대상 주문 (없을 수 있음)
    session.s3Key = s3Key;            // unique
    session.status = UploadSessionCd.ISSUED;
    session.issuedDtm = LocalDateTime.now();
    return session;
}

public boolean matches(UploadPurpose expectedPurpose, UUID expectedBoormiId, UUID expectedResourceId) {
    return purpose == expectedPurpose
            && boormiId.equals(expectedBoormiId)
            && Objects.equals(resourceId, expectedResourceId);
}
```

### 3.2 목적 정의

`resourceScopeRequired` 로 "주문 단위로 묶여야 하는 목적"을 구분한다.

```java
public enum UploadPurpose {
    ORDER_ITEM_IMAGE(false),
    DREAMI_ID_CARD(false),              // 민증 사진 — 주문과 무관
    DREAMI_CRIMINAL_RECORD(false),
    PICKUP_CERTIFICATION_IMAGE(true),   // 픽업 사진 — orderId 필수
    DELIVERY_CERTIFICATION_IMAGE(true); // 배달 사진 — orderId 필수
    private final boolean resourceScopeRequired;
}
```

### 3.3 키 발급

발급 때마다 랜덤 UUID가 들어간 고유 키를 만들고, 발급 맥락을 세션으로 저장한다.
키 문자열에 목적이 들어가지만, **보안 판단은 문자열이 아니라 저장된 세션 row로 한다.**

```java
@Transactional
public PresignedUrlResponseDto issue(UploadPurpose purpose, UUID boormiId, UUID resourceId, String fileName) {
    if (purpose.isResourceScopeRequired() && resourceId == null) {
        throw new BusinessException(UploadErrorCode.MISSING_RESOURCE_ID);
    }
    String key = buildKey(purpose, fileName);                 // uploads/<PURPOSE>/<UUID>-<fileName>
    String url = s3PresignService.generateUploadUrl(key);
    uploadSessionRepository.save(UploadSession.create(purpose, boormiId, resourceId, key));
    return new PresignedUrlResponseDto(url, key);
}
```

### 3.4 검증 — 존재 여부보다 맥락을 먼저 확인

```java
@Transactional(readOnly = true)
public void validateScope(UploadPurpose purpose, UUID boormiId, UUID resourceId, String key) {
    if (!findByKey(key).matches(purpose, boormiId, resourceId)) {
        throw new BusinessException(UploadErrorCode.KEY_OWNER_MISMATCH);
    }
}
```

픽업 완료 검증 경로:

```java
// DeliveryService
private boolean hasPickupPhoto(UUID orderId, UUID dreamiId, String photoKey) {
    uploadSessionService.validateScope(UploadPurpose.PICKUP_CERTIFICATION_IMAGE, dreamiId, orderId, photoKey);
    return s3PresignService.isFileUploaded(photoKey);
}
```

## 4. 이 설계가 공격을 막는 과정

공격자가 옛 민증 키 `abc`로 픽업 검증을 시도하면:

1. `abc` 세션 조회 → `purpose = DREAMI_ID_CARD`, `resourceId = null` 로 저장돼 있음.
2. 픽업 검증은 `matches(PICKUP_CERTIFICATION_IMAGE, dreamiId, orderId)` 를 요구.
3. `purpose` 비교에서 `DREAMI_ID_CARD != PICKUP_CERTIFICATION_IMAGE` → **`matches` false**.
4. `KEY_OWNER_MISMATCH` 예외로 즉시 거부. `isFileUploaded(abc)`(S3 존재 확인)까지 **도달조차 못 함.**

즉 "S3에 파일이 있으니 통과"라는 판단이 원천적으로 일어나지 않는다.
목적뿐 아니라 `boormiId`(본인 키인가)·`resourceId`(이 주문 키인가)까지 함께 검사하므로,
**다른 목적·다른 유저·다른 주문의 키 재사용**이 모두 차단된다.

| 재사용 시도 | 차단 근거 |
| --- | --- |
| 민증 키 → 픽업 검증 | `purpose` 불일치 |
| 남의 키 → 내 검증 | `boormiId` 불일치 |
| 다른 주문 픽업 키 → 이 주문 픽업 검증 | `resourceId` 불일치 |

## 5. 남아있는 한계 (참고)

- **같은 목적·같은 주문 내 replay 는 아직 막히지 않는다.** 픽업/배달 검증 경로는 `validateScope` + `isFileUploaded` 만 하고 `consume()`(1회 소비 처리)을 호출하지 않아, 세션이 계속 `ISSUED` 로 남는다. 같은 `dreamiId` + `orderId` + `PICKUP_CERTIFICATION_IMAGE` 로 과거에 발급돼 S3에 남아있는 옛 키를 다시 제출하면 통과할 수 있다. (교차-주문/교차-유저 재사용은 여전히 막힘 → 위험도는 낮음)
- 민증 경로(`checkUpload`)는 `consume()` 까지 수행해 1회용 신호를 제공하지만, 이미 소비된 키를 다시 제출해도 예외를 던지지는 않는다(`false` 반환 후 통과).
- 업로드 파일 크기 제한, 업로드 후 콘텐츠/악성코드 스캔은 아직 TODO.
