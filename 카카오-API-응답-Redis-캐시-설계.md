
카카오 주소 검색 API와 도보 길찾기 API의 중복 호출을 줄이기 위해 추가한 Redis 캐시의 설계와 운영 기준을 기록한다.

## 배경

배송 견적과 주문 접수 과정에서는 다음 두 종류의 카카오 API를 사용한다.

1. 도로명주소를 위도·경도로 변환한다.
2. 출발 좌표와 도착 좌표를 기준으로 거리·예상 시간·이동 경로를 계산한다.

같은 사용자가 주소를 유지한 채 물품 유형이나 크기를 바꾸며 견적을 다시 조회하거나, 견적 조회 후 같은 주소로 주문을 접수하면 동일한 좌표 변환과 경로 계산이 반복될 수 있다. 카카오 API 응답을 Redis에 저장해 이 중복 호출을 줄인다.

물품 유형·크기 배율은 이동 경로와 무관하다. 동일한 경로라면 카카오 길찾기를 다시 호출하지 않고 기존 거리값에 가격 배율만 다시 적용할 수 있다.

## 캐시 대상

| 구분 | 입력 | Redis 키 | 기본 TTL | 구현 |
| --- | --- | --- | --- | --- |
| 좌표 변환 | 도로명주소 | `kakao:geo:{정규화한 주소}` | 7일 | `CachedCoordinatesService` |
| 이동 경로 | 출발 좌표 + 도착 좌표 | `kakao:route:{출발 위도}:{출발 경도}:{도착 위도}:{도착 경도}` | 1시간 | `CachedDirectionsService` |

두 캐시 모두 `kakao.enabled=true`일 때만 등록된다. `kakao.enabled=false`인 로컬 개발·부하테스트 환경에서는 기존 `DevCoordinatesService`와 `DevDirectionsService`를 그대로 사용한다.

## 요청 처리 흐름

```text
서비스 호출
  └─ Redis 조회
       ├─ hit  → 저장된 카카오 응답 반환
       └─ miss → 카카오 API 호출
                  ├─ 성공 → TTL과 함께 Redis 저장 후 반환
                  └─ 실패 → 기존 BusinessException 전파
```

Redis 조회·저장이나 JSON 역직렬화가 실패하면 캐시 오류를 요청 실패로 바꾸지 않는다. 캐시는 카카오 호출을 줄이기 위한 보조 수단이므로, 오류를 기록한 뒤 카카오 API를 직접 호출하는 fail-open 방식으로 동작한다.

## 좌표 변환 캐시

### 키 정규화

주소 앞뒤 공백을 제거하고 연속된 공백을 하나로 합쳐 키를 만든다.

```text
"  서울특별시   강남구 테헤란로 427 "
→ kakao:geo:서울특별시 강남구 테헤란로 427
```

정규화는 Redis 키에만 적용한다. 카카오 API에는 사용자가 입력한 원본 주소를 전달한다.

### TTL을 7일로 둔 이유

- 주소에 대응하는 좌표는 자주 변하지 않는다.
- 지오코딩 응답은 경로 응답보다 작다.
- 출발지와 도착지 조합 전체가 같지 않아도 주소 하나만 반복되면 캐시가 적중한다.
- 동일한 아파트, 사무실, 상점 등이 여러 주문에서 반복될 수 있다.

좌표 변환 캐시는 이동 경로 캐시보다 재사용 조건이 느슨하고 값도 작아 긴 TTL을 사용한다.

## 이동 경로 캐시

### 키 생성

출발지와 도착지의 위도·경도를 순서대로 연결한다.

```text
kakao:route:37.4979:127.027:37.5013:127.1027
```

좌표는 `BigDecimal.stripTrailingZeros()`로 후행 0을 제거한다. 따라서 아래 두 좌표는 같은 키를 사용한다.

```text
37.4979
37.49790000
```

출발지와 도착지는 정렬하지 않는다. 도보 경로는 방향에 따라 거리·시간·폴리라인이 달라질 수 있으므로 `A → B`와 `B → A`는 서로 다른 캐시 항목이다.

### 실제 ROUTE_PATH 크기

`ORDERS.route_path`에는 카카오 경로의 좌표를 다음 형태의 JSON 문자열로 저장한다.

