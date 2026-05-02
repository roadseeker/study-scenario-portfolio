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

### 패키징 결과 예시 — 컨설팅 상품명 중심 재정리

Week 4에서는 데이터셋 이름을 전면에 두지 않는다. 데이터셋은 실증 근거로 남기고, 외부에 보여주는 이름은 고객이 구매할 수 있는 컨설팅 상품명으로 정리한다.

| Consulting Offer | Example Scenario | Example Dataset | Buyer | Customer Decision | Portfolio Evidence |
|------------------|------------------|-----------------|-------|-------------------|--------------------|
| CRM Analytics & Campaign Prioritization | Online Retail | UCI Online Retail | CMO, CRM Lead, CFO | 이번 주 어떤 고객에게 먼저 예산을 쓸 것인가 | `management_priority_queue.csv`, `executive_priority_report.md` |
| Recommendation Pipeline & Personalization Serving | Instacart Recommendation | Instacart Market Basket | CMO, Product Lead, Growth Lead | 어떤 상품을 어떤 채널 slot에 추천할 것인가 | `recommendation.csv`, Redis/API serving, feedback loop |
| Demand Forecasting & Resource Planning | NYC TLC Demand | NYC TLC Trip Record | COO, Operations Director | 어느 지역·시간대에 차량/인력을 배치할 것인가 | `demand_forecast.csv`, `resource_plan_queue.csv`, MLflow summary |
| Logistics Forecasting & Capacity Planning | Korea Post Parcel | Korea Post parcel volume | COO, Logistics Manager | 다음 달 어느 지역에 처리 용량을 늘릴 것인가 | `regional_delivery_forecast.csv`, `capacity_plan_queue.csv` |
| Location Analytics & Site Recommendation | Seoul Commercial District | Seoul commercial district data | CEO, COO, Business Development | 어떤 상권을 우선 검토하고 왜 제외할 것인가 | `location_recommendation.csv`, revenue driver report |
| VOC Intelligence & RAG Assistant | VOC Sentiment RAG | AI Hub review data or synthetic sample | CS Leader, Product Lead, CMO | 이번 주 가장 시급한 고객 불만과 근거는 무엇인가 | `voc_issue_summary.csv`, `rag_qa_demo.csv`, source traceability |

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
- `templates/architecture_pattern_template.md`
- `templates/model_evaluation_report_template.md`
- `templates/consulting_proposal_memo_template.md`
- `docs/reports/github_review_checklist.md`
- `docs/reports/portfolio_blog_post.md`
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

### 패키징 결과 예시

Day 1의 결과물은 “각 프로젝트 README를 다시 쓰는 규칙”이다. README는 기술 실행 방법만 적는 파일이 아니라, 고객 문제, 의사결정, 데이터 파이프라인, AI/ML 산출물, 검증, 제안서 재사용 관점을 한 번에 보여주는 포트폴리오 표지 역할을 한다.

예를 들어 `projects/online-retail/README.md`는 `Online Retail 데이터셋 실습`이 아니라 `CRM Analytics & Campaign Prioritization` 상품의 실증 사례로 설명한다. 이 관점이 적용되면 README 첫 문장은 다음처럼 바뀐다.

> 보유 거래 데이터를 매주 실행 가능한 CRM 캠페인 우선순위 큐로 전환해, CMO와 CRM 운영자가 예산 투입 대상을 데이터 기반으로 정하도록 돕는다.

### 생성 파일 구현 — `templates/scenario_readme_template.md`

```bash
mkdir -p templates docs/reports

cat > templates/scenario_readme_template.md << 'EOF'
# {Consulting Offer Name}

## 1. Customer Problem

{고객이 실제로 겪는 문제를 한 문단으로 쓴다. 데이터셋 이름보다 업무 의사결정을 먼저 설명한다.}

## 2. Decision Context

| 항목 | 내용 |
|------|------|
| Buyer | {CMO / COO / CFO / CTO / CS Leader / Business Owner} |
| Operator | {매주 산출물을 실제로 쓰는 팀} |
| Decision Cadence | {daily / weekly / monthly / campaign cycle} |
| Decision Unit | {customer, product, zone-hour, region-month, district, review issue} |

## 3. Example Dataset

| 항목 | 내용 |
|------|------|
| Dataset | {데이터셋명} |
| Source | {공개 출처 또는 synthetic fallback} |
| Grain | {row grain} |
| Known Limitation | {샘플, 라이선스, 시점, 누락, 편향} |

## 4. Architecture

| Stage | Responsibility | Output |
|-------|----------------|--------|
| Raw | 원천 보존과 입수 이력 | `{raw files}` |
| Bronze | source fidelity 유지 | `{bronze table}` |
| Silver | 표준화, 품질 규칙, key 정리 | `{silver table}` |
| Gold | 의사결정 grain mart | `{gold mart}` |
| Features | 모델/분석 입력 | `{feature table}` |
| Model or Analytics | 예측, 추천, 점수, RAG | `{model output}` |
| Serving or Report | API, CSV, Markdown report | `{business deliverable}` |

## 5. How to Run

| Step | Command or Artifact |
|------|---------------------|
| Ingest | `{command}` |
| Build mart | `{command}` |
| Build features | `{command}` |
| Train or analyze | `{command}` |
| Verify | `{verify command}` |
| Report | `{report path}` |

## 6. Key Outputs

| Output | Location | Business Use |
|--------|----------|--------------|
| `{output}` | `{path}` | `{decision supported}` |

## 7. Quality and Validation

| Check | Why It Matters | Verification |
|-------|----------------|--------------|
| Schema | downstream break 방지 | `{verify script}` |
| Key uniqueness | 중복 의사결정 방지 | `{verify script}` |
| Leakage control | 모델 신뢰성 확보 | `{verify script}` |
| Output grounding | 리포트 근거 추적 | `{verify script}` |

## 8. Business Interpretation

{모델 성능이나 분석 결과를 고객 언어로 해석한다. 예: “상위 200명 캠페인 대상”, “피크 시간대 추가 기사 12명”, “출하 보류 후보 lot”.}

## 9. Limitations

- {데이터 범위 제한}
- {모델/분석 방법 제한}
- {운영 적용 전 추가 검증 필요}

## 10. Proposal Reuse Angle

{이 시나리오가 실제 고객 제안서에서 어떤 consulting offer로 재사용될 수 있는지 설명한다.}
EOF
```

