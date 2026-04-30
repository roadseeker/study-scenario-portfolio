# Week 3 - 국내 분석, AI, RAG 시나리오

## 목적

이 문서는 Scenario Pipeline Portfolio Build의 3주차 학습 가이드다. 목표는 구조화된 수요 예측 시나리오에서 더 나아가 국내 비즈니스 분석과 텍스트 기반 AI workflow까지 확장하는 것이다.

- 서울시 상권분석서비스 데이터
- AI Hub 상품 리뷰 데이터

Week 3는 구조화된 비즈니스 데이터와 비정형 고객의 소리 데이터를 모두 다룰 수 있음을 보여줘야 한다. 최종 산출물은 입지 의사결정, 매출 개선, VOC 우선순위화, 검색형 Q&A 업무 활용을 지원해야 한다.

## 이번 주 고객 문제

### 상권 매출/유동인구 분석

리테일, 프랜차이즈, 지역 사업 고객사는 어떤 상권이 매력적인지, 왜 그런지 알고 싶어 한다. 산출물은 입지 전략, 매출 계획, 시장 우선순위 결정을 지원해야 한다.

### 상품 리뷰/VOC 감성 분석 + RAG

소비재 또는 이커머스 고객사는 고객 불만, 감성 요인, 반복 이슈를 파악하고 싶어 한다. 산출물은 제품 개선, 고객센터 우선순위화, 검색 가능한 VOC 지식화에 활용되어야 한다.

## 대상 데이터셋과 시나리오

| 시나리오 | 데이터셋 | 비즈니스 산출물 |
|----------|----------|----------------|
| 국내 2 | 서울시 상권분석서비스 데이터 | commercial district mart, 매출 영향 분석 리포트, 입지 추천 시나리오 |
| 국내 3 | AI Hub 상품 리뷰 데이터 | sentiment result table, VOC issue summary, RAG Q&A demo |

## 학습 목표

- 여러 공개 테이블을 join key 기준으로 결합한다.
- 상권, 업종, 월, 매출, 유동인구 같은 비즈니스 dimension을 검증한다.
- 매출 분석과 입지 추천을 위한 Gold mart를 설계한다.
- 회귀, 군집화, ranking 방식으로 비즈니스 해석을 만든다.
- 리뷰 텍스트를 정제하고 감성/이슈 분석 구조로 변환한다.
- source document, chunk, embedding, vector collection, retrieval metadata, answer를 구분해 RAG workflow를 설계한다.
- 고객 의사결정과 구현 한계를 함께 설명하는 리포트를 작성한다.

## 산출물 목록

- `projects/seoul-commercial-district/README.md`
- `projects/seoul-commercial-district/docs/revenue_driver_report.md`
- `projects/seoul-commercial-district/docs/location_recommendation_scenario.md`
- `projects/voc-sentiment-rag/README.md`
- `projects/voc-sentiment-rag/docs/sentiment_analysis_report.md`
- `projects/voc-sentiment-rag/docs/rag_qa_demo_notes.md`

위 경로는 구현을 시작할 때 생성한다. 이 가이드는 학습과 산출물 작성 기준을 정의한다.

## End-to-End 실습 원칙

Week 3는 `study-data-pipeline`에서 학습한 데이터 수집, 정제, 적재 역량과 `study-ml-pipeline`에서 학습한 AI/ML 역량을 결합한다. 구조화된 상권 데이터는 매출 영향 분석과 입지 추천으로, 비정형 리뷰 데이터는 감성 분석과 RAG 기반 VOC Q&A로 확장한다.

```text
데이터 원천 수집
-> raw/Bronze 적재
-> Silver 정제와 표준화
-> Gold mart 또는 review corpus 생성
-> 분석/AI feature dataset 생성
-> regression, clustering, sentiment, retrieval workflow 수행
-> analysis output table 생성
-> stakeholder report 작성
-> consulting proposal 문구 작성
```

`study-data-pipeline`에서 재사용하는 역량은 source profiling, multi-table join validation, schema validation, text cleaning, Bronze/Silver/Gold modeling이다. `study-ml-pipeline`에서 재사용하는 역량은 feature engineering, baseline model selection, leakage control, metric reporting, model output 저장, embedding/retrieval workflow 설계다.

## 공통 구현 구조

