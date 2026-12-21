# 집사 등기부 확인 API

**프론트 연동 초안 · 2026-12-21 · [backend #30](https://github.com/professioNULL-presoma/backend/issues/30)**

Base URL은 `https://myzipsa.org/api`다. 아래 경로의 `/v1`을 한 번만 붙인다. Spring 요청에는 `Authorization: Bearer <accessToken>`을 보낸다. 회원 ID는 토큰에서 읽는다.

기존 업로드 권한 발급 방식을 재사용한다. 등기부용 동의 범위와 /checks 경로·응답은 구현 전 제안이다. 내부 FastAPI `POST /check`는 Spring만 호출한다. check.md가 공유되면 계약일 정밀도와 항목별 결과 매핑을 대조한다.

| 화면 동작 | Spring 요청 | 성공 시 다음 동작 |
|---|---|---|
| 등기부 업로드 권한 발급 | POST /v1/uploads | 201 · S3에 직접 업로드 |
| 확인 요청 | POST /v1/checks | 202 · checkId 보관 |
| 결과 조회 | GET /v1/checks/{checkId} | 200 · status에 따라 표시 |
| 내 확인 내역 | GET /v1/checks?page=0&size=20 | 200 · 선택한 checkId로 결과 조회 |

## 1. 등기부 PDF 올리기

개인정보를 가린 최종 PDF 한 개를 사용한다. 현재 동의 문서의 UUID를 consentDocumentId로 보내고 실제 동의를 받은 경우에만 agreed를 true로 보낸다. checksumSha256은 최종 파일 바이트의 SHA-256을 Base64로 인코딩한 값이다.

```js
const digest = await crypto.subtle.digest("SHA-256", await file.arrayBuffer());
const body = {
  displayName: "registry.pdf", fileType: "application/pdf",
  fileSizeBytes: file.size, consentDocumentId, agreed: true,
  checksumSha256: btoa(String.fromCharCode(...new Uint8Array(digest)))
};
const res = await fetch("https://myzipsa.org/api/v1/uploads", {
  method: "POST", body: JSON.stringify(body),
  headers: { Authorization: "Bearer " + accessToken, "Content-Type": "application/json" }
});
if (res.status !== 201) throw new Error("업로드 권한 발급 실패");
const { uploadId, uploadUrl, fields, objectUrl, expiresIn } = await res.json();
const form = new FormData();
for (const [key, value] of Object.entries(fields)) form.append(key, value);
form.append("file", file);
const uploaded = await fetch(uploadUrl, { method: "POST", body: form });
if (!uploaded.ok) throw new Error("파일 업로드 실패");
```

S3에는 서명된 fields 전체와 마지막 file만 보낸다. 앱 토큰을 보내지 않고 multipart 경계는 브라우저에 맡긴다. 만료 시 권한을 다시 발급받는다. objectUrl은 저장 위치이며 업로드 대상은 uploadUrl이다.

## 2. 확인 요청

S3 성공 후 POST /v1/checks에 JSON을 보낸다. 금액은 원 단위 정수이며 월세가 없는 경우만 0이다. 계약월은 YYYY-MM으로 제안한다.

```json
{"uploadId":"073bf641-16b7-48f3-98fb-f4d0e14a7120","address":"부산광역시 예시구 예시로 1 101호","deposit":50000000,"monthlyRent":300000,"contractDate":"2026-12"}
```

서버는 업로드 소유자와 파일을 검증하고 저장된 키를 사용한다. 같은 업로드와 입력을 재전송하면 기존 checkId를 반환하고 중복 실행하지 않는다.

```json
{"checkId":"af342e73-d1de-4486-b1a9-050713519598","status":"PROCESSING"}
```

## 3. 결과 조회

GET /v1/checks/{checkId}가 PROCESSING이면 result는 null이다. 3초 간격으로 조회하고 화면 이탈 또는 COMPLETED, FAILED에서 중단한다. 아래는 완료 응답 예시다.

```json
{"checkId":"af342e73-d1de-4486-b1a9-050713519598","status":"COMPLETED","result":{"items":[{"code":"title_restriction","status":"UNKNOWN","reason":"갑구 판독 불가","source":"등기부 갑구"}]},"failure":null}
```

항목은 PASS(통과), FAIL(미통과), UNKNOWN(확인 불가)으로 구분한다. 누락·판독 실패는 UNKNOWN으로 표시한다. 전체 엔진 호출 실패 시 FAILED와 result=null, failure에 code와 message를 반환한다. 확인되지 않은 항목을 통과로 저장하지 않는다.

## 4. 내 확인 내역

GET /v1/checks는 본인 기록만 최신순으로 반환한다. page는 0부터, size는 기본 20이며 1~100이다. 빈 목록도 200과 items=[]를 반환한다.

```json
{"items":[{"checkId":"af342e73-d1de-4486-b1a9-050713519598","status":"COMPLETED","createdAt":"2026-12-21T06:00:00Z","addressMasked":"부산광역시 예시구"}],"page":0,"size":20,"hasNext":false}
```

## 오류 처리

오류는 error.code, error.message, error.details를 읽는다. 400은 입력 수정, 401은 재인증, 404는 타인 소유와 미존재를 동일하게 안내한다. 409는 동의 버전 또는 업로드 충돌, 413은 용량, 415는 파일 형식을 확인한다. 503은 접수 실패로 안내한다. S3 오류는 별도로 처리하고 확인 요청을 중단한다.

## 이전 계약서 분석 명세

아래는 이전 기획의 기록이다. 등기부 화면은 위의 네 API를 기준으로 협의한다.

- 인증: `Authorization: Bearer <accessToken>`
- 날짜: ISO 8601 (`2026-12-09T19:00:00+09:00`)

### 응답 형식

```json
{ "success": true, "data": { }, "error": null }
```

```json
{ "success": false, "data": null, "error": { "code": "CONTRACT_NOT_FOUND", "message": "계약서를 찾을 수 없습니다." } }
```

## 엔드포인트 목록

| 기능 | Method | URL | 인증 | 담당 | 상태 |
|---|---|---|---|---|---|
| 회원가입 | POST | `/auth/signup` | X | 채민 | 개발 중 |
| 로그인 | POST | `/auth/login` | X | 채민 | 개발 중 |
| 현재 회원 | GET | `/auth/me` | O | 채민 | 개발 중 |
| 현재 동의 문서 | GET | `/consent-documents/{type}` | X | 채민 | 개발 중 |
| 계약서 업로드 | POST | `/contracts` | O | 예준 | 설계 중 |
| 계약서 목록 | GET | `/contracts` | O | 채민 | 개발 중 |
| 계약서 분석 결과 | GET | `/contracts/{id}/analysis` | O | 소희 | 개발 중 |

상태: `설계 중` → `개발 중` → `완료`

## 인증과 동의 문서

### GET `/consent-documents/{type}`

현재 시행 중인 활성 문서 중 최신 버전을 반환한다. `type`은 `SIGNUP_PRIVACY`, `CONTRACT_PROCESSING`, `EXPERT_SHARING`, `RESEARCH_USE` 중 하나다.

| HTTP | 응답 |
|---|---|
| 200 | `data: { id, documentType, version, title, content, isRequired, effectiveAt }` |
| 400 | `INVALID_INPUT` |
| 404 | `CONSENT_DOCUMENT_NOT_FOUND` |

### POST `/auth/signup`

`Content-Type: application/json`으로 보낸다.

| 필드 | 형식 |
|---|---|
| `email` | 이메일 주소. 서버에서 소문자로 정규화한다. |
| `password` | 영문과 숫자를 포함해 8자 이상, UTF-8 기준 최대 72바이트 |
| `nickname` | 앞뒤 공백을 제외하고 2~20자 |
| `agreedConsentDocumentIds` | 현재 시행 중인 `SIGNUP_PRIVACY` 문서 ID 하나가 담긴 UUID 배열 |

| HTTP | 응답 |
|---|---|
| 201 | `data: { userId }` |
| 400 | `INVALID_INPUT` 또는 `INVALID_CONSENT` |
| 404 | `CONSENT_DOCUMENT_NOT_FOUND` |
| 409 | `EMAIL_ALREADY_EXISTS` |

### POST `/auth/login`

JSON으로 `email`과 `password`를 보낸다. 발급된 JWT는 1시간 동안 유효하다.

| HTTP | 응답 |
|---|---|
| 200 | `data: { accessToken, user: { id, nickname } }` |
| 400 | `INVALID_INPUT` |
| 401 | `INVALID_CREDENTIALS` |
| 503 | `AUTH_UNAVAILABLE` |

### GET `/auth/me`

`Authorization: Bearer <accessToken>`을 보낸다.

| HTTP | 응답 |
|---|---|
| 200 | `data: { id, nickname }` |
| 401 | `INVALID_ACCESS_TOKEN` |
| 503 | `AUTH_UNAVAILABLE` |

## 계약서 내역과 분석 결과

두 API에 `Authorization: Bearer <accessToken>`을 보낸다.

### GET `/contracts`

로그인한 회원의 삭제되지 않은 계약서를 최신순으로 반환한다. `data`는 배열이며 항목은 `{ id, title, processingStatus, createdAt }`이다. 내역이 없으면 빈 배열을 반환한다. 제목이 없는 계약서는 `title`이 `null`이다.

`processingStatus` 값은 `UPLOADED`, `OCR_PROCESSING`, `RETAKE_REQUIRED`, `EXTRACTING`, `REVIEWING`, `COMPLETED`, `FAILED`다.

### GET `/contracts/{id}/analysis`

현재 공개된 성공 결과를 반환한다. 재분석이 실패한 뒤에도 이전 공개 결과가 있으면 읽을 수 있다. `processingStatus`는 현재 계약서 상태이며, `completedAt`은 공개된 리뷰의 완료 시각이다.

| HTTP | 응답 |
|---|---|
| 200 | `data: { contractId, title, processingStatus, reviewId, summary, findings, completedAt, conditions }` |
| 400 | `INVALID_INPUT` |
| 401 | `INVALID_ACCESS_TOKEN` |
| 404 | `CONTRACT_NOT_FOUND`. 없는 계약서, 삭제된 계약서, 다른 회원 계약서는 같은 코드로 응답한다. |
| 409 | `ANALYSIS_NOT_READY`. 현재 공개된 분석 결과가 없다. |

`conditions`에는 `propertyType`, `propertyAddressMasked`, `depositAmount`, `monthlyRentAmount`, `maintenanceFeeAmount`가 들어 있다. 추출되지 않은 필드는 `null`이다. 금액은 원 단위다. `findings`는 저장된 검토 항목 배열이며 항목 내부 필드는 AI와 프론트 연동 작업에서 확정한다.
