# Week 4 - 포트폴리오 패키징과 컨설팅 준비도 점검

## 목적

이 문서는 Scenario Pipeline Portfolio Build의 4주차 학습 가이드다. 목표는 6개 시나리오를 GitHub 리뷰, 블로그 작성, 제안서 작성, 고객 데모에 활용 가능한 하나의 컨설팅 포트폴리오로 통합하는 것이다.

Week 4에서는 구현 결과가 컨설팅 증거로 전환되어야 한다. 고객 문제를 이해하고, data-to-AI workflow를 설계하고, 신뢰 가능한 산출물을 만들고, 리스크를 설명하고, 비즈니스 케이스로 발표할 수 있음을 보여줘야 한다.

## 포트폴리오 범위

패키징 대상 6개 시나리오는 다음과 같다.

| 시나리오 | 비즈니스 주제 | 핵심 산출물 |
|----------|---------------|-------------|
| Online Retail | CRM과 고객 유지 | RFM mart, rebuy score, CRM 제안 메모 |
| Instacart Recommendation | 개인화와 장바구니 성장 | recommendation table, 개인화 설계 |
| NYC TLC Demand | 이동 수요와 운영 | zone-hour forecast, 운영 인력 배치 리포트 |
| Korea Post Parcel | 지역 물류 계획 | regional forecast, 리소스 계획 메모 |
| Seoul Commercial District | 입지와 매출 전략 | district mart, 매출 영향 분석 리포트 |
| VOC Sentiment RAG | 고객의 소리와 AI 지식 workflow | sentiment table, issue summary, RAG demo |

## 학습 목표

- 6개 시나리오의 포트폴리오 구조를 표준화한다.
- 각 시나리오를 엔지니어와 비즈니스 이해관계자 모두가 검토할 수 있게 만든다.
- 향후 고객 프로젝트에 재사용할 템플릿을 만든다.
- 모든 기술 산출물을 고객 의사결정과 연결한다.
- 짧은 데모와 긴 데모 내러티브를 준비한다.
- gap, limitation, next improvement를 솔직하게 식별한다.

## 산출물 목록

- `templates/scenario_readme_template.md`
- `templates/data_quality_checklist.md`
- `templates/model_evaluation_report_template.md`
- `templates/consulting_proposal_memo_template.md`
- `docs/reports/portfolio_demo_script.md`
- `docs/reports/scenario_to_proposal_mapping.md`
- `docs/reports/consulting_readiness_review.md`

위 경로는 구현 또는 패키징을 시작할 때 생성한다. 이 가이드는 학습과 산출물 작성 기준을 정의한다.

## Day 1 - Scenario README 표준화

### 수행 내용

- 각 시나리오의 README 또는 README 계획을 검토한다.
- 공통 섹션을 표준화한다.
  - 고객 문제
  - 데이터셋
  - 아키텍처
  - 실행 방법
  - pipeline stage
  - 핵심 output
  - 검증
  - 비즈니스 해석
  - 한계
  - 제안서 재사용 관점
- 각 시나리오가 report, schema, output example로 연결되도록 한다.
- toy project처럼 보이는 표현을 제거하고 고객 문제 해결 언어로 바꾼다.

### 완료 기준

- 재사용 가능한 scenario README template이 초안으로 작성되어 있다.
- 각 시나리오의 README outline이 일관된 구조를 가진다.
- 모든 시나리오에 stakeholder와 decision context가 명확하다.
- 기술 output이 business value와 연결되어 있다.

## Day 2 - 데이터 품질과 아키텍처 템플릿

### 수행 내용

- 공통 데이터 품질 체크리스트를 만든다.
  - schema validation
  - null/duplicate check
  - referential integrity
  - date/time completeness
  - outlier rule
  - business rule validation
  - lineage/source assumption
- 공통 아키텍처 템플릿을 만든다.
  - source
  - ingestion
  - Bronze
  - Silver
  - Gold
  - features
  - model 또는 analytics
  - serving
  - reporting
- batch, incremental, backfill 필요성에 대한 시나리오별 메모를 추가한다.

### 완료 기준

- data quality checklist template이 초안으로 작성되어 있다.
- architecture template이 초안으로 작성되어 있다.
- 각 시나리오를 공통 아키텍처에 매핑할 수 있다.
- 품질 체크가 고객 의사결정에 왜 중요한지 설명되어 있다.