Week 3 구현을 시작할 때는 아래 구조를 기준으로 생성한다. 원천 데이터, embedding index, 중간 산출물은 기본적으로 Git에 커밋하지 않고, README와 report에는 입수 방법, 재현 명령, 품질 한계, 분석 결과 해석을 남긴다.

```text
projects/
  seoul-commercial-district/
    README.md
    data/
      raw/
      bronze/
      silver/
      gold/
      features/
      outputs/
    scripts/
      ingest_raw.py
      build_bronze.py
      build_silver.py
      build_gold.py
      build_features.py
      analyze_revenue_drivers.py
      build_location_recommendations.py
      generate_report_inputs.py
    verify/
      verify_raw_profile.py
      verify_join_coverage.py
      verify_commercial_district_mart.py
      verify_analysis_outputs.py
    docs/
      revenue_driver_report.md
      location_recommendation_scenario.md
  voc-sentiment-rag/
    README.md
    data/
      raw/
      bronze/
      silver/
      gold/
      features/
      outputs/
    scripts/
      ingest_raw.py
      build_bronze.py
      build_silver_reviews.py
      build_sentiment_features.py
      run_sentiment_baseline.py
      summarize_voc_issues.py
      build_rag_corpus.py
      draft_rag_qa_demo.py
    verify/
      verify_raw_profile.py
      verify_text_quality.py
      verify_sentiment_outputs.py
      verify_rag_traceability.py
    docs/
      sentiment_analysis_report.md
      rag_qa_demo_notes.md
```

## Day 1 - Seoul Commercial 데이터 수집, Join 검증, Gold Mart 구현

### 수행 내용

- 서울시 상권분석서비스 테이블과 메타데이터의 입수 경로를 README에 기록한다.
- raw file을 ignored path에 저장하고 테이블별 row count, 기간, key coverage를 profile한다.
- Bronze layer는 원천 테이블별 컬럼과 load metadata를 보존하도록 만든다.
- 상권, 업종, 월, 매출, 유동인구 데이터의 join key를 식별하고 Silver layer에서 표준화한다.
- 품질 체크를 구현한다.
  - 상권 identifier 누락
  - 업종명 불일치
  - district-month 중복
  - 매출 또는 유동인구 누락
  - join coverage gap
- `commercial_district_mart` Gold mart를 생성한다.

### 구현 파일

- `projects/seoul-commercial-district/scripts/ingest_raw.py`
- `projects/seoul-commercial-district/scripts/build_bronze.py`
- `projects/seoul-commercial-district/scripts/build_silver.py`
- `projects/seoul-commercial-district/scripts/build_gold.py`
- `projects/seoul-commercial-district/verify/verify_raw_profile.py`
- `projects/seoul-commercial-district/verify/verify_join_coverage.py`
- `projects/seoul-commercial-district/verify/verify_commercial_district_mart.py`

### 처리 흐름

1. 매출, 유동인구, 상권, 업종 관련 raw table의 출처, 기간, 갱신 주기를 README에 기록한다.
2. `ingest_raw.py`로 raw file 존재 여부, schema, sample row를 확인한다.
3. `build_bronze.py`로 원천 테이블을 보존하고 load metadata를 추가한다.
4. `build_silver.py`로 district_id, business_category, 기준월, revenue, foot_traffic을 표준화한다.
5. `build_gold.py`로 district-month-category grain의 `commercial_district_mart`를 만든다.
6. verify script로 join coverage, key uniqueness, null revenue, null traffic, duplicate grain을 검증한다.

### 검증 방법

- Bronze row count가 raw row count와 일치하는지 확인한다.
- Silver join key가 표준 형식으로 변환되었는지 확인한다.
- `commercial_district_mart`의 district-month-category key가 중복되지 않는지 확인한다.
- join coverage gap이 report에 설명 가능한 수준으로 기록되어 있는지 확인한다.

### 완료 기준

- 원천 테이블과 join key가 문서화되어 있다.
- 데이터 품질 리스크가 비즈니스 영향과 함께 정리되어 있다.
- `commercial_district_mart`가 Day 2 revenue driver analysis의 입력으로 사용할 수 있게 생성되어 있다.
- 리테일 또는 프랜차이즈 고객 관점의 의사결정 맥락이 작성되어 있다.

## Day 2 - Revenue Driver Feature, Segment Output, Report 구현

### 수행 내용

