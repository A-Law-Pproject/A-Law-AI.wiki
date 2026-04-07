# A-LAW Risk & Retrieval Evaluation Wiki

## 1. 평가 목적

RAG 평가는 단일 결과의 품질을 확인하는 것이 아니라, 파이프라인 단위로 분리하여 평가한다.

- **Retrieval 평가**: 질문에 필요한 법령, 계약서, 특약 근거가 Top-K 검색 결과 내에 포함되는지 검증한다.
- **Generation 평가**: 검색된 근거를 기반으로 답변이 질문에 적합하게 생성되는지 검증한다.
- **Risk 평가**: 계약서 조항을 위험 / 주의 / 안전으로 정확하게 분류하고, 점수 및 법적 근거의 타당성을 검증한다.
- **운영 평가**: latency, 실패율, context 누락 비율, JSON 파싱 실패율 등 서비스 안정성을 측정한다.

현재 평가는 다음 스크립트를 통해 수행된다.

| 평가 유형 | 스크립트 |
|---|---|
| Retrieval / Risk 평가 | `tests/eval_risk_retrieval.py` |
| Retrieval A/B 비교 | `tests/eval_ab_compare.py` |

---

## 2. Retrieval 평가

### 2.1 입력 데이터

기본 데이터셋: `tests/eval_dataset_ver2.json`

각 질문은 다음 필드를 포함한다.

| 필드 | 설명 |
|---|---|
| `question` | 사용자 질문 |
| `expected_keywords` | 검색 결과에 포함되어야 하는 핵심 키워드 |
| `relevant_law` | 관련 법령 또는 조문 정보 |
| `category`, `difficulty`, `is_colloquial`, `is_trap` | 분석용 메타데이터 |

### 2.2 평가 흐름

```
질문 로드
→ 임베딩 생성 (KURE)
→ Pinecone multi-namespace 검색
→ Top-K 문서 수집
→ 키워드/법령 포함 여부 확인
→ Metric 계산
```

검색 대상 namespace:

- `law_database`
- `law_statutes`
- `contracts`
- `special_clauses_illegal`
- `special_clauses_normal`

### 2.3 Retrieval Metric

| Metric | 정의 | 계산 방식 | 목적 |
|---|---|---|---|
| `hit_rate_at_3` | Top-3 내 관련 문서 존재 비율 | 관련 문서 포함 질문 수 / 전체 질문 수 | 핵심 근거 노출 여부 |
| `hit_rate_at_5` | Top-5 내 관련 문서 존재 비율 | 동일 | recall 성능 |
| `mrr` | 관련 문서 최초 등장 위치 | 1 / 순위 평균 | ranking 품질 |
| `precision_at_3` | Top-3 관련 문서 비율 | 관련 문서 수 / 3 | context 정확도 |
| `avg_docs` | 평균 검색 문서 수 | 평균값 | 검색량 과다/부족 탐지 |
| `avg_latency_ms` | 평균 검색 시간 | 평균값 | 성능 비용 |

**관련 문서 판정 기준:**

- `expected_keywords` 포함 여부
- `relevant_law` 포함 여부

---

## 3. Risk 평가

### 3.1 입력 데이터

기본 데이터셋: `tests/risk_eval_dataset.json`

각 항목 구성:

| 필드 | 설명 |
|---|---|
| `contract_text` | 계약서 본문 |
| `target_clause` | 평가 대상 조항 |
| `expected_risk_level` | 기대 위험 등급 |
| `expected_score_min`, `expected_score_max` | 기대 점수 범위 |
| `expected_keywords` | 기대 키워드 |
| `expected_laws` | 기대 법령 |

### 3.2 평가 흐름

```
계약 조항 입력
→ detect_risk_contract() 실행
→ RAG 검색 (법령 + 조항)
→ LLM JSON 결과 수신
→ 결과 파싱 및 검증
→ Metric 계산
```

출력 구조:

```json
{
  "overall_risk_score": 85,
  "risk_summary": {
    "Risk": 1,
    "Caution": 0,
    "Safety": 0
  },
  "total_clauses": 1,
  "clauses": [
    {
      "text": "조항 원문",
      "risk_level": "위험",
      "category": "보증금 반환",
      "analysis": "판단 이유",
      "related_law": "주택임대차보호법",
      "score": 85
    }
  ]
}
```

### 3.3 Risk Metric