### 생성 파일 구현 — `docs/reports/github_review_checklist.md`

```bash
cat > docs/reports/github_review_checklist.md << 'EOF'
# GitHub Review Checklist

## Purpose

This checklist helps a reviewer navigate the portfolio repository quickly and decide whether the work demonstrates consulting-ready data-to-AI delivery capability.

## Review Entry Points

| Review Question | Where to Look | Expected Evidence |
|-----------------|---------------|-------------------|
| What problem does this portfolio solve? | root README or Week 4 guide | six consulting offers, not only dataset names |
| Can I understand each scenario quickly? | `projects/{scenario}/README.md` | customer problem, architecture, outputs, verification |
| Is the data pipeline credible? | scenario `docs/concept_design.md`, `infra/` contracts | raw/Bronze/Silver/Gold/features separation |
| Are outputs grounded in data? | `verify/`, reports, output tables | quality checks and traceability |
| Is AI/ML evaluated honestly? | metrics files, MLflow summary, evaluation report | time-aware split, leakage notes, metrics |
| Can business stakeholders use the result? | executive report, proposal memo, demo script | decision unit, buyer, expected value |

## Repository Navigation

| Area | Path | Review Focus |
|------|------|--------------|
| Guides | `docs/guides/` | learning flow and scenario completeness |
| Plans | `docs/plan/` | portfolio strategy and scenario scope |
| Scenario code | `projects/{scenario}/scripts/` | reproducible pipeline steps |
| Verification | `projects/{scenario}/verify/` | quality and output checks |
| Scenario docs | `projects/{scenario}/docs/` | customer framing and business interpretation |
| Templates | `templates/` | reuse across future consulting work |
| Portfolio reports | `docs/reports/` | demo, proposal, readiness material |

## Scenario Review Checklist

For each scenario, verify:

- Customer voice is transformed into project brief, proposal, and concept design.
- Raw/Bronze/Silver/Gold/features/output layers are explicitly separated.
- Data quality checks are business-readable.
- Model or analytics output has an operational decision unit.
- Output can be served or reported in a stakeholder-ready form.
- Limitations and next steps are documented.

## Reviewer Summary Template

| Area | Pass/Concern | Notes |
|------|--------------|-------|
| Business framing | `{pass/concern}` | `{note}` |
| Data pipeline | `{pass/concern}` | `{note}` |
| AI/ML or analytics | `{pass/concern}` | `{note}` |
| Serving/reporting | `{pass/concern}` | `{note}` |
| Proposal readiness | `{pass/concern}` | `{note}` |

## Final Review Question

Would this repository make it easier to trust the author with a real customer discovery-to-delivery engagement?
EOF
```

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

### 패키징 결과 예시

Day 2의 결과물은 “데이터 품질과 아키텍처를 고객 의사결정 언어로 설명하는 표준”이다. 좋은 품질 체크리스트는 null count를 나열하는 문서가 아니라, 품질 실패가 어떤 잘못된 업무 판단으로 이어지는지를 설명한다.

예를 들어 Week 2의 수요 예측 시나리오에서 `zone_id` 누락은 단순 결측이 아니다. 운영자는 특정 지역의 수요를 낮게 보고 차량 배치를 줄일 수 있다. 따라서 품질 문장은 다음처럼 바뀌어야 한다.

| Technical Check | Business Risk |
|-----------------|---------------|
| `zone_id` null 또는 범위 오류 | 특정 지역 피크 수요가 누락되어 배차 부족 발생 |
| lag feature leakage | 실제보다 성능이 좋아 보이고 운영 적용 시 forecast가 무너짐 |
| output key duplicate | 같은 지역·시간에 서로 다른 배치 지시가 생성됨 |

### 생성 파일 구현 — `templates/data_quality_checklist.md`