- Day 1의 `commercial_district_mart`를 입력으로 revenue driver feature dataset을 만든다.
- 분석 질문을 정의하고 계산 가능한 output으로 변환한다.
  - 유동인구 대비 매출이 강한 상권은 어디인가?
  - 업종별로 성과가 좋은 상권은 어디인가?
  - 과소 진입 또는 포화로 보이는 상권은 어디인가?
- baseline 분석 방법을 선택하고 구현한다.
  - correlation/ranking
  - regression
  - clustering
  - scorecard-based recommendation
- `district_segment` 또는 `revenue_driver_score` output table을 생성한다.
- `revenue_driver_report.md`에 매출 영향 요인, segment, 한계, 액션을 작성한다.

### 구현 파일

- `projects/seoul-commercial-district/scripts/build_features.py`
- `projects/seoul-commercial-district/scripts/analyze_revenue_drivers.py`
- `projects/seoul-commercial-district/scripts/generate_report_inputs.py`
- `projects/seoul-commercial-district/verify/verify_analysis_outputs.py`
- `projects/seoul-commercial-district/docs/revenue_driver_report.md`

### 처리 흐름

1. district-month-category grain에서 traffic, revenue, category mix, trend feature를 만든다.
2. leakage를 막기 위해 분석 기준월 이후의 매출을 feature에 사용하지 않는다.
3. ranking, regression, clustering 중 portfolio baseline에 적합한 방식을 선택한다.
4. output table에 district_id, category, analysis_month, score, segment, driver_summary, recommended_action을 저장한다.
5. segment별 상권 수, 평균 매출, 유동인구 대비 매출 효율을 report input으로 만든다.
6. report에 입지 전략, 매출 개선, 상권 우선순위 관점의 해석을 작성한다.

### 검증 방법

- output table의 district_id와 category가 `commercial_district_mart`와 연결되는지 확인한다.
- score와 segment가 null 없이 생성되는지 확인한다.
- 분석 기준월 이후 데이터가 feature에 섞이지 않았는지 확인한다.
- report 문장이 실제 score, segment, driver_summary를 근거로 작성되었는지 확인한다.

### 완료 기준

- revenue driver feature 목록이 문서화되어 있다.
- 분석 방법이 선택되고 이유가 설명되어 있다.
- district scoring 또는 segment output table이 생성되어 있다.
- 리포트 해석에 비즈니스 액션과 caveat가 포함되어 있다.

## Day 3 - Location Recommendation Output과 Consulting Proposal 구현

### 수행 내용

- Day 2의 revenue driver output을 입력으로 입지 추천 의사결정 프레임을 정의한다.
- 상권/업종별 `location_recommendation` output table을 생성한다.
- dashboard 또는 static report section을 설계한다.
  - 시장 매력도
  - 경쟁/포화 proxy
  - 유동인구 추세
  - 매출 잠재력
  - 추천 액션
- 이해관계자용 입지 추천 시나리오와 consulting proposal 문구를 작성한다.

### 구현 파일

- `projects/seoul-commercial-district/scripts/build_location_recommendations.py`
- `projects/seoul-commercial-district/scripts/generate_report_inputs.py`
- `projects/seoul-commercial-district/verify/verify_analysis_outputs.py`
- `projects/seoul-commercial-district/docs/location_recommendation_scenario.md`

### 처리 흐름

1. 고객 유형을 프랜차이즈, 지역 리테일, 신규 매장 후보 검토 중 하나로 가정한다.
2. market attractiveness, traffic trend, revenue efficiency, saturation proxy를 결합해 추천 점수를 만든다.
3. `location_recommendation` table에 district_id, category, rank, recommendation_type, evidence, risk_note, next_action을 저장한다.
4. 추천 결과의 top/bottom segment와 제외 기준을 report input으로 만든다.
5. `location_recommendation_scenario.md`에 고객 의사결정 상황, 추천 결과, 한계, 다음 분석 단계를 작성한다.
6. proposal 문구에는 데이터 결합, 매출 영향 분석, 입지 우선순위화, 운영 적용 방식을 연결한다.

### 검증 방법

- recommendation output의 district_id, category가 Day 2 output과 join되는지 확인한다.
- rank가 고객 유형과 category 안에서 중복되지 않는지 확인한다.
- evidence와 risk_note가 비어 있지 않은지 확인한다.
- scenario memo가 실제 output table의 rank, evidence, risk_note를 근거로 작성되었는지 확인한다.

### 완료 기준

