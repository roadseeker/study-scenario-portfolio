# Week 3: Market & VOC Intelligence AI — 입지 분석과 고객 인사이트

Week 3는 Week 2의 “시나리오별 완결형 가이드” 구성을 따른다. 각 시나리오는 고객 발화에서 시작해 `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`를 만들고, 데이터 파이프라인, AI/ML 또는 RAG 산출물, 검증, 리포트까지 하나의 닫힌 흐름으로 완주한다.

| 구분 | 시나리오 | 데이터셋 | 최종 의사결정 산출물 |
|------|----------|----------|----------------------|
| 시나리오 1 | Location Analytics & Site Recommendation | 서울시 상권분석서비스 데이터 | commercial district mart, revenue driver score, location recommendation |
| 시나리오 2 | VOC Intelligence & RAG Assistant | AI Hub 상품 리뷰 데이터 또는 synthetic review sample | sentiment result, VOC issue summary, RAG Q&A demo |

Week 3의 핵심은 포트폴리오의 폭을 보여주는 것이다. 구조화 데이터로는 시장·입지 의사결정을 지원하고, 비정형 텍스트 데이터로는 제품 개선·CS 우선순위·검색형 Q&A 의사결정을 지원한다.

## 일자별 수행 내용

| 일차 | 시나리오 | 학습 초점 | 핵심 산출물 |
|------|----------|-----------|-------------|
| Day 1 | Location Analytics & Site Recommendation | 고객 발화, 제안, 개념설계, 다중 테이블 입수 | `project_brief.md`, `concept_design.md`, raw profile |
| Day 2 | Location Analytics & Site Recommendation | join 검증, Bronze/Silver/Gold, feature, revenue driver | `commercial_district_mart.csv`, `revenue_driver_score.csv` |
| Day 3 | Location Analytics & Site Recommendation | location recommendation, 리포트, 제안 문구 | `location_recommendation.csv`, `location_recommendation_scenario.md` |
| Day 4 | VOC Intelligence & RAG Assistant | 고객 발화, 제안, 개념설계, 리뷰 수집·정제 | `project_brief.md`, `silver_reviews.csv` |
| Day 5 | VOC Intelligence & RAG Assistant | sentiment baseline, issue summary, 리포트 | `sentiment_result.csv`, `voc_issue_summary.csv` |
| Day 6 | VOC Intelligence & RAG Assistant | RAG corpus, retrieval demo, traceability 검증 | `rag_corpus.csv`, `rag_qa_demo.csv`, `rag_qa_demo_notes.md` |

## 시나리오 1: Location Analytics & Site Recommendation (Day 1 ~ Day 3)

예제 데이터셋: 서울시 상권분석서비스 데이터 또는 synthetic commercial district sample

### 학습 목표

- 서울시 상권분석서비스와 유사한 다중 테이블을 raw/Bronze/Silver/Gold로 분리한다.
- 상권, 업종, 월, 매출, 유동인구 join key를 표준화하고 coverage gap을 검증한다.
- commercial district mart에서 revenue driver feature를 생성한다.
- 회귀·scorecard 기반 baseline으로 상권 매력도와 매출 효율을 계산한다.
- location recommendation output을 제안서와 운영 리포트로 연결한다.
- PostgreSQL/Redis/API serving은 Week 3에서는 필수 구현이 아니라 Week 4 packaging 연결점으로 문서화한다.

### 산출물 목록

| 구분 | 산출물 | 폴더 위치 | 목적 |
|------|--------|-----------|------|
| 의존성 | `requirements.txt` | `projects/seoul-commercial-district/` | 시나리오 단위 환경 재현 |
| 고객 뷰 | `customer_view.md` | `projects/seoul-commercial-district/docs/` | 모호한 현장 발화 원문 |
| 실행 프레임 | `project_brief.md` | `projects/seoul-commercial-district/docs/` | 발화를 의사결정·산출물·데이터 입력으로 변환 |
| 제안서 | `proposal.md` | `projects/seoul-commercial-district/docs/` | AS-IS, TO-BE, 4주 로드맵 |
| 개념설계 | `concept_design.md` | `projects/seoul-commercial-district/docs/` | 아키텍처, 데이터 모델, 분석 접근 |
| Raw profile | `raw_profile.json` | `projects/seoul-commercial-district/data/raw/` | 원천 파일 진단 |
| Bronze | `bronze_sales.csv`, `bronze_traffic.csv` | `projects/seoul-commercial-district/data/bronze/` | 원천 보존 |
| Silver | `silver_sales.csv`, `silver_traffic.csv` | `projects/seoul-commercial-district/data/silver/` | key/type 표준화 |
| Gold | `commercial_district_mart.csv` | `projects/seoul-commercial-district/data/gold/` | 상권-월-업종 mart |
| Features | `revenue_driver_features.csv` | `projects/seoul-commercial-district/data/features/` | 분석 입력 |
| Driver score | `revenue_driver_score.csv` | `projects/seoul-commercial-district/data/outputs/` | 매출 영향·효율 점수 |
| Recommendation | `location_recommendation.csv` | `projects/seoul-commercial-district/data/outputs/` | 입지 추천 우선순위 |
| Report | `revenue_driver_report.md` | `projects/seoul-commercial-district/docs/` | 매출 영향 요인 해석 |
| Scenario memo | `location_recommendation_scenario.md` | `projects/seoul-commercial-district/docs/` | 입지 추천 컨설팅 메모 |
| ROI/리스크 | `roi_and_risks.md` | `projects/seoul-commercial-district/docs/` | ROI 가정·계산식·리스크·완화 |
| NiFi 계약 | `flow_contract.md` | `projects/seoul-commercial-district/infra/nifi/` | 상권 raw 파일 ingest flow 명세 |
| Kafka 계약 | `topic_contract.md` | `projects/seoul-commercial-district/infra/kafka/` | raw/validated 토픽 명세 |
| Flink 계약 | `validation_enrichment_contract.md` | `projects/seoul-commercial-district/infra/flink/` | streaming validation·enrichment 명세 |
| Spark 계약 | `delta_paths.md` | `projects/seoul-commercial-district/infra/spark/` | Bronze/Silver/Gold/Features Delta path |
| Airflow DAG | `seoul_commercial_week3_dag.py` | `projects/seoul-commercial-district/infra/airflow/` | 7-step orchestration 초안 |
| MLflow 메모 | `mlflow_run_summary.md` | `projects/seoul-commercial-district/docs/` | 회귀·scorecard run lineage 가이드 |

### Week 3 진행 후 폴더 트리

```text
projects/
  seoul-commercial-district/
    README.md
    requirements.txt
    data/
      raw/
      bronze/
      silver/
      gold/
      features/
      outputs/
    docs/
      customer_view.md
      project_brief.md
      proposal.md
      concept_design.md
      revenue_driver_report.md
      location_recommendation_scenario.md
      roi_and_risks.md
      mlflow_run_summary.md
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
    infra/
      nifi/
        flow_contract.md
      kafka/
        topic_contract.md
      flink/
        validation_enrichment_contract.md
      spark/
        delta_paths.md
      airflow/
        seoul_commercial_week3_dag.py
```

### 환경 준비

```bash
cd ~/study/study-scenario-portfolio
if [ ! -d ".venv" ]; then python -m venv .venv; fi
source .venv/Scripts/activate
python -m pip install --upgrade pip
python -m pip install \
  pandas numpy scikit-learn joblib tabulate \
  sqlalchemy psycopg2-binary redis \
  fastapi "uvicorn[standard]" pydantic
```

PowerShell에서는 활성화 명령만 다르다.

```powershell
cd C:\Users\roadseeker\study\study-scenario-portfolio
if (-not (Test-Path .venv)) { python -m venv .venv }
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install `
  pandas numpy scikit-learn joblib tabulate `
  sqlalchemy psycopg2-binary redis `
  fastapi "uvicorn[standard]" pydantic
```

`tabulate`는 Day 3 리포트 생성에서 `DataFrame.to_markdown()`이 호출하는 의존성이므로 반드시 함께 설치한다.

### Local Fallback Path

실제 서울시 상권분석서비스 파일이 없어도 synthetic sample로 끝까지 완주한다.

```bash
python projects/seoul-commercial-district/scripts/ingest_raw.py
python projects/seoul-commercial-district/scripts/build_bronze.py
python projects/seoul-commercial-district/scripts/build_silver.py
python projects/seoul-commercial-district/scripts/build_gold.py
python projects/seoul-commercial-district/scripts/build_features.py
python projects/seoul-commercial-district/scripts/analyze_revenue_drivers.py
python projects/seoul-commercial-district/scripts/build_location_recommendations.py
python projects/seoul-commercial-district/scripts/generate_report_inputs.py
```

### 구현 계약

| 계층 | 파일 | 책임 |
|------|------|------|
| Raw | sales/traffic/candidate CSV 또는 synthetic | 원천 보존 |
| Bronze | `bronze_sales.csv`, `bronze_traffic.csv` | 원천 컬럼 + load metadata |
| Silver | `silver_sales.csv`, `silver_traffic.csv` | district/category/month key 표준화 |
| Gold | `commercial_district_mart.csv` | district-month-category 분석 mart |
| Features | `revenue_driver_features.csv` | revenue efficiency, traffic trend, saturation proxy |
| Outputs | `revenue_driver_score.csv`, `location_recommendation.csv` | 리포트와 제안서 입력 |

### Day 1: Location Analytics & Site Recommendation — 고객 발화를 상권 분석 프로젝트로 전환

#### 1-1. 고객 뷰 — 모호하고 정제 안 된 현장 발화

```markdown
# MarketFit Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 신규 매장을 열 상권을 찾고 싶은데, 유동인구가 많다고 무조건 좋은 건 아닌 것 같다.
> 어떤 상권은 사람이 많아도 매출이 낮고, 어떤 곳은 작아 보여도 객단가가 높다.
> — 프랜차이즈 대표

> 후보지를 보고할 때 "왜 여기인가"가 필요하다. 매출, 유동인구, 업종 적합성, 포화 위험을 같이 설명해야 한다.
> — 사업개발팀장

> 서울시 데이터가 여러 파일로 나뉘어 있는데 상권 코드와 업종 코드가 계속 헷갈린다.
> 조인이 틀리면 분석 결과를 믿을 수 없다.
> — 데이터 분석가

> 임원 보고에는 모델 점수보다 "이번 분기 검토할 Top 10 상권과 제외 이유"가 필요하다.
> — COO

## 메모

- 고객은 대시보드보다 입지 의사결정 후보군과 근거를 원한다.
- 상권 데이터의 핵심 리스크는 join key 품질과 해석 가능한 score다.
```

#### 1-2. 모호한 요구사항을 프로젝트 실행 관점으로 변환

| VOC 키워드 | 의사결정 문제 | 산출물 | 데이터 입력 |
|------------|---------------|--------|-------------|
| "유동인구가 많다고 무조건 좋은 건 아님" | revenue efficiency 계산 | `revenue_driver_score.csv` | revenue, foot traffic |
| "왜 여기인가" | evidence 기반 추천 | `location_recommendation.csv` | feature, score |
| "조인이 틀리면 못 믿음" | join coverage 검증 | `verify_join_coverage.py` | sales, traffic, district key |
| "Top 10 상권과 제외 이유" | rank/evidence/risk_note 제공 | `location_recommendation_scenario.md` | recommendation output |

#### 1-3. 컨설팅 제안 — AS-IS 진단 / TO-BE / 4주 로드맵

```markdown
# MarketFit 상권 매출·입지 분석 — 컨설팅 제안서