```bash
cat > templates/data_quality_checklist.md << 'EOF'
# Data Quality Checklist Template

## Scenario

| 항목 | 내용 |
|------|------|
| Consulting Offer | `{offer}` |
| Dataset | `{dataset}` |
| Decision Unit | `{customer/product/zone-hour/region-month/district/review}` |
| Critical Output | `{priority queue / forecast / recommendation / RAG answer}` |

## 1. Source and Lineage

| Check | Rule | Business Risk | Evidence |
|-------|------|---------------|----------|
| Source file exists | raw input is present | pipeline run cannot be reproduced | `{raw path}` |
| Source timestamp | source date is captured | stale report may drive wrong action | `{profile}` |
| License/assumption | public or synthetic source is documented | customer-facing reuse risk | `{docs}` |

## 2. Schema and Type

| Column | Expected Type | Required | Failure Impact |
|--------|---------------|----------|----------------|
| `{key}` | string/int/date | yes | decision grain breaks |
| `{target}` | numeric/text | yes | model or analysis invalid |

## 3. Completeness and Duplicates

| Check | Threshold | Action |
|-------|-----------|--------|
| Required key null rate | 0% | block pipeline |
| Critical measure null rate | less than `{threshold}` | warn or block |
| Decision key duplicate | 0 duplicate | block output publish |

## 4. Business Rules

| Rule | Example | Failure Action |
|------|---------|----------------|
| Non-negative quantity/value | revenue, demand, parcel volume | quarantine or correct |
| Valid time window | feature date before target date | block leakage |
| Eligibility rule | consent, inventory, operating region | exclude from queue |

## 5. Model or Analytics Readiness

| Check | Why It Matters | Evidence |
|-------|----------------|----------|
| Train/eval split is documented | prevents leakage | `{split note}` |
| Feature columns are frozen | reproducibility | `{feature list}` |
| Metric period is separate | honest evaluation | `{metrics file}` |

## 6. Output Grounding

| Output | Must Join Back To | Verification |
|--------|-------------------|--------------|
| `{output table}` | `{gold mart or source id}` | `{verify script}` |
| `{report}` | `{actual output row}` | sampled evidence |

## Sign-off

| Role | Review Focus | Status |
|------|--------------|--------|
| Data Engineer | schema, lineage, reproducibility | `{pending/pass}` |
| Analyst / ML Engineer | feature, metric, leakage | `{pending/pass}` |
| Business Owner | decision usability | `{pending/pass}` |
EOF
```

### 생성 파일 구현 — `templates/architecture_pattern_template.md`

```bash
cat > templates/architecture_pattern_template.md << 'EOF'
# Architecture Pattern Template

## Consulting Offer

`{offer name}`

## Architecture Diagram

| Layer | Responsibility | Example Artifact |
|-------|----------------|------------------|
| Source | public file, API, event, document, image, sensor | `{source}` |
| Ingestion | NiFi/local ingest, routing, provenance | `{flow contract}` |
| Event Backbone | Kafka topic, replay, DLQ | `{topic contract}` |
| Stream Validation | Flink validation/enrichment | `{validation contract}` |
| Bronze | retained source data | `{bronze}` |
| Silver | cleaned and standardized data | `{silver}` |
| Gold | decision-grain mart | `{gold}` |
| Features | model or analytics input | `{features}` |
| Model/Analytics | scoring, forecast, recommendation, RAG | `{model output}` |
| Lineage | MLflow, run summary, metrics | `{mlflow summary}` |
| Serving | PostgreSQL, Redis, FastAPI, CSV | `{serving}` |
| Report | stakeholder-ready interpretation | `{report}` |

## Standard Flow

source -> ingest -> validate -> Bronze -> Silver -> Gold -> features -> model/analytics -> output -> serving/report

## Scenario Mapping

| Scenario | Decision Grain | Model/Analytics | Serving or Report |
|----------|----------------|-----------------|-------------------|
| CRM Analytics & Campaign Prioritization | customer-week | rebuy score + priority | campaign queue, executive report |
| Recommendation Pipeline & Personalization Serving | user-product-slot | recommendation | API/cache, campaign CSV |
| Demand Forecasting & Resource Planning | zone-hour | forecast | resource queue, API |
| Logistics Forecasting & Capacity Planning | region-month | forecast | capacity queue, API |
| Location Analytics & Site Recommendation | district-category | scorecard | recommendation memo |
| VOC Intelligence & RAG Assistant | issue/source chunk | sentiment + RAG | issue summary, Q&A demo |

## Reuse Notes

- Use the same architecture language in README, proposal, report, and demo.
- Keep dataset names as evidence, not as the main product title.
- Always explain how the output changes a customer decision.
EOF
```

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

### 패키징 결과 예시

Day 3의 결과물은 모델 평가표를 “기술 점수표”에서 “운영 판단 문서”로 바꾸는 것이다. 예를 들어 `AUC 0.78` 또는 `MAPE 12%`는 혼자서는 고객 의사결정이 되지 않는다. 아래처럼 metric과 운영 비용을 같이 설명해야 한다.

| Output Type | Technical Metric | Business Interpretation |
|-------------|------------------|-------------------------|
| Rebuy score | top-K precision | 상위 고객군에 캠페인을 보낼 때 낭비 예산이 얼마나 줄어드는가 |
| Recommendation | hit rate, coverage | 추천 후보가 실제 장바구니 증가로 이어질 가능성이 있는가 |
| Forecast | MAE, weighted MAPE, under-forecast rate | 피크 수요를 놓쳐 운영 리소스가 부족해질 위험이 얼마나 되는가 |
| Sentiment/RAG | source traceability, answer coverage | 답변을 믿을 수 있는 원문 근거가 남는가 |