- location recommendation output table이 생성되어 있다.
- dashboard 또는 static report 구성이 설명되어 있다.
- 추천 로직이 비즈니스 리뷰가 가능할 만큼 투명하다.
- 시나리오 메모가 고객사의 실제 활용 방식을 설명한다.

## Day 4 - VOC 데이터 수집, Text Cleaning, Sentiment Output 구현

### 수행 내용

- AI Hub 상품 리뷰 데이터 구조, 접근 가정, 사용 제한을 README에 기록한다.
- raw review data를 ignored path에 저장하고 product, category, rating, timestamp, text coverage를 profile한다.
- Bronze layer는 원천 리뷰와 metadata를 보존하도록 만든다.
- 텍스트 정제와 표준화 규칙을 구현한다.
- product, category, review, rating, timestamp 기준 Silver review data를 생성한다.
- 감성 label 또는 baseline sentiment scoring workflow를 수행한다.
- issue keyword 또는 topic 후보를 추출한다.
- `sentiment_result` output table과 `voc_issue_summary` table을 생성한다.

### 구현 파일

- `projects/voc-sentiment-rag/scripts/ingest_raw.py`
- `projects/voc-sentiment-rag/scripts/build_bronze.py`
- `projects/voc-sentiment-rag/scripts/build_silver_reviews.py`
- `projects/voc-sentiment-rag/scripts/build_sentiment_features.py`
- `projects/voc-sentiment-rag/scripts/run_sentiment_baseline.py`
- `projects/voc-sentiment-rag/scripts/summarize_voc_issues.py`
- `projects/voc-sentiment-rag/verify/verify_raw_profile.py`
- `projects/voc-sentiment-rag/verify/verify_text_quality.py`
- `projects/voc-sentiment-rag/verify/verify_sentiment_outputs.py`
- `projects/voc-sentiment-rag/docs/sentiment_analysis_report.md`

### 처리 흐름

1. raw review file의 출처, 데이터 범위, 접근 가정, 개인정보/저작권 주의점을 README에 기록한다.
2. `build_bronze.py`로 원천 리뷰와 product metadata를 보존한다.
3. `build_silver_reviews.py`로 HTML, 불필요 공백, 깨진 문자, 중복 리뷰, 누락 rating을 정제한다.
4. `build_sentiment_features.py`로 text length, rating-derived signal, category, keyword feature를 만든다.
5. `run_sentiment_baseline.py`로 baseline sentiment score 또는 label을 생성한다.
6. `summarize_voc_issues.py`로 issue category, representative phrase, severity, affected_product_count를 만든다.
7. `sentiment_analysis_report.md`에 제품, CS, 경영 액션 관점의 해석과 한계를 작성한다.

### 검증 방법

- Silver review의 review_id가 중복되지 않는지 확인한다.
- 정제 후 텍스트가 비어 있거나 지나치게 짧은 리뷰의 비율을 확인한다.
- `sentiment_result`의 review_id가 Silver review와 연결되는지 확인한다.
- `voc_issue_summary`가 sentiment result와 category/product dimension을 근거로 생성되었는지 확인한다.
- report가 실제 issue category, severity, sentiment distribution을 근거로 작성되었는지 확인한다.

### 완료 기준

- 데이터셋 사용 가정이 문서화되어 있다.
- 텍스트 정제 규칙이 구현되어 있다.
- `sentiment_result`와 `voc_issue_summary` output table이 생성되어 있다.
- VOC issue category가 제품/CS action과 연결되어 있다.
- 감성 분석 리포트 구조에 운영 활용 사례가 포함되어 있다.

## Day 5 - RAG Corpus, Q&A Demo, VOC Consulting Proposal 구현

### 수행 내용

- Day 4의 Silver review, sentiment result, issue summary, report를 입력으로 RAG source document를 정의한다.
  - 리뷰 샘플
  - VOC issue summary
  - sentiment analysis report
  - 응대 또는 escalation guide
- chunking과 metadata 전략을 구현한다.
- embedding과 vector collection 설계를 문서화하고, demo 수준의 retrieval workflow를 만든다.
- 예시 질문과 기대 답변 동작을 정리한다.
- 답변 품질 검토와 feedback capture 방식을 문서화한다.
- VOC consulting proposal 문구를 작성해 제품 개선, CS 우선순위, 경영 리포팅 활용을 연결한다.

### 구현 파일