```json
[{"latitude":35.11003021,"longitude":128.84536622},{"latitude":35.10838772,"longitude":128.8448433},{"latitude":35.10826024,"longitude":128.84478345},{"latitude":35.10719349,"longitude":128.84443576},{"latitude":35.10668508,"longitude":128.84426273},{"latitude":35.10668508,"longitude":128.84426273},{"latitude":35.10687194,"longitude":128.84376395},{"latitude":35.10696751,"longitude":128.84329947},{"latitude":35.10696751,"longitude":128.84329947},{"latitude":35.10677116,"longitude":128.84325459},{"latitude":35.10677116,"longitude":128.84325459},{"latitude":35.10679596,"longitude":128.84313442},{"latitude":35.10687626,"longitude":128.84292849},{"latitude":35.10708272,"longitude":128.84226929},{"latitude":35.10708272,"longitude":128.84226929},{"latitude":35.10722074,"longitude":128.84200243},{"latitude":35.10722074,"longitude":128.84200243},{"latitude":35.10723094,"longitude":128.8419827},{"latitude":35.1076259,"longitude":128.84225781},{"latitude":35.10818861,"longitude":128.84254439},{"latitude":35.1102447,"longitude":128.84348021},{"latitude":35.1106148,"longitude":128.84362672},{"latitude":35.11132932,"longitude":128.84386965},{"latitude":35.11186284,"longitude":128.84402288},{"latitude":35.11284763,"longitude":128.84423729},{"latitude":35.11535298,"longitude":128.84473485},{"latitude":35.11611001,"longitude":128.84493057},{"latitude":35.11649185,"longitude":128.84505632},{"latitude":35.11683858,"longitude":128.84519999},{"latitude":35.11735573,"longitude":128.84545486},{"latitude":35.11775249,"longitude":128.84568918},{"latitude":35.11773282,"longitude":128.84576004},{"latitude":35.11776551,"longitude":128.84578468},{"latitude":35.11778184,"longitude":128.84584574},{"latitude":35.11768247,"longitude":128.84597759},{"latitude":35.11765148,"longitude":128.84599891},{"latitude":35.11758849,"longitude":128.84600558},{"latitude":35.11753785,"longitude":128.8459641},{"latitude":35.11746659,"longitude":128.84581433},{"latitude":35.11739392,"longitude":128.84574078},{"latitude":35.11732276,"longitude":128.84569646},{"latitude":35.11720181,"longitude":128.84564528}]
```

확인한 실제 예시는 다음과 같다.

| 항목 | 값 |
| --- | ---: |
| 좌표 수 | 42개 |
| JSON 문자열 길이 | 2,095자 |
| UTF-8 payload 크기 | 2,095바이트 |
| KiB 환산 | 약 2.05KiB |

예시 문자열은 영문 필드명, 숫자, JSON 기호로만 구성돼 문자 수와 UTF-8 바이트 수가 같다.

다만 Redis에 저장하는 값은 `ORDERS.route_path` 문자열만이 아니다. `KakaoDirectionsResponseDto.Route` 전체를 저장하므로 다음 정보도 포함된다.

- 전체 거리와 예상 시간
- 구간(`legs`) 정보
- 단계별 안내(`steps`) 정보
- 각 단계의 경로 좌표(`path.points`)

따라서 `ORDERS.route_path`의 크기는 Redis 경로 캐시 값의 하한에 가깝다. 경로가 길고 단계가 많아질수록 전체 캐시 JSON은 수 KiB에서 그 이상으로 커질 수 있다.

### TTL을 1시간으로 둔 이유

이동 경로 캐시는 좌표 변환 캐시보다 재사용 조건이 엄격하다. 출발 좌표와 도착 좌표 조합이 모두 같아야 캐시가 적중한다.

주요 적중 구간은 다음과 같이 같은 주문 흐름 안에서 짧은 시간 동안 발생한다.

- 같은 주소로 예상 견적을 다시 조회할 때
- 주소는 유지하고 물품 유형이나 크기만 변경할 때
- 예상 견적을 확인한 뒤 같은 주소로 주문을 접수할 때

반면 서로 다른 사용자의 일반 주문끼리는 출발지와 도착지 조합이 완전히 같을 가능성이 높지 않다. 경로 응답은 좌표 변환 응답보다 크므로 장기간 보관해 적중률을 높이기보다, 한 주문 흐름에서 발생하는 단기 중복만 제거하도록 1시간 TTL을 사용한다.

경로 정보는 도로·보행로 상황에 따라 바뀔 수도 있어 주소 좌표처럼 장기간 유지하기에도 적합하지 않다.


## 설정과 킬 스위치

```properties
kakao.cache.geocode-ttl=${KAKAO_GEOCODE_TTL:7d}
kakao.cache.route-ttl=${KAKAO_ROUTE_TTL:1h}
```