### 생성 파일 구현 — `templates/model_evaluation_report_template.md`

```bash
cat > templates/model_evaluation_report_template.md << 'EOF'
# Model and Analytics Evaluation Report Template

## 1. Objective

| 항목 | 내용 |
|------|------|
| Consulting Offer | `{offer}` |
| Business Decision | `{decision}` |
| Output Table | `{output}` |
| Evaluation Period | `{period}` |

## 2. Target or Analytical Question

{예측 target, 추천 목적, 분석 질문, RAG 질문 범위를 설명한다.}

## 3. Input Features or Evidence

| Input | Source Layer | Leakage Risk | Notes |
|-------|--------------|--------------|-------|
| `{feature}` | `{gold/features}` | `{low/medium/high}` | `{note}` |

## 4. Method

| 항목 | 내용 |
|------|------|
| Baseline | `{rule/scikit-learn/scorecard/RAG retrieval}` |
| Train/Eval Split | `{time-aware/random/manual}` |
| Artifact | `{model file or corpus}` |
| Lineage | `{MLflow run / report hash / source id}` |

## 5. Metrics

| Metric | Value | Business Meaning |
|--------|-------|------------------|
| `{metric}` | `{value}` | `{interpretation}` |

## 6. Diagnostics

| Diagnostic | Result | Action |
|------------|--------|--------|
| Leakage check | `{pass/fail}` | `{action}` |
| Segment performance | `{summary}` | `{action}` |
| Error concentration | `{summary}` | `{action}` |
| Source traceability | `{pass/fail}` | `{action}` |

## 7. Operational Cost Discussion

| Error Type | Example | Cost | Mitigation |
|------------|---------|------|------------|
| False Positive | unnecessary campaign, unnecessary hold, overstaffing | `{cost}` | threshold or review |
| False Negative | missed buyer, missed fraud, under-forecast, missed defect | `{cost}` | alert policy or holdout |

## 8. Business Interpretation

{고객 의사결정 언어로 결과를 해석한다. 모델 성능보다 어떤 action이 바뀌는지 먼저 설명한다.}

## 9. Limitations

- `{data limitation}`
- `{model limitation}`
- `{operation limitation}`

## 10. Handoff Notes

| Owner | Next Action | Due |
|-------|-------------|-----|
| `{role}` | `{action}` | `{date/cadence}` |
EOF
```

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

### 패키징 결과 예시

Day 4의 핵심은 6개 시나리오를 “데이터셋 실습”이 아니라 “고객에게 제안할 수 있는 consulting offer”로 바꾸는 것이다. 이 매핑표는 블로그, GitHub README, 제안서, 영업 미팅에서 모두 재사용된다.

| Consulting Offer | Buyer | Pain Point | Deliverable | Expected Value |
|------------------|-------|------------|-------------|----------------|
| CRM Analytics & Campaign Prioritization | CMO, CRM Lead, CFO | 캠페인 대상을 감으로 정하고 ROI 설명이 약함 | CRM priority queue, feedback loop, ROI memo | 예산 낭비 감소, 재구매율 개선 |
| Recommendation Pipeline & Personalization Serving | CMO, Product Lead | 추천 PoC가 캠페인/앱 운영에 붙지 않음 | recommendation table, Redis/API serving, exposure feedback | 장바구니 크기와 전환율 개선 |
| Demand Forecasting & Resource Planning | COO, Operations Director | 피크 수요를 늦게 알아 배차·인력 부족 발생 | demand forecast, resource queue, MLflow lineage | 서비스 지연과 과잉 배치 감소 |
| Logistics Forecasting & Capacity Planning | COO, Logistics Manager | 지역별 물량 변동을 늦게 파악해 처리 용량 부족 | regional forecast, capacity queue | SLA 리스크와 긴급 증원 비용 감소 |
| Location Analytics & Site Recommendation | CEO, COO, Business Development | 후보 상권의 추천·제외 근거가 약함 | location recommendation, revenue driver report | 입지 검토 속도와 설명력 개선 |
| VOC Intelligence & RAG Assistant | CS Leader, Product Lead | 리뷰와 VOC를 사람이 읽고 늦게 정리함 | issue summary, source-grounded RAG demo | 반복 불만 조기 발견, 제품/CS 우선순위 개선 |

### 생성 파일 구현 — `docs/reports/scenario_to_proposal_mapping.md`

