## 배경


API마다 성공 데이터와 오류 정보의 위치가 다르면 클라이언트는 엔드포인트별로 다른 파싱 및 예외 처리 코드를 작성해야 한다. API 수가 늘수록 응답 형식을 확인하기 위한 커뮤니케이션 비용도 함께 증가하고, 새 API에서 팀 규칙을 빠뜨릴 가능성도 커진다.

논의 초기에는 모든 응답을 다음과 같은 하나의 구조로 통일하는 안이 제시되었다.

```json
{  
   "resultType": "SUCCESS",
   "error": null,
   "success":
      {    
         "data": "..."
      }
}
```

핵심 목표는 다음과 같았다.

- 클라이언트가 모든 API를 동일한 방식으로 해석할 수 있게 한다.
- 인증 만료, 공통 오류 메시지 등의 처리를 Axios interceptor 같은 한 지점에 모은다.
- 컨트롤러마다 응답 형식을 다시 합의하거나 구현하지 않게 한다.
- 성공과 실패 모두 예측 가능한 애플리케이션 코드와 메시지를 제공한다.

## 검토한 선택지

### 1. HTTP 상태 코드와 각 API의 응답 DTO만 사용각 컨트롤러가 필요한 DTO를 그대로 반환하고 오류는 HTTP 상태 코드만으로 구분하는 방식이다.

장점:

- 별도의 envelope가 없어 응답 크기가 가장 작다.
- HTTP 표준의 의미를 가장 직접적으로 드러낸다.
- 서버 구현이 단순하다.

단점:

- API별 성공 및 실패 body의 모양이 달라질 수 있다.
- 같은 HTTP 상태에서도 업무 오류를 세분화하기 어렵다.
- 클라이언트의 공통 파싱과 오류 처리가 어려워지고 API별 분기가 늘어난다.

### 2. 컨트롤러에서`CommonResponse`를 직접 반환각 컨트롤러가 성공 DTO를`CommonResponse`로 직접 감싸는 방식이다.

장점:

- 응답 형식이 코드에 명시적으로 보인다.
- 엔드포인트마다 성공 코드나 메시지를 선택하기 쉽다.

단점:

- 모든 컨트롤러에 동일한 포장 코드가 반복된다.
- 한 곳이라도 포장을 빠뜨리면 그 API만 계약이 달라진다.
- 형식 변경 시 여러 컨트롤러를 함께 수정해야 한다.
- 컨트롤러가 비즈니스 DTO 반환과 전송 포맷 조립을 동시에 책임진다.

### 3. `ResponseBodyAdvice`에서 성공 응답을 자동 포장컨트롤러는 DTO 또는`void`를 그대로 반환하고, Spring MVC가 body를 쓰기 직전에`ResponseBodyAdvice`가 공통 구조로 감싸는 방식이다. Spring의`ResponseBodyAdvice`는`@ResponseBody`뿐 아니라`ResponseEntity`의 body에도 적용된다.

장점:

- 공통 응답 누락을 개발자 주의가 아닌 프레임워크 레벨에서 방지한다.
- 컨트롤러가 도메인 응답에만 집중한다.
- 포맷 변경 지점이 Advice 한 곳으로 모인다.
- 기존`ResponseEntity`반환 코드와도 공존할 수 있다.

단점:

- 컨트롤러의 선언된 반환 타입과 실제 HTTP body 모양이 달라 처음에는 흐름이 덜 명시적으로 보일 수 있다.
- 문자열, 파일, 바이너리, 스트림처럼 일반 JSON 객체와 다른 응답은 별도 처리가 필요하다.
- 이미 공통 형식인 body를 다시 감싸지 않도록 방어해야 한다.
- OpenAPI가 컨트롤러 반환 타입만 읽으면 실제 응답과 문서가 달라질 수 있다.

## 결정 과정
단순히 “공통 형식을 쓰자”는 컨벤션만 정하면 누락 가능성은 남는다. 논의의 핵심은 스키마 통일을 개별 개발자의 반복 작업으로 둘 것인지, 공통 인프라가 보장하게 할 것인지였다.

팀은 다음 기준을 중요하게 보았다.