| Metric | 정의 | 계산 방식 | 목적 |
|---|---|---|---|
| `risk_level_accuracy` | 라벨 정확도 | 일치 수 / 전체 | 분류 성능 |
| `score_range_pass_rate` | 점수 범위 적합도 | 범위 내 점수 비율 | 점수 신뢰도 |
| `law_hit_rate` | 법령 포함 비율 | 법령 포함 케이스 비율 | 근거 품질 |
| `rationale_keyword_recall` | 설명 키워드 포함 비율 | 포함 키워드 / 기대 키워드 | 설명 적합성 |
| `empty_result_rate` | 결과 없음 비율 | 빈 결과 수 / 전체 | 안정성 |
| `avg_latency_ms` | 평균 분석 시간 | 평균값 | 비용 |

---

## 4. RAGAS 평가

RAGAS는 LLM 기반 자동 평가 프레임워크로, RAG 품질을 정량화한다.

### 주요 지표

| Metric | 의미 |
|---|---|
| `faithfulness` | 답변이 근거에 의해 뒷받침되는 정도 |
| `response_relevancy` | 질문 의도와의 적합성 |
| `context_precision` | 검색 결과의 정확도 |
| `context_recall` | 필요한 근거 포함 여부 |
| `factual_correctness` | 사실 일치 여부 |
| `semantic_similarity` | 기준 답변과 의미 유사도 |

### 평가 데이터 구조

```json
{
  "user_input": "...",
  "response": "...",
  "retrieved_contexts": ["..."],
  "reference": "..."
}
```

> **특이사항:** Risk 분류 정확도는 RAGAS로 측정하지 않음. 별도 metric 유지 필요.

---

## 5. LangSmith 평가

LangSmith는 RAG 실행 과정과 실험을 추적하는 플랫폼이다.

### 주요 기능

- Trace 기반 디버깅
- Offline dataset 평가
- Online 사용자 데이터 평가
- Pairwise 비교
- Regression 탐지

### 기록 metadata

```json
{
  "variant": "reranker_on",
  "model": "gpt-4o-mini",
  "embedding_model": "KURE-v1",
  "vector_db": "pinecone",
  "collections": ["law_database"],
  "k_per_collection": 3,
  "use_query_expansion": true,
  "use_reranker": true
}
```

---

## 6. A/B Test

### 실험 원칙

- 단일 변수만 변경
- 다중 변수 변경 금지

### 주요 실험 항목

| Test | A | B | 주요 지표 |
|---|---|---|---|
| Reranker | 없음 | 적용 | mrr, precision |
| Multi-query | 단일 쿼리 | 확장 쿼리 | hit_rate |
| HyDE | 기본 embedding | 생성 embedding | mrr |
| Threshold | 단일 기준 | 컬렉션별 | precision |
| Context | 단순 | 구조화 | faithfulness |
| Model | 기존 | 신규 | 전체 |
| Prompt | 기존 | strict JSON | 안정성 |

### 판정 기준

**Retrieval**
- hit_rate 상승
- mrr 상승
- precision 유지
- latency 허용 범위

**Risk**
- accuracy 상승
- score 적합성 증가
- 법령/설명 유지
- empty 감소

**Generation**
- faithfulness 상승
- relevancy 상승
- hallucination 감소

---

## 7. 핵심 지표

### 7.1 필수 지표

| 영역 | 지표 |
|---|---|
| Retrieval | hit_rate, mrr, precision |
| Risk | accuracy, score, law_hit |
| RAGAS | faithfulness, relevancy |
| 운영 | latency, cost, error |
| A/B | delta, win rate |

### 7.2 결과 저장 형식

```json
{
  "experiment_name": "...",
  "retrieval": {},
  "risk": {},
  "ragas": {},
  "ops": {}
}
```

---

## 8. 실행 방법

**Mock 실행**
```bash
python tests/eval_risk_retrieval.py --mode all --mock
```

**Retrieval 평가**
```bash
python tests/eval_risk_retrieval.py --mode retrieval
```

**Risk 평가**
```bash
python tests/eval_risk_retrieval.py --mode risk
```

**A/B Test**
```bash
python tests/eval_ab_compare.py --all
```

---

## 9. 평가 파일 구조

| 파일 | 역할 |
|---|---|
| `eval_ab_compare.py` | Retrieval 비교 |
| `eval_risk_retrieval.py` | 통합 평가 |

---

## 최종 특징

- Retrieval / Risk / Generation / Ops를 분리 평가
- 정량 metric 기반 평가 구조
- RAGAS + LangSmith 연계 가능
- A/B Test 중심 개선 구조