```bash
cat > docs/reports/scenario_to_proposal_mapping.md << 'EOF'
# Scenario to Proposal Mapping

## Purpose

This report converts six portfolio scenarios into consulting offers. Dataset names are kept as evidence, while the offer names describe customer-buyable business capabilities.

## Offer Mapping

| Consulting Offer | Example Dataset | Buyer | Pain Point | Deliverable | Expected Value | Proof Artifact |
|------------------|-----------------|-------|------------|-------------|----------------|----------------|
| CRM Analytics & Campaign Prioritization | Online Retail | CMO, CRM Lead, CFO | campaign targeting depends on intuition | priority queue, ROI memo, feedback loop | reduce wasted campaign spend and improve repeat purchase actioning | `management_priority_queue.csv`, `executive_priority_report.md` |
| Recommendation Pipeline & Personalization Serving | Instacart | CMO, Product Lead, Growth Lead | recommendation models are not connected to channels | recommendation table, API/cache, exposure feedback | improve basket growth and operationalize personalization | `recommendation.csv`, Redis cache, FastAPI endpoint |
| Demand Forecasting & Resource Planning | NYC TLC Trip Record | COO, Dispatch Manager | demand spikes are discovered too late | zone-hour forecast, resource plan queue | reduce under-supply during peak periods | `demand_forecast.csv`, `resource_plan_queue.csv` |
| Logistics Forecasting & Capacity Planning | Korea Post parcel volume | COO, Logistics Manager | regional volume changes are not translated into capacity plans | regional forecast, capacity queue | reduce SLA risk and emergency staffing | `regional_delivery_forecast.csv`, `capacity_plan_queue.csv` |
| Location Analytics & Site Recommendation | Seoul commercial district data | CEO, COO, Business Development | site decisions lack quantified evidence | revenue driver score, site recommendation | improve site screening and investment explanation | `location_recommendation.csv`, `revenue_driver_report.md` |
| VOC Intelligence & RAG Assistant | AI Hub review data or synthetic sample | CS Leader, Product Lead, CMO | recurring customer issues are summarized too slowly | sentiment result, VOC issue summary, RAG Q&A demo | accelerate product and CS prioritization with traceable evidence | `voc_issue_summary.csv`, `rag_qa_demo.csv` |

## Buyer Narrative

| Buyer | Message |
|-------|---------|
| CMO | The portfolio turns customer and product data into campaign and personalization decisions. |
| COO | The portfolio turns demand, logistics, and location signals into resource and capacity decisions. |
| CFO | The portfolio ties outputs to budget allocation, waste reduction, and realistic ROI assumptions. |
| CTO | The portfolio shows a repeatable data-to-AI architecture with lineage, validation, and serving. |
| CS Leader | The portfolio converts unstructured VOC into issue priority and source-grounded answers. |

## Proposal Reuse Rule

Use the consulting offer name in external material. Keep dataset names in the evidence section.
EOF
```

### 생성 파일 구현 — `templates/consulting_proposal_memo_template.md`

```bash
cat > templates/consulting_proposal_memo_template.md << 'EOF'
# Consulting Proposal Memo Template

## Offer

`{Consulting Offer Name}`

## 1. Executive Problem Statement

{고객 임원 언어로 문제를 쓴다. 예: “CRM 예산은 증가했지만 누구에게 먼저 쓸지 결정하는 기준이 불명확합니다.”}

## 2. AS-IS Diagnosis

| Area | Current Situation | Business Risk |
|------|-------------------|---------------|
| Process | `{manual/meeting-driven/ad hoc}` | `{delay/waste/inconsistent decision}` |
| Data | `{fragmented/unclean/no lineage}` | `{untrusted output}` |
| Model or Analytics | `{PoC/not operational/rule-only}` | `{no adoption/no feedback loop}` |
| Serving | `{CSV only/no API/no cache}` | `{cannot use in workflow}` |

## 3. TO-BE Operating Model

| Change | Description | Deliverable |
|--------|-------------|-------------|
| Decision-grain mart | build the table at the level where the customer acts | `{gold mart}` |
| AI/ML or analytics output | create a score, forecast, recommendation, summary, or RAG answer | `{output table}` |
| Serving path | deliver output through CSV, PostgreSQL, Redis, API, or report | `{serving/report}` |
| Feedback loop | capture action result and update next decision | `{feedback table}` |

## 4. Four-Week Roadmap

| Week | Activity | Deliverable | Reviewer |
|------|----------|-------------|----------|
| Week 1 | source ingest, quality, mart | `{mart}` | `{data owner}` |
| Week 2 | model/analytics baseline and output | `{model output}` | `{operator}` |
| Week 3 | pilot action and feedback capture | `{feedback}` | `{business lead}` |
| Week 4 | reporting, serving, handoff | `{executive report}` | `{executive}` |

## 5. Expected Value

| Value Driver | Assumption | Measurement |
|--------------|------------|-------------|
| Revenue growth | `{conservative assumption}` | `{metric}` |
| Cost reduction | `{conservative assumption}` | `{metric}` |
| Cycle time reduction | `{current vs target}` | `{metric}` |
| Risk reduction | `{risk avoided}` | `{metric}` |

## 6. Risks and Controls

| Risk | Control |
|------|---------|
| Data quality failure | validation and reconciliation |
| Model overclaim | baseline first, holdout or time-aware evaluation |
| Adoption failure | output table matches operator workflow |
| Governance risk | lineage, access control, human review |

## 7. Closing Statement

{한 문단으로 고객 문제, 산출물, 4주 실행 가능성, 운영 가치가 연결되도록 쓴다.}
EOF
```

### 생성 파일 구현 — `docs/reports/portfolio_blog_post.md`