1.API가 늘어도 응답 계약이 자동으로 유지되어야 한다.
2.컨트롤러에 공통 포장 코드가 반복되지 않아야 한다.
3.성공과 오류 응답이 같은 최상위 필드 구조를 가져야 한다.
4.공통 body를 사용하더라도 HTTP 상태 코드의 의미는 유지해야 한다.
5.특수한 응답 형식과 Swagger 문서 불일치를 명시적으로 처리할 수 있어야 한다.

이 기준에서 컨트롤러 직접 포장보다`ResponseBodyAdvice`가 누락 방지와 유지보수성 면에서 유리하다고 판단했다. 다만 모든 응답을 무조건 JSON envelope로 바꾸지는 않고, 일반 JSON API에 적용 범위를 한정하기로 했다.

## 최종 결정
일반 JSON API에는 공통 응답 구조를 사용하며, 성공 응답은`CommonResponseAdvice`가 자동으로 포장한다. 오류 응답은`GlobalExceptionHandler`가 HTTP 상태와 애플리케이션 오류 코드를 결정해 같은 구조로 반환한다.

현재 확정된 응답 구조는 초기안의`resultType / error / success`가 아니라 다음과 같다.

### 성공 응답
```json
{
  "isSuccess": true,
  "code": "COM200",
  "message": "요청에 성공했습니다.",
  "result": {
    "data": "..."
  }
}
```

### 실패 응답
```json
{
  "isSuccess": false,
  "code": "COMMON_001",
  "message": "입력값을 다시 확인해 주세요.",
  "result": null
}
```

필드의 의미는 다음과 같다.

|필드|의미|| --- | --- || `isSuccess` |성공 여부. 문자열 상수 대신 JSON boolean을 사용한다. || `code` |클라이언트 분기와 추적에 사용하는 애플리케이션 코드다. || `message` |사용자 안내 또는 요청 결과에 대한 공통 메시지다. || `result` |성공 데이터다. 반환값이 없거나 실패한 경우`null`이다. |`SUCCESS`같은 문자열 판별값은 대소문자, 오타, 공백에 취약하므로 boolean인`isSuccess`로 변경했다. 또한 성공과 실패 데이터를 서로 다른 최상위 필드에 두는 대신`result`하나로 단순화하고, `code`와`message`를 공통 필드로 두었다.

## HTTP 상태 코드와의 관계공통 응답 body는 HTTP 상태 코드를 대체하지 않는다.

- HTTP 상태 코드는 전송 결과의 표준 의미를 표현한다. 예: `400`, `404`, `409`, `500`.
- `code`는 같은 HTTP 상태 안에서 업무 또는 입력 오류의 원인을 세분화한다. 예: `COMMON_001`, 도메인별 오류 코드.
- `isSuccess`는 클라이언트가 공통 body를 일관되게 판별하도록 돕는다.

현재`GlobalExceptionHandler`는 예외에 맞는 HTTP 상태를`ResponseEntity.status(...)`로 유지하면서 body만`CommonResponse.onFail(...)`로 통일한다. 따라서 클라이언트는 HTTP 상태를 우선 활용하고, 더 구체적인 처리가 필요할 때`code`를 사용한다.

## 현재 프로젝트의 구현 방식

### 성공 흐름1.컨트롤러는`CommonResponse`를 만들지 않고 DTO 또는`void`를 반환한다.
2. `CommonResponseAdvice`가 일반 응답을`CommonResponse.onSuccess(body)`로 감싼다.
3.기본 성공 코드는`COM200`이며 메시지는`요청에 성공했습니다.`이다.
4.반환값이 없는 성공도`result`가`null`인 envelope로 변환한다.

### 실패 흐름1.서비스는 도메인 오류 코드를 담은`BusinessException`을 던진다.
2. `GlobalExceptionHandler`가 오류 코드에 맞는 HTTP 상태를 설정한다.
3.실패 body는`isSuccess=false`, 오류`code`, `message`, `result=null`로 만든다.
4.Spring MVC 표준 예외도 검증 실패, 타입 불일치, body 파싱 실패, 메서드 오류 등으로 구분해 공통 코드로 매핑한다.
5.Advice는 body가 이미`CommonResponse`이면 그대로 반환해 이중 포장을 막는다.

### 적용 범위와 예외 처리현재 Advice는 패키지 범위를 명시해 도메인 JSON API와 일부 전역 JSON API에만 적용한다.