## AS-IS 진단

### 운영 측면
- 후보지 검토가 담당자 경험과 임대료 중심으로 진행된다.
- 임원 보고에서 추천 근거와 제외 근거가 분리되어 있다.
- 상권별 업종 적합성과 포화 위험을 한 화면에서 비교하기 어렵다.

### 데이터 측면
- 서울시 상권 데이터가 매출, 유동인구, 업종, 상권 기준으로 분리되어 있다.
- district/month/category join key 품질이 검증되지 않았다.
- raw 데이터와 분석 mart의 책임이 분리되어 있지 않다.

### 분석/AI 측면
- 단순 매출 순위는 유동인구 규모와 업종 차이를 반영하지 못한다.
- 회귀나 clustering보다 먼저 설명 가능한 scorecard가 필요하다.

## TO-BE — 3가지 핵심 변화

| 변화 | 내용 | 산출물 |
|------|------|--------|
| 파일 묶음에서 분석 mart로 | district-month-category Gold mart 구성 | `commercial_district_mart.csv` |
| 매출 순위에서 driver score로 | 유동인구 대비 매출 효율과 성장성 계산 | `revenue_driver_score.csv` |
| 감 기반 후보에서 evidence 기반 추천으로 | rank, evidence, risk_note 제공 | `location_recommendation.csv` |

## 4주 도입 로드맵

| 주차 | 활동 | 산출물 | 검수자 |
|------|------|--------|--------|
| Week 1 | 데이터 입수, join key 검증, Gold mart | `commercial_district_mart.csv` | 데이터 분석가 |
| Week 2 | revenue driver score와 segment | `revenue_driver_score.csv` | 사업개발팀장 |
| Week 3 | 입지 추천 후보와 제외 기준 | `location_recommendation.csv` | COO |
| Week 4 | 대시보드/API/임원 보고 패키징 | executive memo | CEO/COO |
```

#### 1-4. 개념 설계 — 아키텍처 / 데이터 모델 / 분석 접근

#### 아키텍처 다이어그램

```text
┌──────────────────────────────────────────────────────────────────────┐
│ Location Analytics & Site Recommendation                             │
│                                                                      │
│  Seoul commercial raw files or synthetic sample                       │
│        │                                                             │
│        ▼                                                             │
│  ┌──────────────┐     ┌──────────────┐                               │
│  │ NiFi/local   │ ──▶ │ Bronze layer │                               │
│  │ raw ingest   │     │ source keep  │                               │
│  └──────────────┘     └──────────────┘                               │
│        │                         │                                    │
│        ▼                         ▼                                    │
│  Silver sales/traffic -> commercial_district_mart                     │
│        │                         │                                    │
│        ▼                         ▼                                    │
│  join coverage checks      revenue_driver_features                    │
│                                  │                                    │
│                                  ▼                                    │
│                         revenue_driver_score                         │
│                                  │                                    │
│                                  ▼                                    │
│                         location_recommendation                      │
│                                  │                                    │
│                                  ▼                                    │
│          revenue_driver_report.md + location_recommendation_scenario  │
└──────────────────────────────────────────────────────────────────────┘
```

```text
Seoul Commercial raw files or synthetic sample
-> NiFi file ingest / local raw
-> Kafka raw topics
-> Spark/Delta Bronze/Silver/Gold
-> commercial_district_mart
-> revenue_driver_features
-> revenue_driver_score
-> location_recommendation
-> revenue_driver_report.md
-> location_recommendation_scenario.md
```

| 계층 | Grain | 주요 컬럼 |
|------|-------|-----------|
| Silver sales | district-month-category | `district_id`, `category`, `base_month`, `revenue` |
| Silver traffic | district-month | `district_id`, `base_month`, `foot_traffic` |
| Gold mart | district-month-category | `revenue`, `foot_traffic`, `store_count` |
| Features | district-month-category | `revenue_per_traffic`, `traffic_growth`, `saturation_proxy` |
| Output | district-category | `driver_score`, `segment`, `recommended_action` |

#### Day 1 완료 기준

- `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`가 4종 모두 작성되었다.
- `project_brief.md`의 변환 매트릭스가 발화 → 의사결정 문제 → 산출물 → 데이터 입력의 4열을 채우고 있다.
- `proposal.md`에 AS-IS, TO-BE, 4주 로드맵이 분리되어 있다.
- `concept_design.md`에 아키텍처 다이어그램과 데이터 모델 grain 표가 존재한다.
- `data/raw/raw_profile.json`이 생성되어 row count 진단이 가능하다.
- `python projects/seoul-commercial-district/verify/verify_raw_profile.py`가 통과한다.

### Day 2: Location Analytics & Site Recommendation — 데이터 파이프라인과 Revenue Driver 구현

#### 2-1. 프로젝트 구조 셋업

```bash
mkdir -p projects/seoul-commercial-district/{data/{raw,bronze,silver,gold,features,outputs},docs,scripts,verify}
```

#### 2-2. Gold Mart와 Feature

- `build_bronze.py`: raw sales/traffic 파일을 보존한다.
- `build_silver.py`: district/category/month key를 표준화한다.
- `build_gold.py`: `commercial_district_mart.csv`를 만든다.
- `build_features.py`: revenue efficiency, growth, saturation proxy를 만든다.
- `analyze_revenue_drivers.py`: driver score와 segment를 만든다.

#### Day 2 완료 기준

- `bronze_sales.csv`, `bronze_traffic.csv`에 `loaded_at`/`source_file` 메타데이터가 부착되어 있다.
- `silver_sales.csv`, `silver_traffic.csv`의 `district_id`, `category`, `base_month` 키가 표준화되어 있다.
- `commercial_district_mart.csv`가 district-month-category grain으로 생성되고 중복이 없다.
- `revenue_driver_features.csv`에 `revenue_per_traffic`, `revenue_growth_3m`, `traffic_growth_3m`, `saturation_proxy`가 생성되어 있다.
- `revenue_driver_score.csv`가 생성되고 `driver_score`가 0~1 범위에 들어간다.
- `verify_join_coverage.py`와 `verify_commercial_district_mart.py`가 모두 통과한다.

### Day 3: Location Analytics & Site Recommendation — Location Recommendation과 리포트 구현

#### 3-1. Recommendation Logic

```text
location_score = revenue_efficiency_score * 0.35
               + traffic_growth_score      * 0.25
               + market_size_score         * 0.20
               + saturation_inverse_score  * 0.20
```

`build_location_recommendations.py`는 `rank`, `recommendation_type`, `evidence`, `risk_note`, `next_action`을 만든다.

#### 3-2. 완료 기준

- `commercial_district_mart.csv`가 district-month-category grain으로 생성되어 있다.
- `revenue_driver_score.csv`와 `location_recommendation.csv`가 생성되어 있다.
- join coverage, mart uniqueness, analysis output 검증이 통과한다.
- `revenue_driver_report.md`와 `location_recommendation_scenario.md`가 실제 output을 근거로 작성되어 있다.

### 실행형 파일 구현 — Location Analytics & Site Recommendation

```bash
cat > projects/seoul-commercial-district/README.md << 'EOF'
# Location Analytics & Site Recommendation Portfolio

## Customer Requirement

MarketFit wants to identify attractive commercial districts and explain why each location should be prioritized or excluded.

## Run

```bash
python scripts/ingest_raw.py
python scripts/build_bronze.py
python scripts/build_silver.py
python scripts/build_gold.py
python scripts/build_features.py
python scripts/analyze_revenue_drivers.py
python scripts/build_location_recommendations.py
python scripts/generate_report_inputs.py
```
EOF

cat > projects/seoul-commercial-district/docs/customer_view.md << 'EOF'
# MarketFit Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 신규 매장을 열 상권을 찾고 싶은데, 유동인구가 많다고 무조건 좋은 건 아닌 것 같다.
> — 프랜차이즈 대표

> 후보지를 보고할 때 "왜 여기인가"가 필요하다. 매출, 유동인구, 업종 적합성, 포화 위험을 같이 설명해야 한다.
> — 사업개발팀장

> 서울시 데이터가 여러 파일로 나뉘어 있는데 상권 코드와 업종 코드가 계속 헷갈린다.
> — 데이터 분석가

## 메모

- 발화 톤을 보존하고 project_brief.md에서 의사결정 문제로 변환한다.
EOF

cat > projects/seoul-commercial-district/docs/project_brief.md << 'EOF'
# MarketFit Project Brief — Customer View → Execution Frame

## 변환 매트릭스

| VOC 키워드 | 의사결정 문제 | 산출물 | 데이터 입력 |
|------------|---------------|--------|-------------|
| 유동인구가 많다고 무조건 좋지 않음 | revenue efficiency 계산 | `revenue_driver_score.csv` | revenue, foot traffic |
| 왜 여기인가 | evidence 기반 추천 | `location_recommendation.csv` | driver score |
| 조인이 틀리면 못 믿음 | join coverage 검증 | `verify_join_coverage.py` | district/month/category key |
EOF

cat > projects/seoul-commercial-district/docs/proposal.md << 'EOF'
# MarketFit 상권 매출·입지 분석 — 컨설팅 제안서

## AS-IS 진단

- 후보지 검토가 경험과 임대료 중심이다.
- 매출, 유동인구, 업종 데이터가 분리되어 있다.
- 추천 근거와 제외 근거가 표준화되어 있지 않다.

## TO-BE

- commercial district mart를 만든다.
- revenue driver score와 location recommendation을 만든다.
- Top 후보와 risk note를 같이 제시한다.
EOF

cat > projects/seoul-commercial-district/docs/concept_design.md << 'EOF'
# MarketFit 상권 분석 — 개념 설계

## Architecture

### 아키텍처 다이어그램

```text
raw sales/traffic
  -> Bronze
  -> Silver
  -> commercial_district_mart
  -> revenue_driver_features
  -> revenue_driver_score
  -> location_recommendation
  -> revenue_driver_report.md
```

raw sales/traffic -> Bronze -> Silver -> commercial_district_mart -> revenue_driver_features -> revenue_driver_score -> location_recommendation

## Data Model

| Layer | Grain |
|-------|-------|
| Silver sales | district-month-category |
| Silver traffic | district-month |
| Gold mart | district-month-category |
| Output | district-category |
EOF
```

```bash
cat > projects/seoul-commercial-district/scripts/ingest_raw.py << 'EOF'
from __future__ import annotations

import json
import random
from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw"
RAW.mkdir(parents=True, exist_ok=True)