```bash
cat > docs/reports/portfolio_blog_post.md << 'EOF'
# From Data Pipelines to AI Consulting: 6 Scenario Portfolio

## Working Title

데이터 파이프라인에서 AI/ML 컨설팅 포트폴리오까지: 6개 시나리오로 만든 실전형 학습 기록

## Target Reader

- 데이터 엔지니어에서 AI/ML 컨설팅 역량으로 확장하려는 학습자
- 포트폴리오를 검토하는 기술 리더 또는 채용 담당자
- 데이터/AI 프로젝트를 발주하려는 비즈니스 이해관계자

## Opening

이 포트폴리오는 단순히 공개 데이터셋 6개를 분석한 기록이 아니다. 목표는 고객의 모호한 문제를 데이터 파이프라인, AI/ML 산출물, 운영 리포트, 제안서 언어로 바꾸는 반복 가능한 컨설팅 역량을 증명하는 것이다.

핵심 흐름은 모든 시나리오에서 같다.

```text
customer problem
-> source data
-> raw/Bronze/Silver/Gold
-> features
-> model or analytics
-> decision output
-> serving or report
-> proposal-ready interpretation
```

## Six Consulting Offers

| Offer | Example Dataset | Decision Supported |
|-------|-----------------|--------------------|
| CRM Analytics & Campaign Prioritization | Online Retail | 이번 주 어떤 고객에게 캠페인 예산을 먼저 쓸 것인가 |
| Recommendation Pipeline & Personalization Serving | Instacart | 어떤 상품을 어떤 채널에 추천할 것인가 |
| Demand Forecasting & Resource Planning | NYC TLC | 어느 지역·시간대에 차량과 인력을 배치할 것인가 |
| Logistics Forecasting & Capacity Planning | Korea Post parcel volume | 다음 달 어느 지역의 처리 용량을 늘릴 것인가 |
| Location Analytics & Site Recommendation | Seoul commercial district data | 어떤 상권을 우선 검토하고 왜 제외할 것인가 |
| VOC Intelligence & RAG Assistant | Review data | 어떤 고객 불만이 가장 시급하며 근거 리뷰는 무엇인가 |

## What Makes This Different From Toy ML

1. 데이터셋 이름보다 고객 의사결정 단위를 먼저 정의했다.
2. 모든 시나리오에서 raw, Bronze, Silver, Gold, feature, output 계층을 분리했다.
3. 모델 결과는 점수로 끝나지 않고 priority queue, forecast table, recommendation table, issue summary, RAG answer로 저장했다.
4. 품질 검증과 leakage control을 기술 체크가 아니라 비즈니스 리스크로 설명했다.
5. 최종 산출물을 제안서, 데모, GitHub 리뷰에 재사용할 수 있게 패키징했다.

## Deep-Dive Example

추천 deep-dive: `{choose one scenario}`.

설명 순서:

1. 고객 발화
2. project brief
3. concept design
4. data pipeline
5. model or analytics
6. output table
7. report/API
8. consulting interpretation

## Lessons Learned

- 좋은 AI/ML은 좋은 데이터 파이프라인 위에서만 운영된다.
- 고객은 모델 점수보다 의사결정 가능한 output을 원한다.
- 포트폴리오는 코드 저장소가 아니라 신뢰를 만드는 설명 구조다.

## Next Step

기본 6개 시나리오를 기반으로 제조 예지보전, 금융 이상거래, 에너지 최적화 같은 Advanced 시나리오로 확장할 수 있다.
EOF
```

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

### 패키징 결과 예시

Day 5의 결과물은 “보여줄 순서”다. 포트폴리오 데모는 모든 코드를 설명하는 시간이 아니라, 고객 문제를 어떤 반복 가능한 data-to-AI delivery 방식으로 해결했는지 증명하는 자리다.

10분 데모에서는 6개 시나리오를 모두 깊게 설명하지 않는다. 먼저 공통 패턴을 보여주고, 하나의 deep-dive만 선택한다.

| 시간 | 내용 | 목적 |
|------|------|------|
| 0:00-1:00 | 포트폴리오 목적 | 데이터셋 실습이 아니라 컨설팅 역량임을 선언 |
| 1:00-3:00 | 6개 consulting offer overview | 고객 문제가 여러 산업으로 확장됨을 보여줌 |
| 3:00-7:00 | deep-dive 1개 | customer voice -> mart -> model -> output -> report 흐름 증명 |
| 7:00-9:00 | 공통 아키텍처와 검증 | 신뢰 가능한 delivery 방식 설명 |
| 9:00-10:00 | 제안 가능한 engagement | 다음 대화로 연결 |

### 생성 파일 구현 — `docs/reports/portfolio_demo_script.md`

