# 보증금 확인 API (`/check`)

> **v0.3** · 작성: 소희(ai) · ai 레포 `engine/schema.py`, `engine/check.py` 기준
> backend(채민)가 호출하고 결과를 저장한다 (backend #30). 형식이 바뀌면 이 문서와 [schemas/](schemas/)를 먼저 고친다.
> **JSON Schema**: [schemas/check.request.json](schemas/check.request.json), [schemas/check.response.json](schemas/check.response.json) (ai 코드에서 자동 생성, `python scripts/export_schemas.py`)

주소·보증금·계약일·등기부로 공공기관 기준 항목을 확인하고, 항목별 결과와 점수·등급을 돌려준다. 결론("안전하다", "돌려받을 수 없다")은 쓰지 않는다 (대법원 2007도1039).

## 1. 호출

`POST /check` · `Content-Type: application/json` · backend → ai 내부 HTTP

### 요청

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `address` | string | O | 도로명 또는 지번 + 동·호. 예: `부산광역시 가상구 테스트로 102, 샘플빌 301호` |
| `deposit` | int | O | 보증금(원), 0 이상 |
| `monthly_rent` | int | O | 월세(원). 전세면 0 |
| `contract_date` | string | O | 계약일 `YYYY-MM-DD`. 등기부는 이 날짜까지 접수된 내역으로 본다 |
| `registry_s3_key` | string \| null | X | 마스킹한 등기부 PDF의 S3 키. backend가 업로드한 회원의 파일인지 확인한 뒤에만 보낸다. 없으면 등기부 항목이 `missing` |
| `other_deposits` | int \| null | X | 다른 임차인 보증금 합계(원), 사용자 입력. 다가구처럼 등기부에 안 나오는 경우에 쓴다. 모르면 `null`(0과 다름). 다가구는 건물 전체, 다세대·오피스텔은 해당 호실 기준. 등기부에 임차권·전세권이 없다는 이유만으로 0을 넣지 않는다 |
| `user_checks` | object | X | 사용자 직접 체크. 키는 아래 4개만 허용, 값은 `true` / `false` / `null`(체크 안 함) |

`user_checks` 값은 **`true` = 기준을 통과하는 쪽으로 확인함**, `false` = 확인했는데 그렇지 않음, `null` = 모르거나 아직 확인하지 않음이다. 엔진은 값을 그대로 `passed`로 쓰므로 화면 질문은 "예"가 기준 통과가 되게 묻는다. 임대인 이름은 서버로 보내지 않는다.

| 키 | `true` | `false` | 화면 질문 예 |
|---|---|---|---|
| `contract_party` | 계약 상대방이 등기부 소유자와 같음 | 다름 | 계약할 사람이 등기부의 소유자와 같나요? |
| `deposit_account` | 보증금 입금 계좌가 소유자 명의 | 아님 | 보증금을 소유자 명의 계좌로 보내나요? |
| `tax_arrears` | 임대인 세금 체납이 없음 (납세증명서 등) | 체납이 있음 | 납세증명서 등으로 확인했을 때 집주인의 세금 체납이 없었나요? |
| `landlord_hug_list` | HUG 조회에서 임대인 보증사고 이력이 없음 | 이력이 있음 | HUG에서 조회했을 때 임대인 보증사고 이력이 없었나요? |

조회만 하고 결과를 모르면 `null`이다. "조회했나요?"처럼 물으면 이력이 있어도 `true`가 되어 통과로 센다.

```json
{
  "address": "부산광역시 가상구 테스트로 102, 샘플빌 301호",
  "deposit": 100000000,
  "monthly_rent": 0,
  "contract_date": "2026-12-20",
  "registry_s3_key": "registries/abc123.pdf",
  "other_deposits": null,
  "user_checks": { "contract_party": true, "deposit_account": true, "tax_arrears": null, "landlord_hug_list": true }
}
```

### 응답 `200`

| 필드 | 설명 |
|---|---|
| `address` | 요청 주소 그대로 |
| `items` | 항목 결과 13개 (점수 대상 11 + 안내 2). 아래 2장 |
| `score` | `{ checked, passed, missing }`. 점수 대상 11개 기준 |
| `grade` | `확인 양호` / `주의` / `확인 필요` / `null`. 등기부 항목을 하나도 확인하지 못하면(미제출·판독 실패) `null`이다. 아래 3장 |
| `notice` | 확인 범위와 다음 행동 안내 문장. 화면에 그대로 보여 준다 |
| `registry_viewed_on` | 결과에 쓴 등기부의 열람일 `YYYY-MM-DD`. 등기부가 없거나 못 읽으면 `null`. 화면에 "○월 ○일 열람한 등기부 기준"으로 보여 준다 |
| `disclaimer` | 면책 문구. 결과 화면 하단에 항상 보여 준다 |
| `engine_version` | 엔진 버전. 결과와 함께 저장한다 |

```json
{
  "address": "부산광역시 가상구 테스트로 102, 샘플빌 301호",
  "items": [
    {
      "id": "prior_mortgage",
      "status": "checked",
      "passed": false,
      "value": null,
      "threshold": null,
      "evidence": "을구 1번 근저당 채권최고액 1억 2,000만 원, 2024-03-02 접수",
      "source": "등기사항전부증명서",
      "law_refs": [
        {
          "law_name": "주택임대차보호법",
          "article": "제3조의2",
          "title": "보증금의 회수",
          "text": "제3조의2(보증금의 회수) ① 임차인(제3조제2항 및 제3항의 법인을 포함한다. 이하 같다)이 …",
          "effective_date": "20260102",
          "url": "https://www.law.go.kr/법령/주택임대차보호법/제3조의2"
        },
        {
          "law_name": "민법",
          "article": "제356조",
          "title": "저당권의 내용",
          "text": "제356조(저당권의 내용) 저당권자는 채무자 또는 제삼자가 점유를 이전하지 아니하고 …",
          "effective_date": "20260317",
          "url": "https://www.law.go.kr/법령/민법/제356조"
        }
      ],
      "precedents": []
    },
    {
      "id": "jeonse_ratio",
      "status": "checked",
      "passed": true,
      "value": 0.5,
      "threshold": 0.7,
      "evidence": "보증금 1억 원, 매매 시세 2억 원",
      "source": "국토교통부 실거래가",
      "law_refs": [],
      "precedents": []
    },
    {
      "id": "priority_repayment",
      "status": "checked",
      "passed": null,
      "value": 100000000,
      "threshold": 85000000,
      "evidence": "보증금 1억 원, 부산광역시(군 제외) 적용 기준 보증금 8,500만 원 이하, 한도 2,800만 원",
      "source": "주택임대차보호법 시행령 제10조·제11조",
      "law_refs": [
        { "law_name": "주택임대차보호법", "article": "제8조", "title": "보증금 중 일정액의 보호", "text": "…", "effective_date": "20260102", "url": "https://www.law.go.kr/법령/주택임대차보호법/제8조" },
        { "law_name": "주택임대차보호법 시행령", "article": "제10조", "title": "보증금 중 일정액의 범위 등", "text": "…", "effective_date": "20260701", "url": "https://www.law.go.kr/법령/주택임대차보호법 시행령/제10조" },
        { "law_name": "주택임대차보호법 시행령", "article": "제11조", "title": "우선변제를 받을 임차인의 범위", "text": "…", "effective_date": "20260701", "url": "https://www.law.go.kr/법령/주택임대차보호법 시행령/제11조" }
      ],
      "precedents": []
    }
  ],
  "score": { "checked": 11, "passed": 9, "missing": 0 },
  "grade": "주의",
  "notice": "점수 대상 11개 중 11개를 확인했고 9개가 기준을 통과했습니다. 앞선 담보, 선순위 채권 비율 항목이 기준을 통과하지 못했습니다. 근거를 보고 계약 조건을 다시 살펴보세요.",
  "registry_viewed_on": "2026-12-18",
  "disclaimer": "이 결과는 국토교통부, 주택도시보증공사(HUG) 등 공공기관 자료와 대법원 판례를 바탕으로 만든 확인 기준을 통과했는지 보여 주는 참고 정보입니다. …",
  "engine_version": "0.3.0"
}
```

예시는 가상 테스트 물건이며 `items`를 3개만 남겼다. 실제 응답에는 13개가 모두 들어 있다. 조문 `text`는 길어서 `…`로 줄였고 실제 응답에는 본문 전체가 들어 있다. `precedents`는 판례 코퍼스에 맞는 판례가 있으면 사건번호가 들어간다.

`law_refs`·`precedents`는 법령 연결(ai #47) 이후 응답에 항상 있고 근거가 없으면 `[]`다. 그 전에 저장한 결과에는 두 필드가 아예 없을 수 있으니, 없거나 비어 있으면 근거 영역을 숨긴다.

## 2. 항목

### 항목 결과 필드

| 필드 | 설명 |
|---|---|
| `id` | 항목 id (아래 표) |
| `status` | `checked`(확인함) / `missing`(자료가 없어 확인 못 함) / `unreadable`(자료는 있으나 읽지 못함) |
| `passed` | `checked`면 `true` / `false`, 아니면 `null`. 안내 항목은 항상 `null` |
| `value`, `threshold` | 확인한 값과 비교한 기준값 (비율은 0~1, 금액은 원, 기간은 일). 없으면 `null` |
| `evidence` | 확인한 사실 문장 (등기부 쪽·순위 번호 등). 결론 표현은 들어가지 않는다 |
| `source` | 기준·자료의 출처 |
| `law_refs` | 관련 법령 조문 목록 (LawRef, [findings.md](./findings.md#lawref-법령-근거) 참고). 항목마다 정해 둔 조문이며 통과 여부와 상관없이 같다. 연결할 조문이 없는 항목(전세가율·보증보험 등 집사·HUG 기준)은 `[]` |
| `precedents` | 관련 대법원 판례 사건번호 최대 2개. 그 항목 주제로 모은 판례 중 연결 조문을 인용한 것. **참고 정보로만** 표시한다. 링크는 `https://www.law.go.kr/판례/(사건번호)` |

### 항목 목록

| id | 이름 | 점수 | 자료 |
|---|---|---|---|
| `prior_mortgage` | 앞선 담보 | O | 등기부 을구 |
| `title_restriction` | 권리 제한 등기 (신탁·압류·가압류·가처분·경매개시) | O | 등기부 갑구 |
| `recent_transfer` | 최근 소유권 이전 | O | 등기부 갑구 |
| `illegal_building` | 위반건축물 | O | 건축물대장 |
| `jeonse_ratio` | 전세가율 | O | 공시가격·실거래가 |
| `guarantee_insurance` | 전세보증보험 가입 가능 | O | 공시가격·보증금 |
| `senior_debt_ratio` | 선순위 채권 비율 | O | 등기부 을구 금액·공시가격 |
| `contract_party` | 계약 상대방 일치 | O | 사용자 체크 |
| `deposit_account` | 입금 계좌 명의 | O | 사용자 체크 |
| `tax_arrears` | 세금 체납 | O | 사용자 체크 |
| `landlord_hug_list` | 임대인 보증사고 이력 | O | 사용자 체크 (HUG 페이지에서 직접 조회) |
| `priority_repayment` | 최우선변제 안내 | 안내 | 보증금·지역 기준 |
| `balance_day_registry` | 잔금 전 등기 변동 안내 | 안내 | - |

`items`의 순서는 등기부 항목 → 시세 항목 → 사용자 체크 → 안내 순이다. 화면에서 다시 정렬해도 된다.

## 3. 점수와 등급

- 점수 대상은 안내 2개를 뺀 11개다. `missing`·`unreadable`은 분모에 넣지 않고 `score.missing`에 센다. 확인하지 못한 항목을 통과로 저장하거나 보여 주지 않는다
- 화면 표기 예: "11개 중 9개 확인, 그중 8개 통과 · 2개 확인 못 함"

두 단계로 보여 준다.

- **1단계 (등기부 없이)**: 주소·보증금·월세·계약일은 1단계에도 필수다(시세·최우선변제를 계약일 기준으로 본다). 등기부 항목(`prior_mortgage`, `title_restriction`, `recent_transfer`)을 하나도 확인하지 못하면 `grade`가 `null`이다. 화면은 등급 없이 "11개 중 n개 확인, n개 통과"와 `notice`만 보여 준다. 등기부 없이는 확인 범위가 늘 좁아서, 등급을 매기면 항상 확인 필요가 나오기 때문이다
- **2단계 (등기부 포함)**: 아래 표대로 등급이 나온다

| 등급 | 조건 |
|---|---|
| `null` | 등기부 항목을 하나도 확인하지 못함 (미제출·판독 실패) |
| 확인 양호 | 확인한 항목이 모두 통과 |
| 주의 | 확인한 항목의 70% 이상 통과 |
| 확인 필요 | 70% 미만 통과, 또는 확인한 항목이 6개 미만(0개 포함), 또는 `title_restriction`·`landlord_hug_list` 미통과 |

기준값은 정답셋 측정 결과에 따라 바뀔 수 있다. 바뀌면 `engine_version`을 올린다.

등기부 열람일이 계약일보다 30일 넘게 앞서면 `notice` 끝에 최신 등기부로 다시 확인하라는 안내가 붙는다. 등급은 바뀌지 않는다.

## 4. 오류

| HTTP | 언제 | backend 처리 |
|---|---|---|
| 422 | 필수 필드 누락, 음수 금액, 날짜 형식 오류, 알 수 없는 `user_checks` 키 | 입력 오류로 응답, 재시도하지 않음 |
| 500 | 엔진 내부 오류 | 결과를 저장하지 않고 실패 처리 |

등기부를 내려받지 못하거나 읽지 못한 경우, 공공 API 조회가 실패한 경우는 오류가 아니다. 해당 항목이 `missing`·`unreadable`로 오고 `200`으로 응답한다.

## 5. 처리 시간과 보안

- 처리 시간 목표 30초 이내. 등기부 PDF 읽기와 공공 API 조회(요청당 4초, 한 번에 최대 8초)가 대부분이다. 실제 측정 후 이 문서에 적는다
- ai는 주소·등기부 내용을 로그에 남기지 않는다. 등기부 PDF는 메모리에서만 읽고 저장하지 않는다
- `registry_s3_key`는 backend가 소유권을 확인한 파일만 보낸다. ai는 키가 누구 것인지 확인하지 않는다

## 6. 법령·판례 근거 (v0.3)

- 국가법령정보 공동활용 API에서 확인한 현행 조문·대법원 판례만 연결한다 (ai `legal/corpus.json`). 시행 전 조문과 확인 못 한 자료는 연결하지 않는다
- 항목별 연결표는 ai `legal/refs.py`의 `ITEM_ARTICLES`
- 조문·판례는 판단 근거가 아니라 **관련 정보**다. 화면에서 "이 법에 따라 위험" 같은 결론으로 쓰지 않는다

## 7. 정해지지 않은 것

- 결과 저장 형식: backend #30에서 `items`를 그대로 JSON으로 저장할지, 항목별 행으로 나눌지 정한다