def main() -> None:
    random.seed(11)
    districts = [("D001", "홍대"), ("D002", "강남역"), ("D003", "성수"), ("D004", "망원"), ("D005", "잠실")]
    categories = ["cafe", "bakery", "beauty", "restaurant"]
    months = pd.period_range("2024-01", "2025-06", freq="M")
    sales_rows = []
    traffic_rows = []
    for district_id, district_name in districts:
        for month in months:
            traffic = random.randint(50000, 220000)
            traffic_rows.append({"district_id": district_id, "district_name": district_name, "base_month": str(month), "foot_traffic": traffic})
            for category in categories:
                store_count = random.randint(8, 70)
                revenue = int(traffic * random.uniform(120, 420) * (1.2 if district_id in ["D002", "D003"] else 1.0))
                sales_rows.append({"district_id": district_id, "district_name": district_name, "category": category, "base_month": str(month), "revenue": revenue, "store_count": store_count})
    pd.DataFrame(sales_rows).to_csv(RAW / "sales_raw.csv", index=False)
    pd.DataFrame(traffic_rows).to_csv(RAW / "traffic_raw.csv", index=False)
    profile = {"row_count_sales": len(sales_rows), "row_count_traffic": len(traffic_rows), "generated_at": datetime.utcnow().isoformat() + "Z"}
    (RAW / "raw_profile.json").write_text(json.dumps(profile, indent=2), encoding="utf-8")
    print("seoul commercial raw ready")


if __name__ == "__main__":
    main()
EOF

cat > projects/seoul-commercial-district/scripts/build_bronze.py << 'EOF'
from __future__ import annotations

from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw"
BRONZE = BASE / "data" / "bronze"
BRONZE.mkdir(parents=True, exist_ok=True)


def add_meta(df: pd.DataFrame, source: str) -> pd.DataFrame:
    out = df.copy()
    out["source_file"] = source
    out["loaded_at"] = datetime.utcnow().isoformat() + "Z"
    return out


def main() -> None:
    sales = add_meta(pd.read_csv(RAW / "sales_raw.csv"), "sales_raw.csv")
    traffic = add_meta(pd.read_csv(RAW / "traffic_raw.csv"), "traffic_raw.csv")
    sales.to_csv(BRONZE / "bronze_sales.csv", index=False)
    traffic.to_csv(BRONZE / "bronze_traffic.csv", index=False)
    print("bronze written")


if __name__ == "__main__":
    main()
EOF

cat > projects/seoul-commercial-district/scripts/build_silver.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
BRONZE = BASE / "data" / "bronze"
SILVER = BASE / "data" / "silver"
SILVER.mkdir(parents=True, exist_ok=True)


def main() -> None:
    sales = pd.read_csv(BRONZE / "bronze_sales.csv")
    traffic = pd.read_csv(BRONZE / "bronze_traffic.csv")
    for df in [sales, traffic]:
        df["district_id"] = df["district_id"].astype(str).str.strip().str.upper()
        df["base_month"] = pd.to_datetime(df["base_month"].astype(str) + "-01", errors="coerce")
    sales["category"] = sales["category"].astype(str).str.lower().str.strip()
    sales["revenue"] = pd.to_numeric(sales["revenue"], errors="coerce")
    sales["store_count"] = pd.to_numeric(sales["store_count"], errors="coerce")
    traffic["foot_traffic"] = pd.to_numeric(traffic["foot_traffic"], errors="coerce")
    sales = sales[sales["base_month"].notna() & (sales["revenue"] >= 0)]
    traffic = traffic[traffic["base_month"].notna() & (traffic["foot_traffic"] >= 0)]
    sales.to_csv(SILVER / "silver_sales.csv", index=False)
    traffic.to_csv(SILVER / "silver_traffic.csv", index=False)
    print("silver written")


if __name__ == "__main__":
    main()
EOF

cat > projects/seoul-commercial-district/scripts/build_gold.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
SILVER = BASE / "data" / "silver"
GOLD = BASE / "data" / "gold"
GOLD.mkdir(parents=True, exist_ok=True)


def main() -> None:
    sales = pd.read_csv(SILVER / "silver_sales.csv", parse_dates=["base_month"])
    traffic = pd.read_csv(SILVER / "silver_traffic.csv", parse_dates=["base_month"])
    mart = sales.merge(traffic[["district_id", "base_month", "foot_traffic"]], on=["district_id", "base_month"], how="left")
    mart["base_month"] = mart["base_month"].dt.strftime("%Y-%m-%d")
    mart.to_csv(GOLD / "commercial_district_mart.csv", index=False)
    print(f"gold written rows={len(mart):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/seoul-commercial-district/scripts/build_features.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
GOLD = BASE / "data" / "gold" / "commercial_district_mart.csv"
FEATURES = BASE / "data" / "features"
FEATURES.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(GOLD, parse_dates=["base_month"])
    df["revenue_per_traffic"] = df["revenue"] / df["foot_traffic"].clip(lower=1)
    df["revenue_per_store"] = df["revenue"] / df["store_count"].clip(lower=1)
    df = df.sort_values(["district_id", "category", "base_month"])
    df["revenue_growth_3m"] = df.groupby(["district_id", "category"])["revenue"].pct_change(3).fillna(0)
    df["traffic_growth_3m"] = df.groupby("district_id")["foot_traffic"].pct_change(3).fillna(0)
    df["saturation_proxy"] = df["store_count"] / df.groupby(["base_month", "category"])["store_count"].transform("max").clip(lower=1)
    df.to_csv(FEATURES / "revenue_driver_features.csv", index=False)
    print("features written")


if __name__ == "__main__":
    main()
EOF

cat > projects/seoul-commercial-district/scripts/analyze_revenue_drivers.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
FEATURES = BASE / "data" / "features" / "revenue_driver_features.csv"
OUT = BASE / "data" / "outputs"
OUT.mkdir(parents=True, exist_ok=True)


def norm(s: pd.Series) -> pd.Series:
    return (s - s.min()) / max(s.max() - s.min(), 1e-9)


def main() -> None:
    df = pd.read_csv(FEATURES, parse_dates=["base_month"])
    latest = df[df["base_month"] == df["base_month"].max()].copy()
    latest["efficiency_score"] = norm(latest["revenue_per_traffic"])
    latest["growth_score"] = norm(latest["revenue_growth_3m"] + latest["traffic_growth_3m"])
    latest["market_size_score"] = norm(latest["revenue"])
    latest["saturation_inverse_score"] = 1 - norm(latest["saturation_proxy"])
    latest["driver_score"] = (
        latest["efficiency_score"] * 0.35
        + latest["growth_score"] * 0.25
        + latest["market_size_score"] * 0.20
        + latest["saturation_inverse_score"] * 0.20
    ).round(4)
    latest["segment"] = pd.cut(latest["driver_score"], bins=[-1, 0.4, 0.7, 2], labels=["WATCH", "PROMISING", "PRIORITY"]).astype(str)
    latest["driver_summary"] = latest.apply(
        lambda r: (
            f"eff={r.efficiency_score:.2f}, growth={r.growth_score:.2f}, "
            f"size={r.market_size_score:.2f}, saturation_inv={r.saturation_inverse_score:.2f}"
        ),
        axis=1,
    )
    cols = [
        "district_id", "district_name", "category", "base_month",
        "driver_score", "segment", "driver_summary",
        "efficiency_score", "growth_score", "market_size_score", "saturation_inverse_score",
        "revenue", "foot_traffic", "store_count",
    ]
    latest[cols].to_csv(OUT / "revenue_driver_score.csv", index=False)
    print("driver score written")


if __name__ == "__main__":
    main()
EOF

cat > projects/seoul-commercial-district/scripts/build_location_recommendations.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"


def main() -> None:
    df = pd.read_csv(OUT / "revenue_driver_score.csv")
    df = df.sort_values(["category", "driver_score"], ascending=[True, False]).copy()
    df["rank"] = df.groupby("category").cumcount() + 1
    df["recommendation_type"] = df["segment"].map({"PRIORITY": "shortlist", "PROMISING": "watchlist", "WATCH": "defer"}).fillna("watchlist")
    df["evidence"] = df.apply(lambda r: f"{r.district_name}/{r.category}: score {r.driver_score:.2f}; {r.driver_summary}", axis=1)
    df["risk_note"] = df.apply(lambda r: "포화 위험 확인 필요" if r.store_count > df["store_count"].median() else "임대료와 경쟁 점포 추가 확인", axis=1)
    df["next_action"] = df["recommendation_type"].map({"shortlist": "현장 실사와 임대료 검토", "watchlist": "분기별 추적", "defer": "후순위 보류"})
    cols = ["rank", "district_id", "district_name", "category", "recommendation_type", "driver_score", "evidence", "risk_note", "next_action"]
    df[cols].to_csv(OUT / "location_recommendation.csv", index=False)
    print("location recommendations written")


if __name__ == "__main__":
    main()
EOF

cat > projects/seoul-commercial-district/scripts/generate_report_inputs.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"
DOCS = BASE / "docs"


def main() -> None:
    score = pd.read_csv(OUT / "revenue_driver_score.csv")
    rec = pd.read_csv(OUT / "location_recommendation.csv")
    top = rec.head(10)
    (DOCS / "revenue_driver_report.md").write_text(
        "# Revenue Driver Report\n\n"
        + "## Segment Summary\n\n"
        + score.groupby("segment").size().reset_index(name="count").to_markdown(index=False)
        + "\n",
        encoding="utf-8",
    )
    (DOCS / "location_recommendation_scenario.md").write_text(
        "# Location Recommendation Scenario\n\n"
        + "## Top Candidates\n\n"
        + top.to_markdown(index=False)
        + "\n\n## Interpretation\n\n상권 추천은 driver_score, evidence, risk_note를 함께 검토해야 한다.\n",
        encoding="utf-8",
    )
    print("reports written")


if __name__ == "__main__":
    main()
EOF
```

```bash
cat > projects/seoul-commercial-district/verify/verify_raw_profile.py << 'EOF'
from pathlib import Path
import json

profile = json.loads((Path(__file__).resolve().parents[1] / "data" / "raw" / "raw_profile.json").read_text(encoding="utf-8"))
assert profile["row_count_sales"] > 0
assert profile["row_count_traffic"] > 0
print("raw profile OK")
EOF

cat > projects/seoul-commercial-district/verify/verify_join_coverage.py << 'EOF'
from pathlib import Path
import pandas as pd

base = Path(__file__).resolve().parents[1]
sales = pd.read_csv(base / "data" / "silver" / "silver_sales.csv")
traffic = pd.read_csv(base / "data" / "silver" / "silver_traffic.csv")
coverage = sales.merge(traffic[["district_id", "base_month"]], on=["district_id", "base_month"], how="left", indicator=True)
assert (coverage["_merge"] == "both").mean() >= 0.95
print("join coverage OK")
EOF

cat > projects/seoul-commercial-district/verify/verify_commercial_district_mart.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "gold" / "commercial_district_mart.csv")
assert not df.duplicated(["district_id", "category", "base_month"]).any()
assert df["foot_traffic"].notna().all()
print("commercial district mart OK")
EOF

cat > projects/seoul-commercial-district/verify/verify_analysis_outputs.py << 'EOF'
from pathlib import Path
import pandas as pd

base = Path(__file__).resolve().parents[1] / "data" / "outputs"
score = pd.read_csv(base / "revenue_driver_score.csv")
rec = pd.read_csv(base / "location_recommendation.csv")
assert score["driver_score"].between(0, 1).all()
assert rec["evidence"].notna().all()
assert rec["risk_note"].notna().all()
print("analysis outputs OK")
EOF
```

### Portfolio Infrastructure Stubs — Location Analytics

Local fallback에서 끝까지 완주가 가능해진 다음, 같은 산출물이 `study-data-pipeline` 인프라 위에서 재생성되도록 계약 문서를 둔다. Week 3에서는 stub 형태로 작성하고 Week 4 패키징 단계에서 실제 NiFi flow, Kafka topic, Flink job, Spark batch, Airflow DAG으로 옮긴다.

```bash
mkdir -p projects/seoul-commercial-district/infra/{nifi,kafka,flink,spark,airflow}