```bash
cat > docs/reports/portfolio_demo_script.md << 'EOF'
# Portfolio Demo Script

## 10-Minute Demo

### 0:00-1:00 Opening

This portfolio demonstrates a repeatable consulting workflow: customer problem framing, data pipeline design, data quality validation, mart and feature generation, AI/ML or analytics output, serving/reporting, and business interpretation.

### 1:00-3:00 Six Consulting Offers

| Offer | Decision Supported |
|-------|--------------------|
| CRM Analytics & Campaign Prioritization | Who should receive campaign budget first? |
| Recommendation Pipeline & Personalization Serving | Which product should be recommended in which channel? |
| Demand Forecasting & Resource Planning | Where and when should resources be placed? |
| Logistics Forecasting & Capacity Planning | Which region needs more capacity next month? |
| Location Analytics & Site Recommendation | Which site should be prioritized and why? |
| VOC Intelligence & RAG Assistant | Which customer issue needs attention and what is the evidence? |

### 3:00-7:00 Deep Dive

Recommended deep-dive: `Demand Forecasting & Resource Planning` or `CRM Analytics & Campaign Prioritization`.

Explain in this order:

1. Raw customer voice
2. Project brief and decision unit
3. Bronze/Silver/Gold pipeline
4. Feature and model output
5. Priority queue or forecast output
6. Report/API serving
7. Business interpretation

### 7:00-9:00 Trust Layer

Show quality checks, leakage control, MLflow lineage, PostgreSQL/Redis/API where applicable, and report grounding.

### 9:00-10:00 Engagement Close

The same pattern can be applied to a customer dataset in a four-week pilot:

- Week 1: ingest, quality, mart
- Week 2: baseline AI/ML output
- Week 3: pilot action and feedback
- Week 4: serving, report, handoff

## 30-Minute Demo

| Time | Section | Notes |
|------|---------|-------|
| 0-3 | Business framing | Why data-to-AI consulting, not toy ML |
| 3-8 | Portfolio overview | Six offers, buyers, decisions |
| 8-18 | Deep-dive scenario | Walk through files, outputs, reports |
| 18-23 | Architecture and trust | pipeline, validation, lineage, serving |
| 23-27 | Business value | ROI assumptions and operational impact |
| 27-30 | Proposal handoff | pilot scope and next steps |

## Stakeholder Talking Points

| Stakeholder | Emphasis |
|-------------|----------|
| CTO | reusable architecture, lineage, orchestration, serving |
| COO | resource planning, operating queue, SLA and cycle time |
| CFO | conservative ROI, cost waste, risk control |
| CMO | campaign, personalization, customer growth |
| CS Leader | issue priority, traceable answers, product feedback |
EOF
```

### 생성 파일 구현 — `docs/reports/consulting_readiness_review.md`

```bash
cat > docs/reports/consulting_readiness_review.md << 'EOF'
# Consulting Readiness Review

## Overall Assessment

The portfolio is ready when the six scenarios read as consulting offers rather than isolated dataset exercises.

## Strengths

| Area | Evidence |
|------|----------|
| Problem framing | each scenario starts with customer voice and project brief |
| Data pipeline | raw/Bronze/Silver/Gold/features are separated |
| AI/ML output | scores, recommendations, forecasts, sentiment/RAG outputs exist |
| Decision output | queues, reports, API or memo formats support action |
| Reuse | templates and proposal mapping are standardized |

## Remaining Gaps

| Gap | Impact | Next Action |
|-----|--------|-------------|
| Real customer data not used | portfolio remains simulated | prepare discovery checklist |
| Some serving paths are fallback-first | demo may need controlled setup | document Docker/infra readiness |
| ROI assumptions are conservative estimates | not yet measured in production | add pilot measurement plan |
| Advanced topics not implemented | depth story is roadmap only | select one advanced scenario for phase 2 |

## Scenario Readiness Matrix

| Offer | Problem | Pipeline | AI/ML | Serving/Report | Proposal Ready |
|-------|---------|----------|-------|----------------|----------------|
| CRM Analytics & Campaign Prioritization | ready | ready | ready | ready | ready |
| Recommendation Pipeline & Personalization Serving | ready | ready | ready | partial/ready by setup | ready |
| Demand Forecasting & Resource Planning | ready | ready | ready | ready | ready |
| Logistics Forecasting & Capacity Planning | ready | ready | ready | ready | ready |
| Location Analytics & Site Recommendation | ready | ready | analytics ready | report ready | ready |
| VOC Intelligence & RAG Assistant | ready | ready | baseline/RAG demo ready | report ready | ready |

## Next-Step Backlog

| Priority | Action | Reason |
|----------|--------|--------|
| P1 | polish scenario README files using the template | public review readiness |
| P1 | create one portfolio overview README | recruiter/customer entry point |
| P2 | record 10-minute demo | sales and interview reuse |
| P2 | choose one Advanced scenario | next portfolio depth |
| P3 | add screenshots or sample output tables | easier non-technical review |

## Final Readiness Statement

This portfolio demonstrates the ability to move from ambiguous customer problems to data pipeline design, AI/ML outputs, operational reports, and proposal-ready consulting language.
EOF
```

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

## 이후 진행할 고급화된 주제

Week 4의 본 목표는 Week 1~3에서 만든 6개 기본 시나리오를 하나의 컨설팅 포트폴리오로 패키징하는 것이다. 아래 Advanced 확장 시나리오는 Week 4 완료 기준에 포함하지 않고, 기본 포트폴리오가 정리된 뒤 2차 포트폴리오 또는 유료 컨설팅 데모 후보로 관리한다.

### Advanced 확장 시나리오가 필요한 이유

