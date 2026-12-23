# AI 분석 결과 형식 (findings · 조건 정리)

> **v0.3** · 작성: 소희(ai) · ai 레포 `/extract`, `/review` 구현 기준 (12/2: 근거 뜻 비교, 값·근거 일치 확인, 서버가 만드는 summary)
> 이 형식이 정해져야 backend 저장, frontend 결과 화면, 자문단 정답셋 작성을 시작할 수 있습니다.
> **JSON Schema**: [docs/schemas/](schemas/) (ai 코드에서 자동 생성, `python scripts/export_schemas.py`). Spring DTO는 이 스키마 기준으로 만듭니다.

| 누가 | 어떻게 쓰나 |
|---|---|
| ai | `/extract`, `/review` 응답으로 만든다 |
| backend | `contract_details`, `contract_reviews`, `contract_questions`에 저장한다 ([6장](#6-backend-저장-매핑-spring)) |
| frontend | 결과 화면(요약, 위험도, 꼭 알아야 할 점, 상의할 점, 원문 근거), 질문 목록을 그린다 |
| 연구 | 자문단 정답셋(`expert_answers.answer_items`)을 **같은 형태**로 쓴다 → AI 결과와 자동 비교 |

## 1. 한눈에 보기

`/review` 응답 예시입니다. 형식을 보여 주려고 4개만 남겼습니다. 가상 계약서로 실제 호출하면 15개(주의 2 · 확인 10 · 양호 3)가 나옵니다.

```json
{
  "summary": "보증금 500만 원, 월세 45만 원, 관리비 5만 원, 계약 기간 2027년 1월 1일~2028년 12월 31일인 계약이에요. 주의할 점 2개, 확인할 점 10개를 찾았어요. 특히 보증금 공제, 중도 퇴실 조건은 계약 전에 꼭 확인해 보세요. 계약서에 빠진 내용 5개도 집주인과 정해 두면 좋아요.",
  "counts": { "CAUTION": 2, "CHECK": 1, "GOOD": 1 },
  "findings": [
    {
      "id": "f1",
      "category": "MUST_KNOW",
      "risk_level": "CAUTION",
      "topic": "EARLY_TERMINATION",
      "title": "중도 퇴실하면 새 세입자와 중개수수료를 내가 책임져요",
      "explanation": "계약 기간 중에 나가려면 다음 세입자를 직접 구하고, 그 중개수수료도 내야 한다는 조건입니다.",
      "actions": [
        "중도 퇴실 가능성이 있다면 계약 전에 부담 범위를 줄일 수 있는지 상의하기",
        "새 세입자를 못 구하면 보증금은 언제 돌려받는지 확인하기"
      ],
      "evidence": [
        { "page": 2, "clause_label": "특약 3항", "text": "계약기간 내 중도 퇴실 시 임차인이 새 임차인을 구하고 중개수수료를 부담한다.", "bbox": null }
      ],
      "question": "중도 퇴실할 때 새 세입자를 못 구하면 보증금은 언제 돌려주시나요?",
      "law_refs": [],
      "precedents": []
    },
    {
      "id": "f2",
      "category": "MUST_KNOW",
      "risk_level": "CAUTION",
      "topic": "DEPOSIT_DEDUCTION",
      "title": "퇴실 청소비 15만 원이 보증금에서 빠져요",
      "explanation": "나갈 때 청소 상태와 관계없이 15만 원을 공제하는 조건입니다.",
      "actions": ["청소를 직접 하면 공제하지 않는지 상의하기"],
      "evidence": [
        { "page": 2, "clause_label": "특약 2항", "text": "퇴실 시 청소비 15만원은 보증금에서 공제한다.", "bbox": null }
      ],
      "question": "직접 청소하고 나가도 청소비 15만 원을 공제하시나요?",
      "law_refs": [
        {
          "law_name": "민법",
          "article": "제398조",
          "title": "배상액의 예정",
          "text": "제398조(배상액의 예정) ①당사자는 채무불이행에 관한 손해배상액을 예정할 수 있다. ②손해배상의 예정액이 부당히 과다한 경우에는 법원은 적당히 감액할 수 있다. …",
          "effective_date": "20260317",
          "url": "https://www.law.go.kr/법령/민법/제398조"
        }
      ],
      "precedents": []
    },
    {
      "id": "f3",
      "category": "MISSING",
      "risk_level": "CHECK",
      "topic": "MAINTENANCE_FEE",
      "title": "관리비에 무엇이 포함되는지 적혀 있지 않아요",
      "explanation": "관리비 5만 원의 포함 항목이 '별도 협의'로 되어 있어, 수도·인터넷 등을 따로 내야 하는지 알 수 없습니다.",
      "actions": ["포함 항목을 계약서 특약에 적어 달라고 요청하기"],
      "evidence": [
        { "page": 1, "clause_label": "제1조", "text": "관리비 금 오만원정 (₩50,000) (정액, 포함 항목: 별도 협의)", "bbox": null }
      ],
      "question": "관리비 5만 원에 수도, 인터넷, 전기 중 무엇이 포함되나요?",
      "law_refs": [],
      "precedents": []
    },
    {
      "id": "f4",
      "category": "MUST_KNOW",
      "risk_level": "GOOD",
      "topic": "LEASE_TERM",
      "title": "계약 기간은 2년이에요",
      "explanation": "2027년 1월 1일부터 2028년 12월 31일까지 24개월입니다.",
      "actions": [],
      "evidence": [
        { "page": 1, "clause_label": "제2조", "text": "임대차 기간은 인도일로부터 2028년 12월 31일까지(24개월)로 한다.", "bbox": null }
      ],
      "question": null,
      "law_refs": [],
      "precedents": []
    }
  ],
  "meta": {
    "model_name": "claude-opus-5-5",
    "model_version": "claude-opus-5-5",
    "prompt_version": 5
  }
}
```

## 2. 항목 (finding)

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `id` | string | O | 응답 안에서만 고유 (`f1`, `f2` …). 질문이 어느 항목에서 나왔는지 연결할 때 씀 |
| `category` | enum | O | 화면 구역. [코드표](#4-코드표) 참고 |
| `risk_level` | enum | O | `CAUTION`(주의) / `CHECK`(확인) / `GOOD`(양호) |
| `topic` | enum | O | 무엇에 관한 항목인지. 정답셋과 비교할 때 기준이 됨 |
| `title` | string | O | 한 줄 요약. 임차인 눈높이의 쉬운 말 |
| `explanation` | string | O | 쉬운 설명. 법률 용어는 풀어서 |
| `actions` | string[] | O | 임차인이 할 수 있는 행동. 없으면 `[]` |
| `evidence` | Evidence[] | O | 원문 근거. `MISSING`은 관련 조항이 없으면 `[]` |
| `question` | string \| null | O | 집주인에게 물어볼 질문. `CAUTION`·`CHECK`는 **항상 비어 있지 않음**(LLM이 비우면 주제별 기본 질문으로 채움), `GOOD`은 `null` |
| `law_refs` | LawRef[] | O | 관련 법 조항. 없으면 `[]`. 아래 [LawRef](#lawref-법령-근거) 참고 |
| `precedents` | PrecedentRef[] | O | 관련 대법원 판례. 없으면 `[]`. **참고 정보로만** 표시 |

`law_refs`·`precedents`는 prompt_version 5 응답부터 항상 있고 근거가 없으면 `[]`다. 그 전에 저장한 결과에는 두 필드가 아예 없을 수 있으니, 없거나 비어 있으면 근거 영역을 숨긴다.

### Evidence (원문 근거)

`contract_details`의 항목별 근거에도 같은 형태를 씁니다.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `page` | int | O | 1부터. 업로드 순서대로 이어 붙인 페이지 번호 (`/ocr` 응답과 같음) |
| `clause_label` | string \| null | O | 사람이 읽는 위치. `제1조`, `특약 3항` 등. 못 정하면 `null` |
| `text` | string | O | 계약서 원문 문장 (프론트에서 가린 이미지를 읽은 것이라 마스킹된 상태) |
| `bbox` | number[4] \| null | O | `[x1, y1, x2, y2]`, 페이지 크기 대비 0~1 비율. 원본 사진은 분석 후 삭제되므로 화면은 **텍스트 근거 위주**로 보여 주고, bbox는 원본이 있을 때만 씀 |

ai는 LLM이 인용한 문장을 OCR 결과에서 다시 찾아 `text`를 **실제 원문 그대로** 채운다. 모든 페이지에서 정확히 일치하는 문장을 먼저 찾되 숫자 중간에서 시작하거나 끝나는 일치는 버린다. 없으면 비슷한 한 줄을 쓰는데, 인용문의 숫자와 단위(만·천·원·년·월·일 등)가 그 줄에 모두 있을 때만 인정한다 ("5만원" 인용에 "15만원"·"5천원" 줄은 안 붙음). 글자가 비슷해도 뜻이 다르면 근거가 아니다: 숫자 사이의 점은 지우지 않아 "1.5만원"≠"15만원", "2027.1.12"≠"2027.11.2"이고, 정확히 일치해도 바로 뒤에 부정("하지 않는다", "수 없다")이 이어지면 버리며, 비슷한 줄은 부정 표현(않·없·못·아니·불가)과 당사자(임차인·임대인 등)가 같아야 인정한다. 띄어쓰기·천 단위 쉼표만 다른 인용은 그대로 인정한다. 원문에서 찾지 못한 인용은 버리고, 원문에서 확인된 근거가 없는 항목은 `MISSING`(빠진 내용)만 남긴다. LLM이 처음부터 근거를 비운 `MUST_KNOW`·`DISCUSS` 항목도 결과와 `counts`에서 빠진다. 그래서 화면의 원문 근거는 항상 계약서에 있는 문장이다.

### LawRef (법령 근거)

| 필드 | 타입 | 설명 |
|---|---|---|
| `law_name` | string | `주택임대차보호법` |
| `article` | string | `제6조의3` |
| `title` | string | 조문 제목 (`계약갱신 요구 등`) |
| `text` | string | 조문 본문 (공식 출처 그대로) |
| `effective_date` | string \| null | 조문 시행일 `YYYYMMDD` |
| `url` | string \| null | 국가법령정보센터 조문 링크 |

### PrecedentRef (판례)

| 필드 | 타입 | 설명 |
|---|---|---|
| `case_no` | string | 사건번호 (`2017다48300`) |
| `court` | string | `대법원` |
| `decided_on` | string | 선고일 `YYYYMMDD` |
| `name` | string | 사건명 |
| `summary` | string | 판결요지 (없으면 판시사항) |
| `url` | string | 국가법령정보센터 판례 링크 |

연결 방식 (ai `legal/`)
- 근거 후보는 국가법령정보 공동활용 API에서 확인한 현행 조문·대법원 판례 코퍼스에서만 고른다
- 계약서 내용과 가까운 후보 + 주제별 기본 조문을 LLM에 주고, LLM은 지적마다 후보 id만 고른다. 서버가 후보 밖 id는 버린다
- 관련이 분명하지 않으면 비워 둔다. 조문·판례로 결론을 내리지 않는다

## 3. 요약·개수·질문

- `summary`: 결과 화면 맨 위 요약. → `contract_reviews.summary`
  - `summary`는 LLM이 쓰지 않고 서버가 만듭니다. 검증된 계약 조건(`contract`, 즉 /extract 응답의 null 아닌 금액·기간)과 최종 `findings`의 개수·주의 주제만 씁니다. 그래서 findings에서 빠진 주장(예: 근거 없는 "월세 50만 원")은 요약에도 나오지 않습니다. `contract`를 안 넣으면 조건 문장 없이 findings만으로 만듭니다
- `counts`: `risk_level`별 개수. 홈 목록의 "주의 N · 확인 N" 표시용. → `contract_reviews`에 컬럼으로 둘지 backend와 결정
- 질문 목록: `findings[].question`이 있는 항목마다 `contract_questions` 한 행으로 저장

| `contract_questions` 컬럼 | 값 |
|---|---|
| `field` | 해당 항목의 `topic` |
| `question_text` | `question` |
| `evidence` | `evidence[0].text` (없으면 NULL) |
| `display_order` | `risk_level` 순(CAUTION → CHECK), 같으면 `findings` 순서 |
| `source` (테이블 생성 시 추가) | `AI`. 사용자가 직접 추가한 질문은 `USER` |

## 4. 코드표

### `category` (화면 구역)

| 코드 | 화면 이름 | 언제 |
|---|---|---|
| `MUST_KNOW` | 꼭 알아야 할 점 | 임차인이 부담하거나 제한받는 조건, 계약의 핵심 조건 |
| `DISCUSS` | 집주인과 상의할 점 | 계약 전에 조정하거나 확인하면 좋은 조건 |
| `MISSING` | 계약서에 빠진 내용 | 있어야 할 내용이 없거나 "별도 협의"처럼 비어 있음 |

### `risk_level`

| 코드 | 화면 | 의미 |
|---|---|---|
| `CAUTION` | 주의 | 임차인에게 불리할 수 있어 계약 전에 꼭 확인해야 함 |
| `CHECK` | 확인 | 문제는 아니지만 미리 확인하면 좋음 |
| `GOOD` | 양호 | 일반적인 조건. 안심 요소로 보여 줌 |

### `topic` (항목 주제)

| 코드 | 주제 |
|---|---|
| `DEPOSIT` | 보증금 금액·지급 일정·반환 |
| `DEPOSIT_DEDUCTION` | 보증금에서 공제하는 비용 (청소비 등) |
| `RENT` | 월세 금액·지급일·연체 |
| `MAINTENANCE_FEE` | 관리비 금액·포함 항목·산정 방식 |
| `LEASE_TERM` | 계약 기간·갱신 |
| `EARLY_TERMINATION` | 중도 해지·퇴실 |
| `RESTORATION` | 원상복구 범위·비용 |
| `REPAIR` | 수리·하자 책임 |
| `BROKERAGE_FEE` | 중개수수료 |
| `USE_RESTRICTION` | 용도 변경·전대·반려동물·흡연 등 생활 제한 |
| `PROPERTY_RIGHTS` | 등기·근저당·선순위 권리 |
| `LANDLORD_IDENTITY` | 임대인 본인·대리인 확인 |
| `MOVE_IN_REGISTRATION` | 전입신고·확정일자 |
| `OTHER` | 그 밖의 특약 |

`topic`을 추가·변경할 때는 이 문서를 먼저 고치는 PR을 올립니다 (정답셋과 비교 기준이 바뀌기 때문).

## 5. 조건 정리 (`/extract`)

계약 요약(보증금·월세·관리비·기간)과 특약을 뽑습니다. **필드 이름은 ERD `contract_details` 컬럼과 같습니다.** 판독하지 못한 항목은 `null`, 금액은 원 단위 정수, 날짜는 `YYYY-MM-DD`.

**값과 근거 일치**: 금액(`deposit_amount`, `monthly_rent_amount`, `maintenance_fee_amount`, `deposit_schedule[].amount`), 날짜(`*_date`, `deposit_schedule[].due_date`), 지급일(`rent_payment_day`)은 **같은 항목의 원문 근거에 그 값이 적혀 있을 때만** 값이 오고, 확인할 수 없으면 `null`입니다 (예: 원문 "월세 5만원"인데 LLM이 500000을 내면 `null`). 값을 뒷받침하지 못한 근거는 `evidence`에서 빠집니다. 그래서 Spring에 저장되는 금액·날짜는 항상 `field_evidence`의 원문 문장으로 확인할 수 있습니다. "인도일로부터"로 적힌 시작일은 인도일 근거로 확인합니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `lease_type` | enum \| null | `MONTHLY_RENT` 월세 / `JEONSE` 전세 / `OTHER` |
| `contract_kind` | enum \| null | `NEW` 신규 / `RENEWAL` 갱신 / `OTHER` |
| `property_type` | enum \| null | `ONE_ROOM` / `OFFICETEL` / `APARTMENT` / `VILLA` / `HOUSE` / `OTHER` |
| `property_address_masked` | string \| null | 소재지 (가려진 그대로) |
| `deposit_amount` | int \| null | 보증금 |
| `deposit_schedule` | object[] | `{ kind: CONTRACT/INTERIM/BALANCE/OTHER, amount, due_date }` 계약금·중도금·잔금 |
| `monthly_rent_amount` | int \| null | 월세 |
| `rent_payment_day` | int \| null | 매월 지급일 (1~31) |
| `maintenance_fee_amount` | int \| null | 정액 관리비 |
| `maintenance_fee_details` | object \| null | `{ included_items[], excluded_items[], calculation, note }` |
| `contract_signed_date`, `handover_date`, `lease_start_date`, `lease_end_date` | date \| null | 계약일, 인도일, 시작일, 종료일 |
| `special_terms` | object[] | `{ label: "특약 2항", text, evidence: Evidence }` 특약 항목별. **OCR 원문에서 확인된 특약만** 담으므로 `text`는 원문 그대로이고 `evidence`가 항상 있음 |
| `evidence` | object[] | 항목별 원문 근거. Evidence에 `field`(위 필드 이름)가 붙은 형태 |
| `meta` | object | `{ model_name, model_version, prompt_version, extraction_version }` |

아래는 가상 계약서로 실제 호출한 응답입니다 (`special_terms`, `evidence`만 일부 생략). **모든 키는 항상 들어 있고**, 값이 없으면 `null`이나 `[]`입니다. 이 응답을 그대로 `/review`의 `contract`에 넣으면 됩니다. 키를 빼고 보내면 `422`가 납니다.

```json
{
  "lease_type": "MONTHLY_RENT",
  "contract_kind": null,
  "property_type": "ONE_ROOM",
  "property_address_masked": "부산광역시 금정구 가상로 123,101동 202호",
  "deposit_amount": 5000000,
  "deposit_schedule": [],
  "monthly_rent_amount": 450000,
  "rent_payment_day": 25,
  "maintenance_fee_amount": 50000,
  "maintenance_fee_details": {
    "included_items": [],
    "excluded_items": [],
    "calculation": "정액",
    "note": "포함 항목:별도 협의"
  },
  "contract_signed_date": "2026-12-01",
  "handover_date": "2027-01-01",
  "lease_start_date": "2027-01-01",
  "lease_end_date": "2028-12-31",
  "special_terms": [
    {
      "label": "특약 2항",
      "text": "2.퇴실 시 청소비 15만원은 보증금에서 공제한다",
      "evidence": {
        "page": 2,
        "clause_label": "특약 2항",
        "text": "2.퇴실 시 청소비 15만원은 보증금에서 공제한다",
        "bbox": [0.099, 0.202, 0.448, 0.213]
      }
    }
  ],
  "evidence": [
    {
      "field": "deposit_amount",
      "page": 1,
      "clause_label": "제1조",
      "text": "제1조(보증금과 차임)보증금 금 오백만원정(W5,000,000)",
      "bbox": [0.097, 0.296, 0.537, 0.312]
    },
    {
      "field": "lease_end_date",
      "page": 1,
      "clause_label": "제2조",
      "text": "임대차 기간은 인도일로부터 2028년 12월 31일까지(24개월)로 한다.",
      "bbox": [0.102, 0.415, 0.592, 0.428]
    }
  ],
  "meta": {
    "model_name": "claude-opus-5-5",
    "model_version": "claude-opus-5-5",
    "prompt_version": 2,
    "extraction_version": 2
  }
}
```

## 6. backend 저장 매핑 (Spring)

**호출 순서**: `/ocr` → `/extract` → `/review`. 각 응답을 받을 때마다 저장하고 `contracts.processing_status`를 바꿉니다. `/extract` 응답을 `/review`의 `contract`에 그대로 넣으면 검토가 더 정확해집니다. 셋을 합치면 가상 계약서 2쪽 기준 **약 1분 30초**(OCR 20초 + 조건 정리 17초 + 검토 55초)라 비동기로 호출해야 합니다.

**JSON 이름**: ai 응답은 `snake_case`입니다. ai 호출용 DTO에만 `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)`를 붙이면 프론트용 API(camelCase)는 그대로 둘 수 있습니다.

backend V2 마이그레이션 기준입니다. **ai 값**은 응답을 그대로 저장하고, **Spring이 채우는 값**은 ai가 모르는 DB·파일 정보입니다.

| 저장 위치 | ai 값 (그대로 저장) | Spring이 채우는 값 |
|---|---|---|
| `ocr_results.masked_text` | `/ocr` `pages[].text`를 `\n\n`으로 이은 것 | — |
| `ocr_results.pages` (JSONB) | `/ocr` `pages` 배열 그대로 (`page`, `width`, `height`, `text`, `lines`, `avg_confidence`, `needs_retake`) | 페이지마다 원본 파일 정보 (`contract_file_id`, `upload_order`). ai는 파일을 받은 순서대로 페이지를 이어 번호를 매기므로, 파일별 쪽수로 매핑한다 (ai #2에서 `file_order`를 응답에 넣을 예정) |
| `ocr_results.retake_pages` (JSONB) | `/ocr` `retake_pages` (페이지 번호 배열) | 비어 있지 않으면 `ocr_results`·`contracts`의 `processing_status = RETAKE_REQUIRED`. 다시 찍은 OCR은 새 행에 `parent_ocr_result_id`로 연결 |
| `ocr_results.ocr_engine`, `engine_version` | (ai #2에서 응답에 추가 예정) | 그 전까지 `PaddleOCR`, `3.7.0` |
| `contract_details`의 조건 컬럼 | `/extract`의 같은 이름 필드 (`deposit_schedule`, `maintenance_fee_details`, `special_terms`는 JSONB) | `contract_id`, `ocr_result_id`, `revision_no`, `extraction_status` |
| `contract_details.field_evidence` (JSONB) | `/extract` `evidence` 배열 그대로 | — |
| `contract_details.extraction_version` | `/extract` `meta.extraction_version` | — |
| `contract_reviews.summary` | `/review` `summary` | — |
| `contract_reviews.findings` (JSONB 배열) | `/review` `findings` 배열 그대로 | — |
| `contract_reviews.model_name` · `model_version` · `prompt_version` | `/review` `meta`의 같은 이름 값 | `contract_detail_id`, `revision_no`, `result_status`, `started_at`, `completed_at` |
| 주의·확인 개수 | `/review` `counts` | V2에 컬럼 없음. 목록 API에서 쓰려면 컬럼을 추가하거나 `findings`에서 계산 |
| `contract_questions` (테이블 미생성) | `/review` `findings[].question` | `source = AI`, `display_order` ([3장](#3-요약개수질문)) |

`ocr_results.pages`에 Spring이 키(`contract_file_id` 등)를 덧붙인 채로 `/extract`·`/review`에 넘겨도 됩니다. ai는 모르는 키를 무시합니다.

`/extract`의 `meta.model_name`·`model_version`·`prompt_version`은 `contract_details`에 저장할 컬럼이 없습니다. 추출 결과를 모델별로 비교할 일이 생기면 컬럼 추가를 논의합니다.

**오류·제한 시간·재시도**

| 상황 | ai 응답 | backend 처리 (제안) |
|---|---|---|
| LLM 시간 초과 | `504` | 재시도 1회 |
| 그 밖의 LLM 실패 (요금 한도, 일시 장애 등) | `502` | 재시도 1회 |
| S3 파일 읽기 실패 | `502` | 재시도 1회 |
| 입력 형식 오류 | `422` | 재시도하지 않음 (요청 수정) |

- ai는 **재시도하지 않습니다**(SDK 재시도 0회). 재시도는 backend가 맡아서 시도 횟수가 곱으로 늘어나지 않게 합니다.
- ai의 단계별 LLM 제한 시간: `/extract` 90초, `/review` 180초 (가상 계약서 2쪽 실측 17초·55초의 약 3~5배). backend의 HTTP 읽기 타임아웃은 이보다 길게(예: 120초·210초) 잡아야 ai의 `504`를 받을 수 있습니다.
- 재시도까지 실패하면 `processing_status = FAILED`, `error_code`에 기록하고 이전 공개 결과는 그대로 둡니다.

## 7. 정답셋 (`expert_answers.answer_items`)

자문단 답변은 **같은 finding 형태**로 입력합니다. 다른 점만 적습니다.

| 필드 | 정답셋에서는 |
|---|---|
| `id` | `e1`, `e2` … |
| `evidence` | `page`와 `clause_label`, `text`만 있으면 됨. `bbox`는 `null` |
| `question`, `actions` | 선택. 있으면 질문·행동 품질 비교에 씀 |
| `title`, `explanation` | 자문자 표현 그대로. 비교에는 쓰지 않고 참고용 |
| `note` (추가) | 자문자 메모. 판단 근거, 관행 설명 등 |

입력은 자문단이 스프레드시트에 `topic / risk_level / 조항 / 원문 / 설명`을 쓰면 운영자(연구 담당)가 이 형태로 옮기는 방식을 생각하고 있습니다.

## 8. 일치율 계산 (초안)

연구 목표(전문가 검토 대체율 50~80%)를 재는 기준입니다. 숫자는 `evaluation_results.score`, 항목별 결과는 `evaluation_details`에 저장합니다.

1. **짝 맞추기**: 정답 항목과 AI 항목은 `topic`이 같고 근거 조항이 같으면 짝으로 봅니다 (`clause_label`이 같거나 `text`가 겹침). `MISSING`은 `topic`만 같으면 짝으로 봅니다.
2. **지표**
   - **찾아낸 비율 (재현율)**: 정답 항목 중 AI가 짝을 찾은 비율 ← 대체율의 기본값
   - **위험도 일치율**: 짝지어진 항목 중 `risk_level`이 같은 비율
   - **과잉 지적 비율**: AI 항목 중 정답에 없는 비율 (`GOOD` 제외)
3. 위험도는 `CAUTION`과 `GOOD`을 바꿔 말한 경우를 가장 큰 오류로 봅니다.

이 기준은 ai 레포에서 오프라인으로 먼저 돌려 보고, 숫자가 안정되면 `evaluation_results`에 기록합니다.

## 9. 정할 것

- [x] `ocr_results.pages`·`retake_pages`, `contract_details.field_evidence` (backend V2 반영)
- [ ] `counts`를 `contract_reviews` 컬럼으로 둘지, `findings`에서 계산할지 (backend)
- [ ] `contract_questions` 테이블과 `source` 컬럼 (backend)
- [ ] `topic` 목록이 자문단이 보는 관점과 맞는지 (자문단 1차 검토)
- [ ] 결과 화면에서 `GOOD` 항목을 어디에, 몇 개까지 보여 줄지 (frontend)
- [ ] 일치율 짝 맞추기 기준과 대체율 목표에 쓸 지표 (연구)