TTL을 `0` 또는 음수로 설정하면 해당 캐시는 Redis를 조회하지 않고 카카오 API를 직접 호출한다.

```text
KAKAO_GEOCODE_TTL=0
KAKAO_ROUTE_TTL=0
```

애플리케이션 서버만 재시작하면 별도 Redis 인스턴스의 캐시 값은 TTL까지 유지된다. Redis 컨테이너는 AOF와 별도 데이터 볼륨을 사용하지 않으므로 Redis 컨테이너가 재생성되면 데이터 보존을 보장하지 않는다.

## Redis 운영 정책

카카오 캐시는 로그인 대기열과 같은 Redis 인스턴스를 사용한다.

```text
maxmemory 64mb
maxmemory-policy noeviction
```

`allkeys-*` 정책은 로그인 대기열 키를 제거할 수 있고, `volatile-*` 정책도 TTL이 있는 로그인 티켓을 제거할 수 있다. 대기자가 아무 설명 없이 사라지는 문제를 막기 위해 eviction 정책은 변경하지 않는다.

메모리가 부족하면 다음 순서로 대응한다.

1. `KAKAO_ROUTE_TTL`을 줄인다.
2. 필요하면 `KAKAO_ROUTE_TTL=0`으로 경로 캐시를 끈다.
3. 좌표 캐시까지 문제가 되면 `KAKAO_GEOCODE_TTL`을 줄이거나 0으로 설정한다.
4. 캐시가 필요하다고 판단되면 Redis `maxmemory`를 늘린다.

`noeviction`에서 64MB가 가득 차면 캐시 저장뿐 아니라 로그인 대기열 쓰기도 실패할 수 있다. 캐시 적중률뿐 아니라 OOM 오류를 반드시 함께 관찰해야 한다.

## 메트릭

| 메트릭 | 태그 | 의미 |
| --- | --- | --- |
| `kakao_cache_total` | `api`, `result` | API별 캐시 hit/miss |
| `kakao_cache_error_total` | `api`, `op`, `reason` | 조회·저장 오류와 원인 |

주요 `reason` 값은 다음과 같다.

- `connection`: Redis 연결 실패
- `timeout`: Redis 명령 타임아웃
- `oom`: `maxmemory` 초과
- `serialization`: JSON 직렬화·역직렬화 실패
- `other`: 분류되지 않은 오류

히트율은 다음 PromQL로 확인한다.

```promql
sum by (api) (rate(kakao_cache_total{result="hit"}[5m]))
  / sum by (api) (rate(kakao_cache_total{result=~"hit|miss"}[5m]))
```

OOM 발생 여부는 다음 쿼리로 확인한다.

```promql
rate(kakao_cache_error_total{reason="oom"}[5m]) > 0
```

## 한계와 재검토 기준

### 좌표 변환 캐시

주소 하나만 반복돼도 적중하고 값이 작으며 결과가 안정적이므로 장기 캐시의 효용이 상대적으로 높다.

### 이동 경로 캐시

완전히 같은 출발지·도착지 좌표 조합에서만 적중한다. 현재 중복 호출의 대부분이 물품 유형·크기 변경 과정에서 발생한다면, 다음과 같은 요청 구조 개선이 Redis 경로 캐시보다 단순할 수 있다.

- 주소가 변경될 때만 예상 견적 API를 호출한다.
- 최초 견적 응답에서 물품 유형·크기별 가격을 함께 반환한다.
- 프론트에서는 거리와 시간을 유지하고 가격 표시만 변경한다.
- 실제 주문 접수에서는 서버가 최종 금액을 한 번 검증한다.

경로 캐시 유지 여부는 다음 값을 측정한 뒤 결정한다.

1. `api="route"`의 실제 히트율
2. 같은 사용자의 옵션 변경으로 발생한 중복 요청 비율
3. 전체 카카오 길찾기 호출량과 비용·쿼터 영향
4. Redis의 실제 `MEMORY USAGE` 분포와 OOM 발생 여부

히트율이 낮고 중복 원인이 UI 요청 구조에 집중돼 있다면 경로 캐시는 제거하고 좌표 변환 캐시만 유지하는 편이 단순하다.

## 관련 코드

- `CachedCoordinatesService`: 주소→좌표 캐시 데코레이터
- `CachedDirectionsService`: 출발지→도착지 경로 캐시 데코레이터
- `KakaoResponseCache`: Redis JSON 조회·저장과 오류 메트릭
- `BoormiService.calculatePrice`: 캐시된 경로의 거리와 물품 배율을 이용한 최종 요금 계산
- `application.properties`: TTL과 Redis 타임아웃 설정