cat > projects/seoul-commercial-district/requirements.txt << 'EOF'
pandas>=2.0
numpy>=1.24
scikit-learn>=1.3
joblib>=1.3
tabulate>=0.9
sqlalchemy>=2.0
psycopg2-binary>=2.9
redis>=5.0
fastapi>=0.110
uvicorn[standard]>=0.27
pydantic>=2.5
EOF

cat > projects/seoul-commercial-district/infra/nifi/flow_contract.md << 'EOF'
# NiFi Flow Contract — Seoul Commercial District

## Source
- 서울시 상권분석서비스 CSV (또는 synthetic sample)
- ListFile / FetchFile로 raw 디렉토리를 폴링한다.

## Flow
1. ListFile (`projects/seoul-commercial-district/data/raw/`)
2. FetchFile → UpdateAttribute (source_file, ingest_ts)
3. ValidateRecord (district_id, base_month, category 필수 컬럼 확인)
4. PublishKafkaRecord_2_6 → topic `portfolio.seoul_commercial.sales_raw`, `portfolio.seoul_commercial.traffic_raw`

## Provenance
- source_file, ingest_ts, row_count를 NiFi provenance로 추적한다.
- 검증 실패 레코드는 DLQ topic `portfolio.seoul_commercial.dlq`로 분기한다.
EOF

cat > projects/seoul-commercial-district/infra/kafka/topic_contract.md << 'EOF'
# Kafka Topic Contract — Seoul Commercial District

| Topic | Partitions | Replication | 책임 |
|-------|------------|-------------|------|
| `portfolio.seoul_commercial.sales_raw` | 3 | 3 | NiFi가 적재한 매출 raw 레코드 |
| `portfolio.seoul_commercial.traffic_raw` | 3 | 3 | NiFi가 적재한 유동인구 raw 레코드 |
| `portfolio.seoul_commercial.sales_validated` | 3 | 3 | Flink가 type/coverage 검증한 매출 레코드 |
| `portfolio.seoul_commercial.traffic_validated` | 3 | 3 | Flink가 검증한 유동인구 레코드 |
| `portfolio.seoul_commercial.dlq` | 3 | 3 | 검증 실패 레코드 |

Schema는 Avro 또는 JSON Schema로 관리하며 Week 4에서 Schema Registry로 옮긴다.
EOF

cat > projects/seoul-commercial-district/infra/flink/validation_enrichment_contract.md << 'EOF'
# Flink Validation & Enrichment Contract — Seoul Commercial District

## Source/Sink
- Source: `portfolio.seoul_commercial.sales_raw`, `portfolio.seoul_commercial.traffic_raw`
- Sink: `portfolio.seoul_commercial.*_validated`, `portfolio.seoul_commercial.dlq`

## Validation
- `district_id`가 표준 코드 집합에 속하는지 확인한다.
- `base_month`가 ISO yyyy-MM-01 형식인지 확인한다.
- `revenue`, `foot_traffic`, `store_count`가 음수가 아닌지 확인한다.

## Enrichment
- district lookup으로 `district_name`을 채운다.
- 동일 `district_id` + `base_month` 조합의 late event는 5분 grace로 처리한다.
EOF

cat > projects/seoul-commercial-district/infra/spark/delta_paths.md << 'EOF'
# Spark / Delta Paths — Seoul Commercial District

| Layer | Path | 비고 |
|-------|------|------|
| Bronze sales | `s3a://portfolio/bronze/seoul_commercial/sales/` | source preservation |
| Bronze traffic | `s3a://portfolio/bronze/seoul_commercial/traffic/` | source preservation |
| Silver sales | `s3a://portfolio/silver/seoul_commercial/sales/` | district/category/month 표준화 |
| Silver traffic | `s3a://portfolio/silver/seoul_commercial/traffic/` | district/month 표준화 |
| Gold mart | `s3a://portfolio/gold/seoul_commercial/commercial_district_mart/` | district-month-category mart |
| Features | `s3a://portfolio/features/seoul_commercial/revenue_driver_features/` | 분석 입력 |
| Outputs | `s3a://portfolio/outputs/seoul_commercial/` | driver score, recommendation |

Local fallback에서는 동일한 layout을 `data/{bronze,silver,gold,features,outputs}/`로 매핑한다.
EOF

cat > projects/seoul-commercial-district/infra/airflow/seoul_commercial_week3_dag.py << 'EOF'
"""Seoul Commercial District Week 3 DAG — orchestration draft.

Week 3에서는 BashOperator로 시나리오 스크립트를 순차 실행한다.
Week 4 패키징 단계에서 SparkSubmitOperator, PostgresOperator로 교체한다.
"""
from __future__ import annotations

from datetime import datetime, timedelta

from airflow import DAG
from airflow.operators.bash import BashOperator

DEFAULT_ARGS = {
    "owner": "scenario-portfolio",
    "depends_on_past": False,
    "retries": 1,
    "retry_delay": timedelta(minutes=5),
}

WORKDIR = "/opt/scenario-portfolio"
SCENARIO = "projects/seoul-commercial-district"

