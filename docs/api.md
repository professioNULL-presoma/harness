# API 명세

백엔드가 API를 만들거나 바꿀 때 이 문서를 먼저 고치는 PR을 올립니다. 프론트는 이 문서를 기준으로 연동합니다.

## 등기부 확인 API

**프론트 연동 초안 · 2026-12-23 · [backend #30](https://github.com/professioNULL-presoma/backend/issues/30)**

Base URL은 `https://myzipsa.org/api`다. 아래 경로의 `/v1`을 한 번만 붙인다. Spring 요청에는 `Authorization: Bearer <accessToken>`을 보낸다. 회원 ID는 토큰에서 읽는다.

현재 업로드는 최신 `CONTRACT_PROCESSING` 동의를 재검증한다. 등기부 처리까지 포함하는 동의 문안·범위 확정 후 운영한다. Spring만 내부 `POST /check`를 호출한다. 이 문서는 backend #30 연동용이며 배포 전이다.

| 화면 동작 | Spring 요청 | 성공 시 다음 동작 |
|---|---|---|
| 등기부 업로드 권한 발급 | POST /v1/uploads?purpose=registry | 201 · S3에 직접 업로드 |
| 확인 요청 | POST /v1/checks | 202 · checkId 보관 |
| 결과 조회 | GET /v1/checks/{checkId} | 200 · status에 따라 표시 |
| 내 확인 내역 | GET /v1/checks?page=0&size=20 | 200 · 선택한 checkId로 결과 조회 |

내부 엔진 규격은 [POST /check](./check.md)를 참고한다. 기본 확인은 2번부터 시작한다. 등기부로 상세 확인할 때는 1번부터 시작한다.

### 1. 등기부 PDF 올리기 (상세 확인)

`POST /v1/uploads?purpose=registry`로 등기부 전용 권한을 발급받는다. 기존 계약서 업로드는 `purpose`를 생략한다. 두 용도의 업로드는 서로 바꿔 쓸 수 없다. 등기부 기본 경로는 `incoming/registry/`다. 클라이언트는 응답의 `fields.key`를 그대로 사용한다.

개인정보를 가린 최종 PDF 한 개를 사용한다. 현재 동의 문서의 UUID를 consentDocumentId로 보내고 실제 동의를 받은 경우에만 agreed를 true로 보낸다. checksumSha256은 최종 파일 바이트의 SHA-256을 Base64로 인코딩한 값이다.

```js
const digest = await crypto.subtle.digest("SHA-256", await file.arrayBuffer());
const body = {
  displayName: "registry.pdf", fileType: "application/pdf",
  fileSizeBytes: file.size, consentDocumentId, agreed: true,
  checksumSha256: btoa(String.fromCharCode(...new Uint8Array(digest)))
};
const res = await fetch("https://myzipsa.org/api/v1/uploads?purpose=registry", {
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

### 2. 확인 요청

기본 확인은 `uploadId`를 생략하거나 null로 보내고, 상세 확인은 S3 업로드 성공 후 발급된 ID를 포함한다. 둘 다 POST /v1/checks를 사용한다. 기본 확인은 요청마다 새 checkId가 발급된다.

```json
{"address":"부산광역시 예시구 예시로 1 101호","deposit":50000000,"monthlyRent":0,"contractDate":"2026-12-21"}
```

주소, 보증금, 월세, 계약일은 두 단계 모두 필수다. 금액은 원 단위 정수이며 월세가 없는 경우만 0이다. 계약일은 YYYY-MM-DD 전체 날짜로 보낸다. 같은 달의 설정·말소를 구분해야 하므로 임의로 1일을 채우지 않는다.

```json
{"uploadId":"073bf641-16b7-48f3-98fb-f4d0e14a7120","address":"부산광역시 예시구 예시로 1 101호","deposit":50000000,"monthlyRent":300000,"otherDeposits":null,"contractDate":"2026-12-21","userChecks":{"contract_party":true,"deposit_account":true,"tax_arrears":null,"landlord_hug_list":null}}
```

`userChecks`는 선택 입력이다. 계약 상대방 일치, 입금 계좌 명의, 세금 체납, 임대인 보증사고 이력 순이며 각 값은 true/false/null이다. `true`는 기준을 통과하는 쪽으로 확인한 경우(소유자와 같음, 소유자 명의 계좌, 체납 없음, HUG 이력 없음)이고 `false`는 확인했는데 그렇지 않은 경우다. 키별 뜻과 화면 질문 예는 [check.md](./check.md)의 `user_checks` 표를 따른다. 조회만 하고 결과를 모르면 null이다. 미확인은 null 또는 키 생략으로 보낸다. 미확인을 false로 바꾸지 않는다. Spring은 `monthly_rent`, `contract_date`, `user_checks`로 변환하고 본인 업로드에서만 `registry_s3_key`를 가져온다. `otherDeposits`는 다른 임차인의 보증금 합계(원)를 뜻한다. 0 이상 정수만 허용하며 모르면 생략하거나 null로 보낸다. 0은 없음을 확인한 경우다. 다가구는 건물 전체, 다세대·오피스텔은 해당 호실 기준이다. 등기부에 임차권·전세권이 없다는 이유만으로 0을 넣지 않는다 (미등기 임차인이 있을 수 있다). 엔진 필드는 `other_deposits`다.

상세 확인에서 서버는 업로드 소유자와 파일을 검증하고 저장된 키를 사용한다. 같은 업로드와 입력을 재전송하면 기존 checkId를 반환하고 중복 실행하지 않는다. 입력이 달라지면 409다. 기존 요청의 현재 상태가 반환될 수 있다. FAILED 재시도 시 새로 업로드한다.

```json
{"checkId":"af342e73-d1de-4486-b1a9-050713519598","status":"PROCESSING"}
```

### 3. 결과 조회

GET /v1/checks/{checkId}가 PROCESSING이면 result는 null이다. 3초 간격으로 조회하고 화면 이탈 또는 COMPLETED, FAILED에서 중단한다. 아래는 완료 응답 예시다.

```json
{"checkId":"af342e73-d1de-4486-b1a9-050713519598","status":"COMPLETED","address":"부산광역시 가상구 예시로 1 101동 0101호","result":{"items":[{"id":"title_restriction","status":"unreadable","passed":null,"evidence":"갑구 판독 불가","source":"등기부 갑구"}],"score":{"checked":0,"passed":0,"missing":11},"grade":null,"registry_viewed_on":"2026-12-21","notice":"11개 중 0개를 확인했고 0개가 통과했습니다.","disclaimer":"참고용 안내입니다.","engine_version":"예시"},"failure":null}
```

완료 예시는 일부 항목만 표시했다. `checked`일 때 `passed`가 true면 통과, false면 미통과다. `missing`(미확보)과 `unreadable`(판독 불가)은 `passed=null`이며 통과로 표시하지 않는다. `priority_repayment`, `balance_day_registry`는 안내로 점수에서 제외하며 checked여도 passed가 null이다. 항목의 `value`, `threshold`는 근거와 함께 표시할 수 있다. score는 checked, passed, missing 건수이고 등기부 세 항목(`prior_mortgage`, `title_restriction`, `recent_transfer`) 중 하나라도 checked면 `grade`는 확인 양호·주의·확인 필요 중 하나다. 모두 미확인이면 `grade=null`이다. 이때 등급을 숨기고 확인 건수와 통과 건수를 보여준다. `result.registry_viewed_on`은 열람일(YYYY-MM-DD)이며 알 수 없으면 null이다. 계약일보다 30일 넘게 앞서면 엔진이 notice에 최신본 안내를 추가한다. notice와 disclaimer를 함께 표시한다.

엔진 오류나 잘못된 응답은 `{"status":"FAILED","result":null,"failure":{"code":"CHECK_FAILED","message":"확인을 완료하지 못했습니다."}}`와 checkId를 반환한다. 원본 주소와 S3 키는 공개 결과·내역에 포함하지 않는다.

#### 항목별 법령·판례 표시

[AI #47](https://github.com/professioNULL-presoma/ai/pull/47)과 [내부 명세 #11](https://github.com/professioNULL-presoma/harness/pull/11) 기준으로 엔진 v0.3부터 다음 값을 `result.items[]`에서 읽는다.

- `law_refs`는 조문 목록이다. `law_name`, `article`, `title`, `text`를 표시하고 `effective_date`(YYYYMMDD)와 `url`은 값이 있을 때만 표시한다.
- `precedents`는 대법원 사건번호 문자열 배열로 최대 2건이다. 계약서 특약 검토의 판례 객체와 형식이 다르다.
- 이전 버전에서 필드가 생략되거나 배열이 비어 있으면 해당 영역을 숨긴다. 법령·판례는 참고 자료이며 항목의 통과 여부와 점수를 바꾸지 않는다.

### 4. 내 확인 내역

GET /v1/checks는 본인 기록만 최신순으로 반환한다. page는 0부터, size는 기본 20이며 1~100이다. 빈 목록도 200과 items=[]를 반환한다.

목록의 `items[].address`와 단건 응답 최상위 `address`는 로그인한 본인이 접수할 때 입력한 동·호 포함 주소다. 기본·상세 확인 모두 앞뒤 공백을 제거한 주소만 별도로 저장하며, 처리 중이나 실패한 기록도 같은 기준으로 표시한다. AI가 돌려준 주소나 등기부 원문은 사용하지 않는다. 이전 기록처럼 저장된 주소가 없으면 `null`이다. 필드가 없는 이전 서버 응답도 허용한다. 응답을 캐시하지 않으며 다른 사용자의 내역은 포함하지 않는다. 단건의 `result` 내부에는 주소를 넣지 않는다. 주소만으로 금액·계약일 등 다른 입력을 복원하거나 재접수하지 않는다.

```json
{"items":[{"checkId":"af342e73-d1de-4486-b1a9-050713519598","status":"COMPLETED","createdAt":"2026-12-21T06:00:00Z","address":"부산광역시 가상구 예시로 1 101동 0101호"}],"page":0,"size":20,"hasNext":false}
```

### 오류 처리

오류는 error.code, error.message, error.details를 읽는다. 400은 입력 수정, 401은 재인증, 404는 타인 소유와 미존재를 동일하게 안내한다. 409는 동의 버전 또는 업로드 충돌, 413은 용량, 415는 파일 형식을 확인한다. 422는 등기부 마스킹 또는 PDF 텍스트 상태를 확인한다. 503은 접수 실패로 안내한다. S3 오류는 별도로 처리하고 확인 요청을 중단한다.

## 계약서 특약 확인 API

전세·월세 계약서의 특약을 확인하는 보조 기능이다. 아래는 이 기능에 필요한 인증·동의, 계약서 등록 및 분석 결과 조회 절차다.

- 인증: `Authorization: Bearer <accessToken>`
- 날짜: ISO 8601 (`2026-12-09T19:00:00+09:00`)

### 응답 형식

```json
{ "success": true, "data": { }, "error": null }
```

```json
{ "success": false, "data": null, "error": { "code": "CONTRACT_NOT_FOUND", "message": "계약서를 찾을 수 없습니다." } }
```

### 엔드포인트 목록

| 기능 | Method | URL | 인증 | 담당 | 상태 |
|---|---|---|---|---|---|
| 회원가입 | POST | `/auth/signup` | X | 채민 | 개발 중 |
| 로그인 | POST | `/auth/login` | X | 채민 | 개발 중 |
| 현재 회원 | GET | `/auth/me` | O | 채민 | 개발 중 |
| 현재 동의 문서 | GET | `/consent-documents/{type}` | X | 채민 | 개발 중 |
| 회원 탈퇴 | DELETE | `/v1/users/me` | O | 소희 | 개발 중 |
| 계약서 업로드 | POST | `/contracts` | O | 예준 | 설계 중 |
| 계약서 목록 | GET | `/contracts` | O | 채민 | 개발 중 |
| 계약서 분석 결과 | GET | `/contracts/{id}/analysis` | O | 소희 | 개발 중 |

상태: `설계 중` → `개발 중` → `완료`

### 인증과 동의 문서

#### GET `/consent-documents/{type}`

현재 시행 중인 활성 문서 중 최신 버전을 반환한다. `type`은 `SIGNUP_PRIVACY`, `CONTRACT_PROCESSING`, `EXPERT_SHARING`, `RESEARCH_USE` 중 하나다.

| HTTP | 응답 |
|---|---|
| 200 | `data: { id, documentType, version, title, content, isRequired, effectiveAt }` |
| 400 | `INVALID_INPUT` |
| 404 | `CONSENT_DOCUMENT_NOT_FOUND` |

#### POST `/auth/signup`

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

#### POST `/auth/login`

JSON으로 `email`과 `password`를 보낸다. 발급된 JWT는 1시간 동안 유효하다.

| HTTP | 응답 |
|---|---|
| 200 | `data: { accessToken, user: { id, nickname } }` |
| 400 | `INVALID_INPUT` |
| 401 | `INVALID_CREDENTIALS` |
| 503 | `AUTH_UNAVAILABLE` |

#### GET `/auth/me`

`Authorization: Bearer <accessToken>`을 보낸다.

| HTTP | 응답 |
|---|---|
| 200 | `data: { id, nickname }` |
| 401 | `INVALID_ACCESS_TOKEN` |
| 503 | `AUTH_UNAVAILABLE` |

#### DELETE `/v1/users/me`

`Authorization: Bearer <accessToken>`과 함께 JSON으로 `password`를 보낸다. 비밀번호로 본인을 다시 확인한 뒤 탈퇴한다.

- 체크리스트 기록(`registry_checks`의 접수 주소와 결과)을 삭제한다. 접수 주소 보관 기간은 탈퇴 시까지다.
- 로그인 세션을 삭제하고 refresh 쿠키를 만료한다. 이미 발급된 access token도 더 이상 인증되지 않는다.
- 계정의 이메일·닉네임·비밀번호를 비식별 값으로 바꾸고 상태를 `WITHDRAWN`으로 둔다. 같은 이메일로 다시 가입할 수 있다.
- 계약서 분석 기록의 삭제 범위는 별도로 정한다.

| HTTP | 응답 |
|---|---|
| 204 | 본문 없음 |
| 401 | `AUTHENTICATION_REQUIRED`, `TOKEN_EXPIRED`(access 토큰 만료, refresh 뒤 다시 요청), `INVALID_TOKEN` 또는 `INVALID_CREDENTIALS`(비밀번호 불일치) |

### 계약서 내역과 분석 결과

두 API에 `Authorization: Bearer <accessToken>`을 보낸다.

#### GET `/contracts`

로그인한 회원의 삭제되지 않은 계약서를 최신순으로 반환한다. `data`는 배열이며 항목은 `{ id, title, processingStatus, createdAt }`이다. 내역이 없으면 빈 배열을 반환한다. 제목이 없는 계약서는 `title`이 `null`이다.

`processingStatus` 값은 `UPLOADED`, `OCR_PROCESSING`, `RETAKE_REQUIRED`, `EXTRACTING`, `REVIEWING`, `COMPLETED`, `FAILED`다.

#### GET `/contracts/{id}/analysis`

현재 공개된 성공 결과를 반환한다. 재분석이 실패한 뒤에도 이전 공개 결과가 있으면 읽을 수 있다. `processingStatus`는 현재 계약서 상태이며, `completedAt`은 공개된 리뷰의 완료 시각이다.

| HTTP | 응답 |
|---|---|
| 200 | `data: { contractId, title, processingStatus, reviewId, summary, findings, completedAt, conditions }` |
| 400 | `INVALID_INPUT` |
| 401 | `INVALID_ACCESS_TOKEN` |
| 404 | `CONTRACT_NOT_FOUND`. 없는 계약서, 삭제된 계약서, 다른 회원 계약서는 같은 코드로 응답한다. |
| 409 | `ANALYSIS_NOT_READY`. 현재 공개된 분석 결과가 없다. |

`conditions`에는 `propertyType`, `propertyAddressMasked`, `depositAmount`, `monthlyRentAmount`, `maintenanceFeeAmount`가 들어 있다. 추출되지 않은 필드는 `null`이다. 금액은 원 단위다. `findings`는 저장된 검토 항목 배열이며 항목 내부 필드는 AI와 프론트 연동 작업에서 확정한다.