-이미`CommonResponse`인 응답: 재포장하지 않는다.
- `String`응답: `StringHttpMessageConverter`의 타입 제약을 피하도록 공통 응답 전체를 JSON 문자열로 직렬화한다.
- `byte[]`, `Resource`: 파일 및 바이너리가 훼손되지 않도록 그대로 반환한다.
-SSE: 스트림을 envelope로 감쌀 수 없으므로 Advice 적용 패키지에서 제외한다.
-SpringDoc `/v3/api-docs`: 문서 JSON 자체가 감싸져 Swagger UI가 깨지지 않도록 Advice 범위에서 제외한다.

초기 논의에서는`StringHttpMessageConverter`를`supports()`에서 제외하는 방안도 검토했지만, 현재 구현은 String 응답도 계약을 유지하기 위해 별도 직렬화하는 방식을 택했다.

### API 문서컨트롤러는 순수 DTO를 반환하므로 SpringDoc이 추론한 스키마와 실제 응답 사이에 envelope 차이가 생긴다. `CommonResponseSchemaCustomizer`가 2xx 응답 스키마를 공통 구조로 감싸 이 차이를 보정하고, `ApiErrorCodeCustomizer`가 오류 코드별 공통 실패 예시를 추가한다.

## 클라이언트 사용 방식클라이언트는 공통 타입과 interceptor를 한 번 정의한 뒤 모든 일반 JSON API에 재사용할 수 있다.

```ts
interface CommonResponse<T> {
  isSuccess: boolean;
  code: string;
  message: string;
  result: T | null;
}
```

```ts
axios.interceptors.response.use(
  (response) => {
    const body = response.data as CommonResponse<unknown>;
    if (!body.isSuccess) {
      return Promise.reject(body);
    }
    response.data = body.result;
    return response;
  },
  (error) => {
    // 4xx/5xx도 error.response.data의 CommonResponse를 기준으로 공통 처리한다.
    return Promise.reject(error);
  }
);
```
Axios는 기본적으로 4xx/5xx 응답을 fulfilled handler가 아니라 rejected handler로 보내므로, 실제 전역 오류 처리는 두 번째 handler에서`error.response.data.code`를 확인해야 한다. `isSuccess`만 보고 HTTP 오류까지 처리할 수 있다고 가정하지 않는다.

## 결과
일반 JSON API의 응답 계약과 오류 처리 지점이 통일되었고, 컨트롤러에서 공통 포장을 누락할 가능성이 줄었다. 클라이언트 역시 성공 데이터 추출과 오류 코드 분기를 공통화할 수 있다.

대신 모든 응답에`isSuccess`, `code`, `message`, `result`필드가 추가되어 payload가 소폭 커지고, 실제 반환 구조를 이해하려면 Advice를 알아야 한다. 또한 파일, 바이너리, SSE와 같은 비 JSON 응답 및 새로운 전역 컨트롤러 패키지는 적용 범위를 별도로 검토해야 한다.

이 비용은 팀 규모와 API 수가 증가할수록 얻는 일관성, 누락 방지, 클라이언트 단순화의 이점보다 작다고 판단했다. 따라서 공통 응답 구조와`ResponseBodyAdvice`기반 자동 포장을 프로젝트 표준으로 채택한다.

## 개발 규칙-컨트롤러는 DTO 또는`void`를 그대로 반환한다.
- 컨트롤러에서`CommonResponse.onSuccess(...)`를 직접 호출하지 않는다.
- 비즈니스 오류는 도메인 오류 코드를 가진`BusinessException`으로 전달한다.
- HTTP 상태 코드를 body의`isSuccess`나`code`로 대체하지 않는다.
- 새로운 파일, 바이너리, 스트림 응답이나`global`하위 JSON 컨트롤러를 추가할 때 Advice 적용 여부를 검토한다.
- 응답 DTO는 프로젝트 규약에 따라 Java `record`를 우선 사용한다.

## 참고
- Spring Framework `ResponseBodyAdvice`공식 문서
- 논의 당시 참고한 구현 사례
- [7/21 회의록(노션)](https://app.notion.com/p/07-21-1-3a319935b8ae80b499f7e8c0ffda1aeb?source=copy_link#3a419935b8ae8004a3bcd117d604875c)