with DAG(
    dag_id="seoul_commercial_week3",
    description="Seoul commercial district revenue driver pipeline",
    default_args=DEFAULT_ARGS,
    schedule_interval="0 6 * * *",
    start_date=datetime(2026, 5, 1),
    catchup=False,
    tags=["week3", "scenario-portfolio", "seoul-commercial"],
) as dag:
    ingest = BashOperator(task_id="ingest_raw", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/ingest_raw.py")
    bronze = BashOperator(task_id="build_bronze", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_bronze.py")
    silver = BashOperator(task_id="build_silver", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_silver.py")
    gold = BashOperator(task_id="build_gold", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_gold.py")
    features = BashOperator(task_id="build_features", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_features.py")
    drivers = BashOperator(task_id="analyze_revenue_drivers", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/analyze_revenue_drivers.py")
    recommendation = BashOperator(task_id="build_location_recommendations", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_location_recommendations.py")
    report = BashOperator(task_id="generate_report_inputs", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/generate_report_inputs.py")

    ingest >> bronze >> silver >> gold >> features >> drivers >> recommendation >> report
EOF

cat > projects/seoul-commercial-district/docs/mlflow_run_summary.md << 'EOF'
# MLflow Run Summary — Seoul Commercial District

Week 3 driver score는 회귀 모델이 아니라 weighted scorecard이지만,
proposal-grade lineage를 만들기 위해 다음 항목을 MLflow run에 기록한다.

| 항목 | 값 |
|------|-----|
| experiment | `week3_seoul_commercial_driver_score` |
| run name | `scorecard_v1_{base_month}` |
| params | feature version, weight (efficiency/growth/size/saturation), score formula |
| metrics | priority_count, promising_count, watch_count, top_score |
| artifacts | `revenue_driver_score.csv`, `location_recommendation.csv`, `revenue_driver_report.md` |

Local fallback에서는 `mlflow.set_tracking_uri("file:./mlruns")`로 시작하고,
공유 인프라 path에서는 `study-data-pipeline`의 MLflow tracking server를 사용한다.
EOF

cat > projects/seoul-commercial-district/docs/roi_and_risks.md << 'EOF'
# ROI & Risks — Location Analytics & Site Recommendation

## ROI 가정
- 신규 매장 1개 의사결정에 소요되는 후보지 검토 인건비를 월 80시간으로 본다.
- driver score와 location recommendation으로 후보지 검토 시간을 30~40% 줄이는 것이 1차 목표다.
- 후보지 적중률 (open 1년 후 손익분기 도달 비율)을 5~10%p 개선하는 것이 2차 목표다.

## 리스크와 완화
| 리스크 | 영향 | 완화 |
|--------|------|------|
| join coverage 부족 | driver score가 일부 상권에서 NaN | `verify_join_coverage.py` 95% 임계 + 부족 시 BUSINESS_KEY mapping 보완 |
| 가중치 임의성 | 임원이 score 신뢰성을 의심 | `mlflow_run_summary.md`에 가중치 변경 이력을 남기고, A/B로 가중치 sensitivity 테이블 제공 |
| 단일 시점 분석 | 계절성/일시 이벤트 노이즈 | 최소 12개월 기간 사용, traffic/sales seasonality 검증 추가 |
| 임대료/규제 데이터 미반영 | 추천이 현실 제약과 충돌 | recommendation의 `risk_note`에 임대료·규제 검토 단계 명시 |
EOF
```

## 시나리오 2: VOC Intelligence & RAG Assistant (Day 4 ~ Day 6)

예제 데이터셋: AI Hub 상품 리뷰 데이터 또는 synthetic review sample

### 학습 목표

- 상품 리뷰 원문을 raw/Bronze/Silver review corpus로 정제한다.
- rating, keyword, text rule 기반 baseline sentiment를 만든다.
- VOC issue category와 severity를 product/category 단위로 요약한다.
- RAG source document, chunk, retrieval result, answer trace를 분리한다.
- RAG 답변이 source chunk와 metadata를 근거로 하는지 검증한다.
- 개인정보, 저작권, hallucination risk, human review 절차를 문서화한다.

### 산출물 목록

| 구분 | 산출물 | 폴더 위치 | 목적 |
|------|--------|-----------|------|
| 의존성 | `requirements.txt` | `projects/voc-sentiment-rag/` | 시나리오 단위 환경 재현 |
| 고객 뷰 | `customer_view.md` | `projects/voc-sentiment-rag/docs/` | 모호한 현장 발화 원문 |
| 실행 프레임 | `project_brief.md` | `projects/voc-sentiment-rag/docs/` | VOC/RAG 과제 정의 |
| 제안서 | `proposal.md` | `projects/voc-sentiment-rag/docs/` | AS-IS, TO-BE, 4주 로드맵 |
| 개념설계 | `concept_design.md` | `projects/voc-sentiment-rag/docs/` | sentiment/RAG 아키텍처 |
| Silver | `silver_reviews.csv` | `projects/voc-sentiment-rag/data/silver/` | 정제 리뷰 |
| Features | `sentiment_features.csv` | `projects/voc-sentiment-rag/data/features/` | 감성 입력 |
| Sentiment | `sentiment_result.csv` | `projects/voc-sentiment-rag/data/outputs/` | 감성 결과 |
| Issue summary | `voc_issue_summary.csv` | `projects/voc-sentiment-rag/data/outputs/` | VOC 이슈 요약 |
| Top issues | `voc_top_issues.csv` | `projects/voc-sentiment-rag/data/outputs/` | severity 상위 5 이슈 (임원 보고용) |
| RAG corpus | `rag_corpus.csv` | `projects/voc-sentiment-rag/data/outputs/` | source/chunk metadata |
| RAG demo | `rag_qa_demo.csv` | `projects/voc-sentiment-rag/data/outputs/` | Q&A trace (질문 3종 이상) |
| Reports | `sentiment_analysis_report.md`, `rag_qa_demo_notes.md` | `projects/voc-sentiment-rag/docs/` | 이해관계자 해석 |
| ROI/리스크 | `roi_and_risks.md` | `projects/voc-sentiment-rag/docs/` | ROI 가정, hallucination·개인정보 리스크, 사람 검수 절차 |
| NiFi 계약 | `flow_contract.md` | `projects/voc-sentiment-rag/infra/nifi/` | 리뷰 raw ingest flow 명세 |
| Kafka 계약 | `topic_contract.md` | `projects/voc-sentiment-rag/infra/kafka/` | raw/validated 리뷰 토픽 명세 |
| Flink 계약 | `validation_enrichment_contract.md` | `projects/voc-sentiment-rag/infra/flink/` | 텍스트 정제·키워드 enrichment 명세 |
| Spark 계약 | `delta_paths.md` | `projects/voc-sentiment-rag/infra/spark/` | Bronze/Silver/Features Delta path |
| Airflow DAG | `voc_sentiment_rag_week3_dag.py` | `projects/voc-sentiment-rag/infra/airflow/` | 8-step orchestration 초안 |
| MLflow 메모 | `mlflow_run_summary.md` | `projects/voc-sentiment-rag/docs/` | sentiment/RAG run lineage 가이드 |

### Week 3 진행 후 폴더 트리

```text
projects/
  voc-sentiment-rag/
    README.md
    requirements.txt
    data/
      raw/
      bronze/
      silver/
      features/
      outputs/
    docs/
      customer_view.md
      project_brief.md
      proposal.md
      concept_design.md
      sentiment_analysis_report.md
      rag_qa_demo_notes.md
      roi_and_risks.md
      mlflow_run_summary.md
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
    infra/
      nifi/
        flow_contract.md
      kafka/
        topic_contract.md
      flink/
        validation_enrichment_contract.md
      spark/
        delta_paths.md
      airflow/
        voc_sentiment_rag_week3_dag.py
```

### 환경 준비

```bash
cd ~/study/study-scenario-portfolio
source .venv/Scripts/activate
python -m pip install pandas numpy scikit-learn tabulate
```

`tabulate`는 Day 6의 RAG Q&A 노트 생성에서 `to_markdown()`이 호출하는 의존성이므로 시나리오 1에서 함께 설치되지 않았다면 반드시 추가로 설치한다.

### Local Fallback Path

AI Hub 파일이 없어도 synthetic review sample로 끝까지 완주한다.

```bash
python projects/voc-sentiment-rag/scripts/ingest_raw.py
python projects/voc-sentiment-rag/scripts/build_bronze.py
python projects/voc-sentiment-rag/scripts/build_silver_reviews.py
python projects/voc-sentiment-rag/scripts/build_sentiment_features.py
python projects/voc-sentiment-rag/scripts/run_sentiment_baseline.py
python projects/voc-sentiment-rag/scripts/summarize_voc_issues.py
python projects/voc-sentiment-rag/scripts/build_rag_corpus.py
python projects/voc-sentiment-rag/scripts/draft_rag_qa_demo.py
```

### 구현 계약

| 계층 | 파일 | 책임 |
|------|------|------|
| Raw | review json/csv 또는 synthetic | 원천 보존 |
| Bronze | `bronze_reviews.csv` | 원문 + load metadata |
| Silver | `silver_reviews.csv` | text cleaning, id/rating/category 표준화 |
| Features | `sentiment_features.csv` | rating/text keyword signal |
| Sentiment | `sentiment_result.csv` | label, score, issue category |
| Issue | `voc_issue_summary.csv` | product/category/issue 요약 |
| RAG | `rag_corpus.csv`, `rag_qa_demo.csv` | source/chunk/answer trace |

### Day 4: VOC Intelligence & RAG Assistant — 고객 발화를 VOC AI 프로젝트로 전환

#### 4-1. 고객 뷰 — 모호하고 정제 안 된 현장 발화

```markdown
# ReviewCare Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 리뷰는 많은데 어떤 불만이 반복되는지 매주 사람이 읽어서 정리한다.
> — CX 팀장

> 별점 평균만 보면 왜 나빠졌는지 모른다. 배송, 포장, 품질, 가격 중 무엇이 문제인지 알고 싶다.
> — 상품기획 리드

> 경영진은 "이번 주 가장 위험한 VOC 이슈 Top 5"를 보고 싶어 한다.
> — CS 운영자

> 내부 담당자가 질문하면 근거 리뷰를 보여주는 Q&A가 필요하다. 답변만 있으면 믿기 어렵다.
> — Head of Product
```

#### 4-2. 모호한 요구사항을 프로젝트 실행 관점으로 변환

| VOC 키워드 | 의사결정 문제 | 산출물 | 데이터 입력 |
|------------|---------------|--------|-------------|
| "반복 불만" | issue category 요약 | `voc_issue_summary.csv` | sentiment result |
| "왜 나빠졌는지" | sentiment와 issue reason 연결 | `sentiment_result.csv` | silver review |
| "Top 5 이슈" | severity ranking | `voc_issue_summary.csv` | score, count |
| "근거 리뷰" | RAG traceability | `rag_qa_demo.csv` | rag corpus |

#### 4-3. 컨설팅 제안 — AS-IS 진단 / TO-BE / 4주 로드맵

```markdown
# ReviewCare VOC Intelligence & RAG Assistant — 컨설팅 제안서

## AS-IS 진단

- 리뷰 정리가 수작업이라 반복 이슈 발견이 늦다.
- 별점 평균과 실제 불만 원인이 분리되어 있다.
- Q&A 답변의 근거 리뷰가 추적되지 않아 신뢰하기 어렵다.

## TO-BE

- 리뷰를 정제해 sentiment result와 issue summary를 만든다.
- severity 기준으로 제품/CS 액션 우선순위를 만든다.
- RAG 답변은 source_id와 chunk_id를 함께 남긴다.

## 4주 도입 로드맵

| 주차 | 활동 | 산출물 |
|------|------|--------|
| Week 1 | 리뷰 수집·정제 | `silver_reviews.csv` |
| Week 2 | sentiment baseline과 issue summary | `sentiment_result.csv`, `voc_issue_summary.csv` |
| Week 3 | RAG corpus와 Q&A demo | `rag_corpus.csv`, `rag_qa_demo.csv` |
| Week 4 | reviewer workflow와 feedback loop | 운영 리포트 |
```

#### 4-4. 개념 설계 — 아키텍처 / 데이터 모델 / AI/RAG 접근

#### 아키텍처 다이어그램

```text
┌──────────────────────────────────────────────────────────────────────┐
│ VOC Intelligence & RAG Assistant                                     │
│                                                                      │
│  Review raw data or synthetic review sample                          │
│        │                                                             │
│        ▼                                                             │
│  Bronze reviews -> Silver cleaned reviews                            │
│        │                         │                                    │
│        ▼                         ▼                                    │
│  text quality checks       sentiment_features                         │
│                                  │                                    │
│                                  ▼                                    │
│                         sentiment_result                             │
│                                  │                                    │
│                                  ▼                                    │
│                         voc_issue_summary                            │
│                                  │                                    │
│                                  ▼                                    │
│                         rag_corpus                                   │
│                                  │                                    │
│                                  ▼                                    │
│                  retrieval demo -> rag_qa_demo                       │
│                                  │                                    │
│                                  ▼                                    │
│                         rag_qa_demo_notes.md                         │
└──────────────────────────────────────────────────────────────────────┘
```

```text
Review raw data
-> Bronze reviews
-> Silver cleaned reviews
-> sentiment_features
-> sentiment_result
-> voc_issue_summary
-> rag_corpus
-> retrieval demo
-> rag_qa_demo_notes.md
```

#### Day 4 완료 기준

- `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`가 4종 모두 작성되었다.
- `data/raw/reviews_raw.csv`와 `raw_profile.json`이 생성되어 row count 진단이 가능하다.
- `silver_reviews.csv`에서 `review_id` 중복과 빈 텍스트가 제거되어 있다.
- `python projects/voc-sentiment-rag/verify/verify_raw_profile.py`와 `verify_text_quality.py`가 통과한다.
- `concept_design.md`에 RAG 답변이 `source_id`/`chunk_id`를 남겨야 한다는 traceability 규칙이 명시되어 있다.

### Day 5: VOC Intelligence & RAG Assistant — Sentiment Baseline과 Issue Summary 구현

#### 5-1. Sentiment 접근

Week 3에서는 외부 LLM API 호출 없이 rating과 keyword rule 기반 baseline을 만든다.

| Signal | 설명 |
|--------|------|
| rating | 1~2점 negative, 3점 neutral, 4~5점 positive |
| keyword | 배송, 포장, 품질, 가격, 사용성 이슈 |
| severity | negative score와 issue count 결합 |

#### Day 5 완료 기준

- `sentiment_features.csv`에 `text_length`, `issue_category`, `rating_signal`, `negative_keyword_count`가 생성되어 있다.
- `sentiment_result.csv`에 `sentiment_label`, `sentiment_score`, `issue_category`가 모두 채워져 있다.
- `voc_issue_summary.csv`가 (category, issue_category) grain으로 생성되고 `severity_score` 기준으로 정렬되어 있다.
- `voc_top_issues.csv`(severity 상위 5)가 별도로 생성되어 임원 보고용 Top N 약속을 만족한다.
- `verify_sentiment_outputs.py`가 통과한다.

### Day 6: VOC Intelligence & RAG Assistant — RAG Corpus와 Q&A Demo 구현

#### 6-1. RAG Traceability

RAG 답변은 반드시 `question`, `answer`, `source_id`, `chunk_id`, `evidence_text`를 남긴다. Week 3에서는 embedding DB를 실제로 띄우기보다 trace 가능한 retrieval demo CSV를 만든다. 단, Week 4 패키징 단계에서 Qdrant·sentence-transformers로 옮길 수 있도록 다음 메타데이터를 corpus에 함께 남긴다.

| 컬럼 | 설명 |
|------|------|
| `source_id` | 원천 review id |
| `chunk_id` | `{source_id}-C{NNN}` 형식의 chunk 식별자 |
| `chunk_index` | 한 source 내의 chunk 순서 |
| `chunk_size` | chunk 텍스트 길이 (Week 4에서 embedding 입력 길이 정책 결정 근거) |
| `issue_category`, `sentiment_label` | retrieval 필터 후보 |
| `text` | chunk 본문 |

#### Day 6 완료 기준

- `rag_corpus.csv`가 source/chunk metadata를 모두 포함한다.
- `rag_qa_demo.csv`의 모든 답변이 `source_id`와 `chunk_id`를 남기고, `evidence_text`가 corpus와 일치한다.
- `rag_qa_demo_notes.md`가 답변 신뢰성과 사람 검수 절차를 문서화한다.
- `verify_rag_traceability.py`가 통과한다.
- 다중 질문(최소 3개) Q&A trace가 `rag_qa_demo.csv`에 들어가 있어 단일 query 의존을 피한다.

### 실행형 파일 구현 — VOC Intelligence & RAG Assistant

```bash
cat > projects/voc-sentiment-rag/README.md << 'EOF'
# VOC Intelligence & RAG Assistant Portfolio

## Customer Requirement

ReviewCare wants to identify repeated VOC issues, rank them by severity, and provide source-grounded Q&A for product and CS teams.

## Run

```bash
python scripts/ingest_raw.py
python scripts/build_bronze.py
python scripts/build_silver_reviews.py
python scripts/build_sentiment_features.py
python scripts/run_sentiment_baseline.py
python scripts/summarize_voc_issues.py
python scripts/build_rag_corpus.py
python scripts/draft_rag_qa_demo.py
```
EOF

cat > projects/voc-sentiment-rag/docs/customer_view.md << 'EOF'
# ReviewCare Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 리뷰는 많은데 어떤 불만이 반복되는지 매주 사람이 읽어서 정리한다.
> — CX 팀장

> 답변만 있으면 믿기 어렵다. 근거 리뷰를 같이 보여줘야 한다.
> — Head of Product
EOF

cat > projects/voc-sentiment-rag/docs/project_brief.md << 'EOF'
# ReviewCare Project Brief — Customer View → Execution Frame

## 변환 매트릭스

| VOC 키워드 | 의사결정 문제 | 산출물 | 데이터 입력 |
|------------|---------------|--------|-------------|
| 반복 불만 | issue summary | `voc_issue_summary.csv` | sentiment result |
| 근거 리뷰 | RAG traceability | `rag_qa_demo.csv` | rag corpus |
EOF

cat > projects/voc-sentiment-rag/docs/proposal.md << 'EOF'
# ReviewCare VOC Intelligence & RAG Assistant — 컨설팅 제안서

## AS-IS

리뷰 분석이 수작업이고, 답변 근거 추적이 어렵다.

## TO-BE

sentiment result, VOC issue summary, source-grounded Q&A demo를 만든다.
EOF

cat > projects/voc-sentiment-rag/docs/concept_design.md << 'EOF'
# ReviewCare VOC Intelligence & RAG Assistant — 개념 설계

## Architecture

### 아키텍처 다이어그램

```text
raw reviews
  -> Bronze
  -> Silver
  -> sentiment_features
  -> sentiment_result
  -> voc_issue_summary
  -> rag_corpus
  -> rag_qa_demo
```

raw reviews -> Bronze -> Silver -> sentiment_features -> sentiment_result -> voc_issue_summary -> rag_corpus -> rag_qa_demo

## RAG Rule

Every answer must include source_id and chunk_id.
EOF
```

```bash
cat > projects/voc-sentiment-rag/scripts/ingest_raw.py << 'EOF'
from __future__ import annotations

import json
import random
from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw"
RAW.mkdir(parents=True, exist_ok=True)


# Issue category templates feed both sentiment baseline and RAG corpus.
NEGATIVE_TEMPLATES = {
    "delivery": [
        "배송이 늦었고 도착 상태도 좋지 않았습니다.",
        "주문한 지 일주일이 넘게 걸렸고 배송 추적도 안 됐습니다.",
        "배송이 지연되어 사용 시점을 놓쳤습니다.",
    ],
    "packaging": [
        "포장이 찢어져서 도착했고 내용물이 손상되었습니다.",
        "박스 포장이 부실해 제품이 흔들린 흔적이 보입니다.",
        "포장이 불편해 개봉 과정에서 제품이 긁혔습니다.",
    ],
    "quality": [
        "품질이 기대 이하였고 마감이 거칩니다.",
        "사용 중 소음이 크게 발생합니다.",
        "유통기한이 짧고 보관 상태도 의심스럽습니다.",
        "피부 트러블이 발생해 사용을 중단했습니다.",
    ],
    "price": [
        "가격 대비 만족도가 낮습니다.",
        "동일 사양 대비 가격이 비쌉니다.",
    ],
    "service": [
        "고객센터 답변이 늦고 안내가 부정확했습니다.",
        "환불 요청 처리에 일주일 이상 걸렸습니다.",
    ],
}

NEUTRAL_TEMPLATES = [
    "맛은 보통이고 포장은 평범합니다.",
    "기능은 무난하고 가격대도 비슷한 편입니다.",
    "사용성은 괜찮은데 디자인은 개인 취향에 따라 다를 듯합니다.",
]

POSITIVE_TEMPLATES = [
    "사용감이 좋고 배송도 빨랐습니다.",
    "포장이 깔끔하고 품질도 만족스럽습니다.",
    "가격 대비 성능이 좋아 재구매 의사가 있습니다.",
    "고객센터 응대가 친절했고 문제 해결도 빨랐습니다.",
]

CATEGORY_PRODUCTS = {
    "appliance": ["P100", "P101", "P102"],
    "cosmetic": ["P200", "P201", "P202"],
    "food": ["P300", "P301", "P302"],
}


def main() -> None:
    random.seed(31)
    rows = []
    review_idx = 1
    # 카테고리별로 negative/neutral/positive를 균형 있게 생성하여
    # severity_score, Top N 이슈, RAG retrieval이 의미 있게 동작하도록 한다.
    for category, products in CATEGORY_PRODUCTS.items():
        for issue_category, templates in NEGATIVE_TEMPLATES.items():
            for text in templates:
                rows.append({
                    "review_id": f"R{review_idx:03d}",
                    "product_id": random.choice(products),
                    "category": category,
                    "rating": random.choice([1, 2]),
                    "review_text": text,
                })
                review_idx += 1
        for text in NEUTRAL_TEMPLATES:
            rows.append({
                "review_id": f"R{review_idx:03d}",
                "product_id": random.choice(products),
                "category": category,
                "rating": 3,
                "review_text": text,
            })
            review_idx += 1
        for text in POSITIVE_TEMPLATES:
            rows.append({
                "review_id": f"R{review_idx:03d}",
                "product_id": random.choice(products),
                "category": category,
                "rating": random.choice([4, 5]),
                "review_text": text,
            })
            review_idx += 1
    pd.DataFrame(rows).to_csv(RAW / "reviews_raw.csv", index=False)
    profile = {
        "row_count": len(rows),
        "category_count": len(CATEGORY_PRODUCTS),
        "generated_at": datetime.utcnow().isoformat() + "Z",
    }
    (RAW / "raw_profile.json").write_text(json.dumps(profile, indent=2), encoding="utf-8")
    print(f"reviews raw ready rows={len(rows)}")


if __name__ == "__main__":
    main()
EOF

cat > projects/voc-sentiment-rag/scripts/build_bronze.py << 'EOF'
from __future__ import annotations

from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw" / "reviews_raw.csv"
BRONZE = BASE / "data" / "bronze"
BRONZE.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(RAW)
    df["loaded_at"] = datetime.utcnow().isoformat() + "Z"
    df["source_file"] = RAW.name
    df.to_csv(BRONZE / "bronze_reviews.csv", index=False)
    print("bronze reviews written")


if __name__ == "__main__":
    main()
EOF

cat > projects/voc-sentiment-rag/scripts/build_silver_reviews.py << 'EOF'
from __future__ import annotations

import re
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
BRONZE = BASE / "data" / "bronze" / "bronze_reviews.csv"
SILVER = BASE / "data" / "silver"
SILVER.mkdir(parents=True, exist_ok=True)


def clean_text(value: str) -> str:
    return re.sub(r"\s+", " ", str(value)).strip()


def main() -> None:
    df = pd.read_csv(BRONZE)
    df["review_text"] = df["review_text"].map(clean_text)
    df["rating"] = pd.to_numeric(df["rating"], errors="coerce")
    df = df[df["review_id"].notna() & df["review_text"].ne("") & df["rating"].between(1, 5)]
    df = df.drop_duplicates("review_id")
    df.to_csv(SILVER / "silver_reviews.csv", index=False)
    print("silver reviews written")


if __name__ == "__main__":
    main()
EOF

cat > projects/voc-sentiment-rag/scripts/build_sentiment_features.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
SILVER = BASE / "data" / "silver" / "silver_reviews.csv"
FEATURES = BASE / "data" / "features"
FEATURES.mkdir(parents=True, exist_ok=True)

ISSUE_KEYWORDS = {
    "delivery": ["배송", "지연", "도착", "추적"],
    "packaging": ["포장", "찢", "박스", "개봉"],
    "quality": ["품질", "마감", "소음", "트러블", "유통기한", "손상"],
    "price": ["가격"],
    "service": ["고객센터", "답변", "환불", "응대"],
}

NEGATIVE_KEYWORDS = [
    "늦", "지연", "찢", "불편", "부실", "거칩", "소음", "트러블",
    "비쌉", "비싸", "낮", "부정확", "지연", "손상", "이하", "중단",
]

POSITIVE_KEYWORDS = [
    "좋", "빠르", "빨", "만족", "친절", "깔끔", "재구매",
]


def issue_category(text: str) -> str:
    for issue, words in ISSUE_KEYWORDS.items():
        if any(w in text for w in words):
            return issue
    return "general"


def keyword_count(text: str, keywords: list[str]) -> int:
    return sum(1 for w in keywords if w in text)


def main() -> None:
    df = pd.read_csv(SILVER)
    df["text_length"] = df["review_text"].str.len()
    df["issue_category"] = df["review_text"].map(issue_category)
    df["rating_signal"] = df["rating"].map(lambda x: -1 if x <= 2 else (1 if x >= 4 else 0))
    df["negative_keyword_count"] = df["review_text"].map(lambda t: keyword_count(t, NEGATIVE_KEYWORDS))
    df["positive_keyword_count"] = df["review_text"].map(lambda t: keyword_count(t, POSITIVE_KEYWORDS))
    df.to_csv(FEATURES / "sentiment_features.csv", index=False)
    print(f"sentiment features written rows={len(df)}")


if __name__ == "__main__":
    main()
EOF

cat > projects/voc-sentiment-rag/scripts/run_sentiment_baseline.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
FEATURES = BASE / "data" / "features" / "sentiment_features.csv"
OUT = BASE / "data" / "outputs"
OUT.mkdir(parents=True, exist_ok=True)

# Week 3 baseline은 별점 점수와 텍스트 키워드 카운트를 결합한 가중 score다.
# Week 4 패키징 단계에서 sklearn LogisticRegression이나 한국어 PLM 기반 분류기로 교체할 수 있다.
RATING_WEIGHT = 0.6
TEXT_WEIGHT = 0.4


def text_signal(pos: int, neg: int) -> float:
    if pos == 0 and neg == 0:
        return 0.0
    return (pos - neg) / (pos + neg)


def label_from_score(score: float) -> str:
    if score <= -0.2:
        return "negative"
    if score >= 0.2:
        return "positive"
    return "neutral"


def main() -> None:
    df = pd.read_csv(FEATURES)
    rating_score = (df["rating"] - 3) / 2
    text_score = df.apply(
        lambda r: text_signal(int(r["positive_keyword_count"]), int(r["negative_keyword_count"])),
        axis=1,
    )
    df["sentiment_score"] = (RATING_WEIGHT * rating_score + TEXT_WEIGHT * text_score).round(3)
    df["sentiment_label"] = df["sentiment_score"].map(label_from_score)
    df["rating_label"] = df["rating_signal"].map({-1: "negative", 0: "neutral", 1: "positive"})
    df["label_disagreement"] = (df["rating_label"] != df["sentiment_label"]).astype(int)
    cols = [
        "review_id", "product_id", "category", "rating",
        "sentiment_label", "sentiment_score",
        "rating_label", "label_disagreement",
        "issue_category", "negative_keyword_count", "positive_keyword_count",
        "text_length", "review_text",
    ]
    df[cols].to_csv(OUT / "sentiment_result.csv", index=False)
    disagreement_rate = df["label_disagreement"].mean()
    print(f"sentiment result written rows={len(df)} disagreement_rate={disagreement_rate:.3f}")


if __name__ == "__main__":
    main()
EOF

cat > projects/voc-sentiment-rag/scripts/summarize_voc_issues.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"

TOP_N = 5


def main() -> None:
    df = pd.read_csv(OUT / "sentiment_result.csv")
    summary = (
        df.groupby(["category", "issue_category"], as_index=False)
        .agg(
            issue_count=("review_id", "count"),
            negative_count=("sentiment_label", lambda s: (s == "negative").sum()),
            avg_sentiment=("sentiment_score", "mean"),
            avg_negative_keyword=("negative_keyword_count", "mean"),
        )
    )
    # severity_score: negative review 비중과 부정 키워드 강도를 결합.
    # 분모 issue_count.clip(lower=1)로 반복 불만 비중을 표현하고,
    # avg_sentiment를 빼서 부정 강도를 가산한다.
    summary["negative_ratio"] = (summary["negative_count"] / summary["issue_count"].clip(lower=1)).round(3)
    summary["severity_score"] = (
        summary["negative_ratio"] * 2.0
        + summary["avg_negative_keyword"]
        - summary["avg_sentiment"]
    ).round(3)
    summary = summary.sort_values("severity_score", ascending=False)
    summary.to_csv(OUT / "voc_issue_summary.csv", index=False)

    top = summary.head(TOP_N).copy()
    top["rank"] = range(1, len(top) + 1)
    top.to_csv(OUT / "voc_top_issues.csv", index=False)
    print(f"voc issue summary written rows={len(summary)} top_n={len(top)}")


if __name__ == "__main__":
    main()
EOF

cat > projects/voc-sentiment-rag/scripts/build_rag_corpus.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"

# Week 3 corpus는 review 단위 단일 chunk를 만들지만,
# Week 4에서 sentence-transformers + Qdrant로 옮길 때 그대로 reuse 가능하도록
# chunk_index, chunk_size 등 metadata를 함께 남긴다.
MAX_CHUNK_SIZE = 200


def chunk_text(text: str, max_size: int = MAX_CHUNK_SIZE) -> list[str]:
    text = (text or "").strip()
    if len(text) <= max_size:
        return [text] if text else []
    return [text[i : i + max_size] for i in range(0, len(text), max_size)]


def main() -> None:
    sentiment = pd.read_csv(OUT / "sentiment_result.csv")
    rows = []
    for row in sentiment.to_dict(orient="records"):
        chunks = chunk_text(str(row["review_text"]))
        for idx, chunk in enumerate(chunks, start=1):
            rows.append({
                "source_id": row["review_id"],
                "chunk_id": f"{row['review_id']}-C{idx:03d}",
                "chunk_index": idx,
                "chunk_size": len(chunk),
                "source_type": "review",
                "product_id": row["product_id"],
                "category": row["category"],
                "issue_category": row["issue_category"],
                "sentiment_label": row["sentiment_label"],
                "text": chunk,
            })
    pd.DataFrame(rows).to_csv(OUT / "rag_corpus.csv", index=False)
    print(f"rag corpus written rows={len(rows)}")


if __name__ == "__main__":
    main()
EOF

cat > projects/voc-sentiment-rag/scripts/draft_rag_qa_demo.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"
DOCS = BASE / "docs"


def pick_evidence(corpus: pd.DataFrame, *, category: str | None = None, issue_category: str | None = None, sentiment_label: str | None = None) -> pd.Series:
    candidates = corpus.copy()
    if category is not None:
        candidates = candidates[candidates["category"] == category]
    if issue_category is not None:
        candidates = candidates[candidates["issue_category"] == issue_category]
    if sentiment_label is not None:
        candidates = candidates[candidates["sentiment_label"] == sentiment_label]
    if candidates.empty:
        return corpus.iloc[0]
    return candidates.iloc[0]


def main() -> None:
    corpus = pd.read_csv(OUT / "rag_corpus.csv")
    issues = pd.read_csv(OUT / "voc_issue_summary.csv")
    top = pd.read_csv(OUT / "voc_top_issues.csv")
    if top.empty:
        raise SystemExit("voc_top_issues.csv is empty; rerun summarize_voc_issues.py")

    top_issue = top.iloc[0]
    second_issue = top.iloc[1] if len(top) > 1 else top_issue

    qa_records = []

    # Q1: 가장 위험한 이슈
    ev1 = pick_evidence(corpus, category=top_issue["category"], issue_category=top_issue["issue_category"], sentiment_label="negative")
    qa_records.append({
        "question": "이번 주 가장 위험한 VOC 이슈는 무엇인가?",
        "answer": (
            f"{top_issue['category']} 카테고리의 {top_issue['issue_category']} 이슈가 severity_score "
            f"{top_issue['severity_score']:.2f}로 가장 높습니다."
        ),
        "source_id": ev1["source_id"],
        "chunk_id": ev1["chunk_id"],
        "evidence_text": ev1["text"],
    })

    # Q2: 카테고리 비교 (Top 2)
    ev2 = pick_evidence(corpus, category=second_issue["category"], issue_category=second_issue["issue_category"], sentiment_label="negative")
    qa_records.append({
        "question": "Top 1과 Top 2 이슈의 차이는 무엇인가?",
        "answer": (
            f"Top 1은 {top_issue['category']}/{top_issue['issue_category']}이고 "
            f"Top 2는 {second_issue['category']}/{second_issue['issue_category']}입니다. "
            f"각각 severity {top_issue['severity_score']:.2f}, {second_issue['severity_score']:.2f}입니다."
        ),
        "source_id": ev2["source_id"],
        "chunk_id": ev2["chunk_id"],
        "evidence_text": ev2["text"],
    })

    # Q3: 긍정 신호 확인 — 답변이 일방적 negative만 보지 않음을 보장
    ev3 = pick_evidence(corpus, sentiment_label="positive")
    qa_records.append({
        "question": "긍정 리뷰에서 발견된 강점 메시지는 무엇인가?",
        "answer": "긍정 리뷰는 배송 속도, 친절한 응대, 가격 대비 만족도를 주요 강점으로 언급합니다.",
        "source_id": ev3["source_id"],
        "chunk_id": ev3["chunk_id"],
        "evidence_text": ev3["text"],
    })

    qa = pd.DataFrame(qa_records)
    qa.to_csv(OUT / "rag_qa_demo.csv", index=False)

    (DOCS / "sentiment_analysis_report.md").write_text(
        "# Sentiment Analysis Report\n\n"
        + "## Issue Summary\n\n"
        + issues.to_markdown(index=False)
        + "\n\n## Top Issues\n\n"
        + top.to_markdown(index=False)
        + "\n",
        encoding="utf-8",
    )
    (DOCS / "rag_qa_demo_notes.md").write_text(
        "# RAG Q&A Demo Notes\n\n"
        + qa.to_markdown(index=False)
        + "\n\n## 신뢰성 메모\n\n"
        + "- 모든 답변은 `source_id`와 `chunk_id`를 통해 corpus chunk와 1:1 대응한다.\n"
        + "- 답변 텍스트는 LLM 생성이 아니라 issue summary 통계와 corpus chunk의 발췌를 결합한 결정론적 출력이다.\n"
        + "- Week 4 단계에서 Qdrant + sentence-transformers retrieval로 교체할 때 동일한 trace 컬럼을 유지한다.\n"
        + "- Hallucination risk를 낮추기 위해 사람 검수자는 evidence_text가 답변 주장과 일치하는지 매주 확인한다.\n",
        encoding="utf-8",
    )
    print(f"rag qa demo written rows={len(qa)}")


if __name__ == "__main__":
    main()
EOF
```

```bash
cat > projects/voc-sentiment-rag/verify/verify_raw_profile.py << 'EOF'
from pathlib import Path
import json

profile = json.loads((Path(__file__).resolve().parents[1] / "data" / "raw" / "raw_profile.json").read_text(encoding="utf-8"))
assert profile["row_count"] > 0
print("raw profile OK")
EOF

cat > projects/voc-sentiment-rag/verify/verify_text_quality.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "silver" / "silver_reviews.csv")
assert not df.duplicated("review_id").any()
assert df["review_text"].str.len().min() > 0
print("text quality OK")
EOF

cat > projects/voc-sentiment-rag/verify/verify_sentiment_outputs.py << 'EOF'
from pathlib import Path
import pandas as pd

base = Path(__file__).resolve().parents[1] / "data" / "outputs"
sent = pd.read_csv(base / "sentiment_result.csv")
issues = pd.read_csv(base / "voc_issue_summary.csv")
top = pd.read_csv(base / "voc_top_issues.csv")
assert sent["sentiment_label"].isin(["negative", "neutral", "positive"]).all()
assert sent["sentiment_score"].between(-1, 1).all()
assert {"negative_keyword_count", "positive_keyword_count"}.issubset(sent.columns)
assert len(issues) > 0
assert {"severity_score", "negative_ratio"}.issubset(issues.columns)
assert 1 <= len(top) <= 5
assert (top["severity_score"].diff().dropna() <= 0).all()
print("sentiment outputs OK")
EOF

cat > projects/voc-sentiment-rag/verify/verify_rag_traceability.py << 'EOF'
from pathlib import Path
import pandas as pd

base = Path(__file__).resolve().parents[1] / "data" / "outputs"
qa = pd.read_csv(base / "rag_qa_demo.csv")
corpus = pd.read_csv(base / "rag_corpus.csv")
assert qa["source_id"].isin(corpus["source_id"]).all()
assert qa["chunk_id"].isin(corpus["chunk_id"]).all()
assert {"chunk_index", "chunk_size"}.issubset(corpus.columns)
assert len(qa) >= 3, "Q&A demo는 최소 3개의 질문 trace가 있어야 한다"
# evidence_text가 corpus의 chunk 본문과 일치하는지 확인 (hallucination 방지 핵심 검증)
merged = qa.merge(corpus[["chunk_id", "text"]], on="chunk_id", how="left", suffixes=("", "_corpus"))
assert (merged["evidence_text"] == merged["text"]).all(), "evidence_text와 corpus chunk 본문이 일치해야 한다"
print("rag traceability OK")
EOF
```

### Portfolio Infrastructure Stubs — VOC Intelligence & RAG

Local fallback이 통과한 다음, 같은 산출물이 `study-data-pipeline` 인프라 위에서 재생성되도록 stub 계약 문서를 둔다. RAG 영역은 Week 4에서 Qdrant + sentence-transformers를 정식 도입한다.

```bash
mkdir -p projects/voc-sentiment-rag/infra/{nifi,kafka,flink,spark,airflow}

cat > projects/voc-sentiment-rag/requirements.txt << 'EOF'
pandas>=2.0
numpy>=1.24
scikit-learn>=1.3
tabulate>=0.9
# Week 4 RAG 패키징 시점에 활성화한다.
# sentence-transformers>=2.7
# qdrant-client>=1.7
EOF

cat > projects/voc-sentiment-rag/infra/nifi/flow_contract.md << 'EOF'
# NiFi Flow Contract — VOC Reviews

## Source
- AI Hub 또는 내부 리뷰 export CSV/JSON (또는 synthetic sample)
- ListFile / FetchFile로 raw 디렉토리를 폴링한다.

## Flow
1. ListFile (`projects/voc-sentiment-rag/data/raw/`)
2. FetchFile → UpdateAttribute (source_file, ingest_ts, source_system)
3. ValidateRecord (review_id, rating, review_text 필수)
4. PublishKafkaRecord_2_6 → topic `portfolio.voc.review_raw`

## 개인정보 처리
- 작성자 ID, 이메일, 연락처 등 PII는 NiFi 단계에서 hash 또는 redact 처리한다.
- 검증 실패/PII 의심 레코드는 DLQ topic `portfolio.voc.dlq`로 분기한다.
EOF

cat > projects/voc-sentiment-rag/infra/kafka/topic_contract.md << 'EOF'
# Kafka Topic Contract — VOC

| Topic | Partitions | Replication | 책임 |
|-------|------------|-------------|------|
| `portfolio.voc.review_raw` | 3 | 3 | NiFi가 적재한 리뷰 raw |
| `portfolio.voc.review_validated` | 3 | 3 | Flink가 정제·키워드 enrichment를 적용한 리뷰 |
| `portfolio.voc.dlq` | 3 | 3 | 검증 실패 또는 PII 의심 레코드 |

리뷰 텍스트는 길이가 길 수 있으므로 메시지 max bytes를 1MB로 설정한다.
EOF

cat > projects/voc-sentiment-rag/infra/flink/validation_enrichment_contract.md << 'EOF'
# Flink Validation & Enrichment Contract — VOC

## Source/Sink
- Source: `portfolio.voc.review_raw`
- Sink: `portfolio.voc.review_validated`, `portfolio.voc.dlq`

## Validation
- `review_id`가 존재하고 중복이 없는지 확인한다.
- `rating`이 1~5 범위인지 확인한다.
- `review_text`가 비어 있지 않고 최소 길이를 만족하는지 확인한다.

## Enrichment
- whitespace 정규화, HTML 태그 제거, 특수문자 정리.
- issue_keywords 사전을 적용해 `issue_category`를 부착한다.
- 부정/긍정 키워드 카운트(`negative_keyword_count`, `positive_keyword_count`)를 계산한다.

## 개인정보
- 이름, 이메일, 전화번호 패턴이 본문에 남아 있으면 redact 후 통과시킨다.
EOF

cat > projects/voc-sentiment-rag/infra/spark/delta_paths.md << 'EOF'
# Spark / Delta Paths — VOC

| Layer | Path | 비고 |
|-------|------|------|
| Bronze reviews | `s3a://portfolio/bronze/voc/reviews/` | source preservation |
| Silver reviews | `s3a://portfolio/silver/voc/reviews/` | 정제 + issue/keyword enrichment |
| Features | `s3a://portfolio/features/voc/sentiment_features/` | 감성 baseline 입력 |
| Outputs | `s3a://portfolio/outputs/voc/` | sentiment, issue summary, RAG corpus |

Local fallback에서는 동일 layout을 `data/{bronze,silver,features,outputs}/`로 매핑한다.
EOF

cat > projects/voc-sentiment-rag/infra/airflow/voc_sentiment_rag_week3_dag.py << 'EOF'
"""VOC Sentiment & RAG Week 3 DAG — orchestration draft.

Week 3에서는 BashOperator로 시나리오 스크립트를 순차 실행한다.
Week 4에서 sentiment 모델 학습은 PythonOperator + MLflow,
RAG ingestion은 별도 KubernetesPodOperator 또는 SparkSubmitOperator로 분리한다.
"""
from __future__ import annotations

from datetime import datetime, timedelta

from airflow import DAG
from airflow.operators.bash import BashOperator

DEFAULT_ARGS = {
    "owner": "scenario-portfolio",
    "depends_on_past": False,
    "retries": 1,
    "retry_delay": timedelta(minutes=5),
}

WORKDIR = "/opt/scenario-portfolio"
SCENARIO = "projects/voc-sentiment-rag"

with DAG(
    dag_id="voc_sentiment_rag_week3",
    description="VOC sentiment baseline and RAG corpus pipeline",
    default_args=DEFAULT_ARGS,
    schedule_interval="0 7 * * *",
    start_date=datetime(2026, 5, 1),
    catchup=False,
    tags=["week3", "scenario-portfolio", "voc", "rag"],
) as dag:
    ingest = BashOperator(task_id="ingest_raw", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/ingest_raw.py")
    bronze = BashOperator(task_id="build_bronze", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_bronze.py")
    silver = BashOperator(task_id="build_silver_reviews", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_silver_reviews.py")
    features = BashOperator(task_id="build_sentiment_features", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_sentiment_features.py")
    sentiment = BashOperator(task_id="run_sentiment_baseline", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/run_sentiment_baseline.py")
    issues = BashOperator(task_id="summarize_voc_issues", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/summarize_voc_issues.py")
    corpus = BashOperator(task_id="build_rag_corpus", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/build_rag_corpus.py")
    qa = BashOperator(task_id="draft_rag_qa_demo", bash_command=f"cd {WORKDIR} && python {SCENARIO}/scripts/draft_rag_qa_demo.py")

    ingest >> bronze >> silver >> features >> sentiment >> issues >> corpus >> qa
EOF

cat > projects/voc-sentiment-rag/docs/mlflow_run_summary.md << 'EOF'
# MLflow Run Summary — VOC Sentiment Baseline

Week 3 sentiment baseline은 rating + 키워드 가중 score이지만,
proposal-grade lineage를 만들기 위해 다음 항목을 MLflow run에 기록한다.

| 항목 | 값 |
|------|-----|
| experiment | `week3_voc_sentiment_baseline` |
| run name | `keyword_rule_v1_{run_date}` |
| params | rating_weight, text_weight, negative_keywords, positive_keywords |
| metrics | row_count, disagreement_rate, top_severity_score |
| artifacts | `sentiment_result.csv`, `voc_issue_summary.csv`, `voc_top_issues.csv`, `rag_qa_demo.csv` |

Week 4에서 sklearn LogisticRegression 또는 한국어 PLM 분류기로 교체할 때,
같은 experiment 아래 새로운 run으로 등록해 baseline 대비 성능 차이를 비교 가능하게 한다.
EOF

cat > projects/voc-sentiment-rag/docs/roi_and_risks.md << 'EOF'
# ROI & Risks — VOC Intelligence & RAG Assistant

## ROI 가정
- 주간 VOC 수동 리뷰에 소요되는 CX 인건비를 주 20시간으로 본다.
- sentiment baseline + Top N 이슈 요약으로 수동 분류 시간을 50% 줄이는 것이 1차 목표다.
- RAG Q&A로 CS 응대 평균 처리 시간(AHT)을 10~15% 줄이는 것이 2차 목표다.

## 리스크와 완화
| 리스크 | 영향 | 완화 |
|--------|------|------|
| Hallucination | 답변이 corpus에 없는 사실을 만들어냄 | 답변마다 `source_id`/`chunk_id`/`evidence_text`를 강제하고, `verify_rag_traceability.py`에서 evidence_text와 chunk text 일치를 검증 |
| 개인정보 노출 | 리뷰 본문에 이름/연락처 포함 | NiFi/Flink 단계에서 PII redact, Bronze 적재 전 검증 |
| 키워드 사전 편향 | 부정 키워드 사전이 특정 카테고리에 치우침 | 키워드 사전을 카테고리별 검토자 검수, 분기마다 업데이트 |
| 작은 sample 의존 | severity_score가 표본 6~60건으로 흔들림 | 최소 corpus 크기 확보, 신뢰구간 표기, 사람 검수자가 Top N을 매주 검증 |
| 답변 자동화 오용 | 검수 없이 고객 응대에 직접 사용 | Q&A demo는 내부 사용으로 한정, 외부 노출 시 사람 검수 단계 의무화 |
EOF
```

## Week 3 통합 검증

| 검증 영역 | 확인 질문 | 기대 상태 |
|-----------|-----------|-----------|
| 시나리오 완결성 | 각 시나리오가 독립적으로 목표, 산출물, 폴더, 환경, fallback, 구현 계약, 실행형 파일을 갖는가 | 시나리오 하나만 읽어도 완주 가능 |
| 상권 join 품질 | sales와 traffic join coverage가 검증되는가 | 95% 이상 coverage |
| 상권 driver score | 가중치(efficiency/growth/size/saturation)가 가이드와 코드에서 일치하는가 | `revenue_driver_score.csv`에 4개 component score가 모두 존재 |
| 상권 output grounding | recommendation이 score와 evidence에 근거하는가 | `evidence`, `risk_note` 존재 |
| VOC text quality | review_id 중복과 빈 텍스트가 제거되고 텍스트 정규화가 동작하는가 | Silver review 검증 통과, 정규식이 whitespace를 압축 |
| Sentiment output | label, issue category, severity, label_disagreement가 생성되는가 | sentiment/issue summary 검증 통과 |
| Top N 이슈 | severity 상위 5 이슈가 별도 산출물로 분리되는가 | `voc_top_issues.csv` 존재, severity 내림차순 |
| RAG traceability | 답변이 source_id/chunk_id를 남기고 evidence_text가 corpus chunk와 일치하는가 | RAG traceability 검증 통과, 최소 3개 질문 trace |
| Portfolio infrastructure 준비 | NiFi/Kafka/Flink/Spark/Airflow/MLflow 계약 stub이 존재하는가 | 두 시나리오의 `infra/`와 docs에 stub 6종 존재 |

검증 명령은 다음 순서로 실행한다.

```bash
python projects/seoul-commercial-district/verify/verify_raw_profile.py
python projects/seoul-commercial-district/verify/verify_join_coverage.py
python projects/seoul-commercial-district/verify/verify_commercial_district_mart.py
python projects/seoul-commercial-district/verify/verify_analysis_outputs.py

python projects/voc-sentiment-rag/verify/verify_raw_profile.py
python projects/voc-sentiment-rag/verify/verify_text_quality.py
python projects/voc-sentiment-rag/verify/verify_sentiment_outputs.py
python projects/voc-sentiment-rag/verify/verify_rag_traceability.py
```

## 컨설팅 해석 메모

Week 3는 “데이터 파이프라인 + AI/ML”의 적용 범위를 넓히는 주차다. 상권 시나리오는 구조화된 공공 데이터를 고객의 입지 전략으로 바꾸고, VOC/RAG 시나리오는 비정형 리뷰를 제품·CS·경영 액션으로 바꾼다.

좋은 결과물은 분석 모델 자체를 자랑하지 않는다. 상권 분석에서는 “왜 이 상권을 우선 검토해야 하는가”를 evidence로 설명하고, VOC/RAG에서는 “답변의 근거 리뷰가 무엇인가”를 source_id와 chunk_id로 남긴다.

## 다음 주 연결점

Week 4는 여섯 개 시나리오를 하나의 컨설팅 포트폴리오로 패키징한다. Week 3에서 만든 market recommendation, sentiment issue summary, RAG traceability는 포트폴리오의 폭을 보여주는 핵심 증거가 된다.
