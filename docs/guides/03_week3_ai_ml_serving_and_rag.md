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

## Day 1 - 서울 상권 데이터 모델

### 수행 내용

- 서울시 상권분석서비스 테이블과 메타데이터를 검토한다.
- 상권, 업종, 월, 매출, 유동인구 데이터의 join key를 식별한다.
- Bronze와 Silver 구조를 정의한다.
- 품질 체크를 정의한다.
  - 상권 identifier 누락
  - 업종명 불일치
  - district-month 중복
  - 매출 또는 유동인구 누락
  - join coverage gap
- commercial district Gold mart를 설계한다.

### 완료 기준

- 원천 테이블과 join key가 문서화되어 있다.
- 데이터 품질 리스크가 비즈니스 영향과 함께 정리되어 있다.
- `commercial_district_mart` 스키마가 초안으로 작성되어 있다.
- 리테일 또는 프랜차이즈 고객 관점의 의사결정 맥락이 작성되어 있다.

## Day 2 - 매출 영향 요인과 세그먼트

### 수행 내용

- 분석 질문을 정의한다.
  - 유동인구 대비 매출이 강한 상권은 어디인가?
  - 업종별로 성과가 좋은 상권은 어디인가?
  - 과소 진입 또는 포화로 보이는 상권은 어디인가?
- 매출 영향 분석 feature를 정의한다.
- baseline 분석 방법을 선택한다.
  - correlation/ranking
  - regression
  - clustering
  - scorecard-based recommendation
- 분석 또는 모델의 한계를 문서화한다.

### 완료 기준

- revenue driver feature 목록이 문서화되어 있다.
- 분석 방법이 선택되고 이유가 설명되어 있다.
- district scoring 또는 segment output schema가 초안으로 작성되어 있다.
- 리포트 해석에 비즈니스 액션과 caveat가 포함되어 있다.

## Day 3 - 입지 추천 시나리오

### 수행 내용

- 고객사의 입지 추천 의사결정 프레임을 정의한다.
- 상권/업종별 recommendation output 구조를 만든다.
- dashboard 또는 report section을 설계한다.
  - 시장 매력도
  - 경쟁/포화 proxy
  - 유동인구 추세
  - 매출 잠재력
  - 추천 액션
- 이해관계자용 입지 추천 시나리오 메모를 작성한다.

### 완료 기준

- location recommendation output schema가 초안으로 작성되어 있다.
- dashboard 또는 static report 구성이 설명되어 있다.
- 추천 로직이 비즈니스 리뷰가 가능할 만큼 투명하다.
- 시나리오 메모가 고객사의 실제 활용 방식을 설명한다.

## Day 4 - 리뷰 텍스트와 감성 분석 Pipeline

### 수행 내용

- AI Hub 상품 리뷰 데이터 구조와 접근 가정을 검토한다.
- 텍스트 정제와 표준화 규칙을 정의한다.
- product, category, review, rating, timestamp 기준 Silver review data를 설계한다.
- 감성 label 또는 baseline sentiment scoring 방식을 정의한다.
- issue keyword 또는 topic 후보를 추출한다.
- `sentiment_result` 테이블을 설계한다.

### 완료 기준

- 데이터셋 사용 가정이 문서화되어 있다.
- 텍스트 정제 규칙이 정의되어 있다.
- `sentiment_result` 스키마가 초안으로 작성되어 있다.
- VOC issue category가 정의되어 있다.
- 감성 분석 리포트 구조에 운영 활용 사례가 포함되어 있다.

## Day 5 - VOC RAG Q&A Demo

### 수행 내용

- RAG source document를 정의한다.
  - 리뷰 샘플
  - VOC issue summary
  - sentiment analysis report
  - 응대 또는 escalation guide
- chunking과 metadata 전략을 정의한다.
- embedding과 vector collection 설계를 작성한다.
- 예시 질문과 기대 답변 동작을 정리한다.
- 답변 품질 검토와 feedback capture 방식을 문서화한다.

### 완료 기준

- source, chunk, embedding, vector collection, retrieval, answer의 책임이 문서화되어 있다.
- RAG Q&A demo 질문 목록이 있다.
- RAG 한계와 review process가 설명되어 있다.
- VOC 컨설팅 메모가 제품, CS, 경영 액션과 연결되어 있다.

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