- `projects/voc-sentiment-rag/scripts/build_rag_corpus.py`
- `projects/voc-sentiment-rag/scripts/draft_rag_qa_demo.py`
- `projects/voc-sentiment-rag/verify/verify_rag_traceability.py`
- `projects/voc-sentiment-rag/docs/rag_qa_demo_notes.md`

### 처리 흐름

1. RAG source를 review snippets, issue summary, sentiment report, escalation guide로 구분한다.
2. `build_rag_corpus.py`로 source_id, chunk_id, text, source_type, product_id, category, issue_category, sentiment_label metadata를 만든다.
3. embedding/vector collection은 로컬 demo 기준으로 설계하되, 실제 vector DB 도입 전제와 한계를 문서화한다.
4. `draft_rag_qa_demo.py`로 예시 질문, retrieval result, answer draft, cited source_id를 저장한다.
5. demo 질문은 제품 불만, 반복 이슈, CS escalation, 경영 요약 질문을 포함한다.
6. `rag_qa_demo_notes.md`에 traceability, hallucination risk, review process, feedback capture, proposal reuse angle을 작성한다.

### 검증 방법

- 모든 chunk가 source_id와 source_type을 가지고 원문 또는 summary로 추적되는지 확인한다.
- retrieval result가 sentiment result 또는 issue summary의 product/category/issue metadata와 연결되는지 확인한다.
- answer draft가 cited source_id 없이 생성되지 않도록 demo 기준을 정의한다.
- RAG notes가 실제 source, chunk, retrieval, answer 구조를 근거로 작성되었는지 확인한다.

### 완료 기준

- source, chunk, embedding, vector collection, retrieval, answer의 책임이 문서화되어 있다.
- RAG Q&A demo 질문 목록이 있다.
- RAG 한계와 review process가 설명되어 있다.
- VOC 컨설팅 메모가 제품, CS, 경영 액션과 연결되어 있다.

## 최종 정합성 검증

Week 3의 정합성은 구조화 데이터 분석과 비정형 AI workflow가 각각 같은 source, key, output, report, proposal chain을 유지하는지로 판단한다.

| 검증 영역 | 확인 질문 | 기대 상태 |
|-----------|-----------|-----------|
| 데이터 계층 | raw, Bronze, Silver, Gold 또는 corpus의 책임이 분리되어 있는가 | 원천 보존, 정제, 분석 mart, AI input이 구분된다 |
| join coverage | 상권 분석의 key coverage gap이 명시되어 있는가 | join 실패와 누락이 report에서 설명된다 |
| output grounding | revenue, recommendation, sentiment, RAG output이 upstream data와 join되는가 | district_id, category, review_id, source_id로 추적 가능하다 |
| leakage control | 분석 기준월 또는 review 기준 이후 정보가 feature에 섞이지 않았는가 | 기준일과 feature window가 문서화되어 있다 |
| text fidelity | 텍스트 정제가 고객 표현의 의미를 훼손하지 않는가 | 삭제/변환 규칙과 예외가 기록되어 있다 |
| RAG traceability | 답변이 source chunk와 metadata를 근거로 하는가 | cited source_id와 retrieval metadata가 남는다 |
| report grounding | stakeholder report가 실제 output table을 근거로 하는가 | score, segment, issue, citation이 문장과 연결된다 |
| proposal reuse | consulting proposal이 고객 문제, 산출물, 운영 의사결정을 연결하는가 | 리테일, 제품, CS 고객에게 재사용 가능한 형태다 |

## 검증 체크리스트

- join key와 coverage가 명시적으로 검증되어 있다.
- 비즈니스 dimension이 표준화되어 있다.
- 분석 방법이 비기술 이해관계자에게 설명 가능하다.
- 텍스트 처리 규칙이 고객 표현의 의미를 보존한다.
- RAG 설계에 source traceability와 metadata가 포함되어 있다.
- 리포트가 입지, 매출, 제품, CS 의사결정과 연결되어 있다.

## 컨설팅 해석 메모

Week 3는 포트폴리오의 폭을 보여줘야 한다. 구조화된 상권 데이터는 시장 의사결정을 지원하고, 비정형 VOC 데이터는 제품과 고객서비스 의사결정을 지원한다. RAG 시나리오는 단순 챗봇이 아니라 운영 지식 workflow로 제시해야 한다.

## 다음 주 연결점

Week 4는 6개 시나리오를 하나의 컨설팅 포트폴리오로 패키징한다. Week 3에서 만든 이해관계자 framing, 리포트 구성, AI/RAG 한계 설명을 재사용한다.