Week 1~3의 6개 시나리오는 데이터 파이프라인과 AI/ML 운영 산출물의 기본기를 증명한다. 거래, 추천, 수요예측, 물류, 상권, VOC/RAG를 통해 `source -> Bronze/Silver/Gold -> feature -> model/analytics -> output -> report/API` 흐름을 반복 학습한다.

Advanced 시나리오는 이 기본 흐름 위에 더 어려운 산업 문제를 얹는 단계다. 단순히 모델 난이도가 높다는 뜻이 아니라, 데이터 복잡도, 운영 리스크, 실시간성, 설명 가능성, 규제·거버넌스, ROI 책임이 함께 커지는 영역을 의미한다.

| Advanced 판단 기준 | 기본 시나리오와의 차이 | 포트폴리오에서 보여주는 역량 |
|--------------------|------------------------|-------------------------------|
| 데이터 복잡도 | 단일 CSV나 정형 테이블을 넘어 센서, 이미지, 문서, 시계열, 이벤트 로그가 결합된다 | multi-source ingestion, schema evolution, feature store 사고 |
| 운영 임계성 | 결과가 캠페인 추천을 넘어 설비 중단, 사기 거래, 전력 피크, 품질 불량처럼 비용·위험에 직접 연결된다 | false positive/negative cost, alert threshold, review workflow 설계 |
| 실시간·준실시간 요구 | 배치 리포트만으로 부족하고 scoring, cache, API, streaming validation이 중요해진다 | Kafka/Flink/Redis/FastAPI 기반 운영화 |
| 모델 고도화 | baseline regression/classification을 넘어 graph, anomaly detection, vision, RAG, forecasting+optimization이 필요하다 | 문제 유형별 모델 선택과 검증 기준 설계 |
| 설명 가능성 | 왜 이 설비를 정비해야 하는지, 왜 이 거래를 막았는지, 왜 이 공시가 위험한지 설명해야 한다 | explainability, evidence traceability, audit log |
| 거버넌스 | 의료, 금융, 제조 품질, 에너지 같은 영역은 데이터 접근·보안·감사 요구가 높다 | lineage, MLflow, access control, human-in-the-loop 설계 |

즉 Advanced 시나리오는 “AI 모델을 더 어렵게 만든다”가 아니라, **고객의 더 비싼 문제를 더 책임 있게 운영 가능한 시스템으로 바꾼다**는 의미다.

### 국내 Advanced 우선순위 Top 3

| 우선순위 | Advanced 시나리오 | 데이터셋 후보 | 왜 Advanced인가 |
|----------|-------------------|---------------|-----------------|
| 1 | Manufacturing Predictive Maintenance AI | AI Hub 제조현장 이송장치 열화 예지보전 멀티모달 | 센서·이미지·정비 라벨을 결합하고, 고장 예측 결과가 생산 중단 비용과 직접 연결된다. 모델은 단순 정확도보다 잔여수명, 알람 임계값, 정비 우선순위, 부품·인력 계획까지 설명해야 한다. |
| 2 | Energy Demand & Carbon Optimization AI | 한국전력 전력데이터개방포털, 공공데이터포털 전력 사용량 데이터 | 수요예측에 날씨·계절·요금·피크 이벤트가 결합된다. 예측 결과는 전력 비용, 피크 회피, 탄소 배출, ESG 리포팅으로 이어지므로 forecast와 optimization을 함께 설계해야 한다. |
| 3 | Manufacturing Quality Vision AI | AI Hub 3D프린팅 출력물 형상 보정용 데이터, 제조 불량 이미지 데이터 | 이미지 기반 defect detection과 공정 조건 분석이 결합된다. 불량 탐지는 false negative가 고객 클레임으로, false positive가 재작업 비용으로 이어지므로 품질 hold queue와 human review workflow가 필요하다. |

### 해외 Advanced 우선순위 Top 3

| 우선순위 | Advanced 시나리오 | 데이터셋 후보 | 왜 Advanced인가 |
|----------|-------------------|---------------|-----------------|
| 1 | Fraud Graph & Real-Time Risk Scoring | IEEE-CIS Fraud Detection | 사기 탐지는 class imbalance, concept drift, 실시간 scoring, graph feature가 함께 필요하다. 모델 output은 거래 차단·추가 인증·수동 심사로 연결되므로 운영 비용과 고객 불편 비용을 같이 최적화해야 한다. |
| 2 | Financial Intelligence & Filing RAG | SEC EDGAR filings | 공시 문서는 길고 구조가 복잡하며, 답변은 반드시 원문 근거와 시점이 추적되어야 한다. RAG는 단순 Q&A가 아니라 리스크 요인 변화, 경쟁사 비교, 투자자 질의 대응을 지원하는 evidence workflow가 된다. |
| 3 | Energy Load Forecasting & Grid Anomaly Detection | PJM hourly load + NOAA weather | 전력 부하는 날씨, 휴일, 계절성, 이벤트 영향을 강하게 받는다. 예측과 이상탐지를 동시에 다뤄야 하며, 피크 과소예측은 운영 리스크로 이어지므로 weighted error와 alert policy가 중요하다. |

기본 6개가 “반복 가능한 data-to-AI delivery capability”를 보여준다면, Advanced 6개는 “산업별 고위험·고가치 문제를 설계할 수 있는 consulting depth”를 보여준다.