## Day 3 - 모델, 분석, 운영 리포트 템플릿

### 수행 내용

- model 또는 analytics evaluation report template을 만든다.
- 다음 섹션을 포함한다.
  - objective
  - target 또는 analytical question
  - features 또는 inputs
  - method
  - metrics
  - diagnostics
  - business interpretation
  - operational cost
  - limitations
  - handoff notes
- prediction, recommendation, forecast, sentiment, RAG answer output table convention을 정의한다.
- batch run, data freshness, quality failure, next action을 다루는 operational report pattern을 만든다.

### 완료 기준

- evaluation report template이 초안으로 작성되어 있다.
- operational report template 구조가 초안으로 작성되어 있다.
- output table convention이 문서화되어 있다.
- classification 시나리오에는 false positive, false negative, review cost 논의가 포함된다.

## Day 4 - 제안서 매핑과 ROI 해석

### 수행 내용

- 각 시나리오를 컨설팅 offer에 매핑한다.
  - CRM analytics setup
  - recommendation pipeline
  - demand forecasting
  - logistics planning
  - location analytics
  - VOC intelligence and RAG assistant
- 예상 구매 이해관계자를 정의한다.
  - CTO
  - COO
  - CFO
  - CMO
  - CS leader
  - business owner
- 시나리오별 proposal-ready language를 작성한다.
- 과장 없이 ROI 또는 운영 가치 예시를 정의한다.

### 완료 기준

- `scenario_to_proposal_mapping` 구조가 초안으로 작성되어 있다.
- 각 시나리오에 간결한 consulting offer statement가 있다.
- 각 시나리오에 buyer, pain point, deliverable, expected value가 포함되어 있다.
- ROI 문구가 현실적인 가정과 함께 작성되어 있다.

## Day 5 - 포트폴리오 데모 리허설

### 수행 내용

- 10분 데모 스크립트를 작성한다.
  - 포트폴리오 목적
  - 6개 시나리오 개요
  - 하나의 deep-dive 시나리오
  - 컨설팅 가치 요약
- 30분 데모 스크립트를 작성한다.
  - 비즈니스 맥락
  - 아키텍처 패턴
  - 시나리오 walkthrough
  - 리스크와 검증
  - engagement proposal
- stakeholder별 설명 포인트를 준비한다.
- consulting readiness review를 수행한다.
  - 강점
  - 부족한 점
  - 공개 전 개선할 점
  - 실제 제안서에 재사용할 수 있는 점

### 완료 기준

- 10분/30분 demo outline이 초안으로 작성되어 있다.
- stakeholder별 설명 포인트가 문서화되어 있다.
- consulting readiness review가 완료되어 있다.
- 최종 next-step backlog가 우선순위화되어 있다.

## 검증 체크리스트

- 각 시나리오에 명확한 고객 문제가 있다.
- 각 시나리오에 데이터 pipeline stage가 보인다.
- 각 시나리오에 품질 체크와 한계가 있다.
- 각 시나리오에 분석, ML, AI, 또는 reporting output이 있다.
- 각 시나리오가 고객이 output을 어떻게 사용할지 설명한다.
- 포트폴리오에 재사용 가능한 템플릿과 제안서 문구가 있다.
- 데모가 기술 이해관계자와 비즈니스 이해관계자 모두에게 이해 가능하다.

## 컨설팅 해석 메모

Week 4는 포트폴리오가 컨설팅 준비도의 증거처럼 느껴지게 만들어야 한다. 최종 패키지는 data/AI 시스템을 만들 수 있다는 사실뿐 아니라, 고객을 모호한 문제와 지저분한 데이터에서 의사결정, 구현, 측정 가능한 비즈니스 가치로 이끌 수 있음을 보여줘야 한다.

## 완료 기준

4주 Scenario Pipeline Portfolio Build는 6개 시나리오가 하나의 일관된 컨설팅 역량으로 설명될 때 완료된다.

`고객 문제 진단 -> 데이터 파이프라인 설계 -> 데이터 검증 -> mart/feature 구축 -> analytics 또는 AI/ML 적용 -> 결과 serving -> impact report -> 다음 engagement 제안`
