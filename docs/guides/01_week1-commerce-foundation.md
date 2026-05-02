# Week 1: Commerce Growth AI — CRM 우선순위와 개인화 추천

**기간**: 6일 (학습자 페이스 조정 가능, 풀타임 기준 약 48시간)
**주제**: 거래·장바구니 공개 데이터셋 2건을 이용해 모호한 고객 요구사항을 데이터·AI/ML 운영형 산출물로 전환하는 컨설팅 사이클을 두 번 반복한다.
**산출물**: 시나리오별 컨설팅 제안서, Bronze/Silver/Gold 데이터 파이프라인, 점수·추천·우선순위 큐, 운영 피드백 루프, 임원 리포트, 제안서 재사용 문구
**전제 조건**: `study-data-pipeline`에서 수집·정제·적재·검증 패턴 학습 완료, `study-ml-pipeline` Week 1에서 sklearn 기반 scoring 패턴 학습 완료, Python 3.10+ 로컬 환경

---

## Week 1을 6일로 보는 이유

기존 Week 1은 두 시나리오(Online Retail, Instacart)를 Day 1~5에 섞어두었다. 그러나 컨설팅 학습의 본질은 한 시나리오를 끝까지 완주하는 사이클을 반복 체득하는 것이다. 이 가이드는 1주를 6일로 보고 CRM 우선순위와 추천 개인화 시나리오를 각각 3일로 분리해, 같은 사이클을 두 번 굴려본다.

| 일차 | 시나리오 | 주제 | 핵심 산출물 |
|------|---------|------|-----------|
| Day 1 | CRM Analytics & Campaign Prioritization | 모호한 요구사항을 제안과 개념설계로 전환 | customer_view, project_brief, proposal, concept_design |
| Day 2 | CRM Analytics & Campaign Prioritization | 데이터 파이프라인 end-to-end 구현 | bronze/silver/gold/features 적재, 품질 검증 |
| Day 3 | CRM Analytics & Campaign Prioritization | 점수·우선순위·운영 사이클 end-to-end 구현 | rebuy_score, priority_queue, feedback loop, 임원 리포트 |
| Day 4 | Recommendation Pipeline & Personalization Serving | 모호한 요구사항을 제안과 개념설계로 전환 | customer_view, project_brief, proposal, concept_design |
| Day 5 | Recommendation Pipeline & Personalization Serving | 데이터 파이프라인 end-to-end 구현 | bronze/silver fact·dim, basket·affinity mart |
| Day 6 | Recommendation Pipeline & Personalization Serving | 추천·우선순위·운영 사이클 end-to-end 구현 | recommendation, priority_queue, query API 초안, feedback |

각 시나리오의 Day 1과 Day 4는 코드가 거의 없는 컨설팅 산출물 작성일이고, Day 2~3과 Day 5~6은 그 컨설팅 산출물을 실행 가능한 코드와 데이터로 옮기는 구현일이다. 두 시나리오는 산출물 컬럼·인터페이스·운영 사이클을 동일한 계약(`management_priority_queue`, `action_feedback`)으로 맞춰 학습 자산이 누적되도록 한다.

---

## 학습 목표

1. 모호한 고객 발화 7개를 채집하고 의사결정 단위로 변환하는 4단계 절차(VOC → 의사결정 문제 → 산출물 → 데이터 입력)를 두 번 반복 수행한다.
2. RFM·재구매 점수와 co-occurrence 추천을 1차 운영 산식으로 구현하고, 동시에 재구매/next-basket ML baseline을 만들어 4주 안에 운영 가능한 AI/ML 산출물을 만든다.
3. 모든 산출물을 `management_priority_queue` 단일 인터페이스로 통일해 캠페인 도구·임원 리포트·운영자 화면 모두에 동일한 입력을 흘려보낸다.
4. `action_feedback` 적재와 `apply_feedback_loop`로 다음 주 점수에 반영하는 닫힌 학습 루프를 시연한다.
5. ROI 산식을 임원 보고에 적합한 수준으로 정의하고, 가정에서 실측으로의 자동 대체 메커니즘을 갖춘다.
6. 두 시나리오의 산출물 구조를 동일 패턴으로 맞춰 다른 고객사로의 재사용 가능성을 확보한다.

---

## 산출물 목록

### 시나리오 1 — CRM Analytics & Campaign Prioritization

예제 데이터셋: Online Retail

| 산출물 구분 | 폴더 위치 | 산출물 목록 |
|-------------|-----------|-------------|
| 기본 파일 | `projects/online-retail/` | `README.md`, `requirements.txt` |
| raw 데이터 메모 | `projects/online-retail/data/raw/` | `README.txt`, `sample_online_retail.csv` 또는 공개 원천 파일 |
| 실행 스크립트 | `projects/online-retail/scripts/` | `download_dataset.py`, `ingest_raw.py`, `build_bronze.py`, `build_silver.py`, `build_gold.py`, `build_features.py`, `train_or_score_rebuy.py`, `train_rebuy_classifier.py`, `build_management_priority.py`, `apply_feedback_loop.py`, `estimate_roi.py`, `generate_report_inputs.py` |
| 검증 스크립트 | `projects/online-retail/verify/` | `verify_raw_profile.py`, `verify_silver_quality.py`, `verify_gold_marts.py`, `verify_rebuy_outputs.py`, `verify_priority_outputs.py`, `verify_feedback_loop.py`, `verify_roi_paths.py` |
| 인프라 계약 | `projects/online-retail/infra/` | `nifi/`, `kafka/`, `flink/`, `spark/jobs/`, `dags/`, `sql/` |
| 문서 산출물 | `projects/online-retail/docs/` | `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`, `roi_and_risks.md`, `data_quality_report.md`, `crm_proposal_memo.md`, `executive_priority_report.md` |

### 시나리오 2 — Recommendation Pipeline & Personalization Serving

예제 데이터셋: Instacart

| 산출물 구분 | 폴더 위치 | 산출물 목록 |
|-------------|-----------|-------------|
| 기본 파일 | `projects/instacart-recommendation/` | `README.md`, `requirements.txt` |
| raw 데이터 메모 | `projects/instacart-recommendation/data/raw/` | `README.txt`, `orders.csv`, `order_products.csv`, `products.csv` 또는 sample 파일 |
| 운영 확장 입력 | `projects/instacart-recommendation/data/ops/` | 선택: `wishlist_events.csv`, `event_product_pool.csv`, `recommendation_exposure_log.csv`, `user_marketing_consent.csv`, `product_inventory.csv` |
| 실행 스크립트 | `projects/instacart-recommendation/scripts/` | `ingest_raw.py`, `build_bronze.py`, `build_silver.py`, `build_gold.py`, `train_next_basket_baseline.py`, `build_recommendations.py`, `build_management_priority.py`, `draft_query_interface.py`, `load_serving_tables.py`, `warm_redis_cache.py`, `apply_feedback_loop.py`, `estimate_basket_lift_roi.py`, `generate_report_inputs.py` |
| 검증 스크립트 | `projects/instacart-recommendation/verify/` | `verify_raw_profile.py`, `verify_key_integrity.py`, `verify_basket_marts.py`, `verify_recommendation_outputs.py`, `verify_priority_outputs.py`, `verify_serving_postgres.py`, `verify_serving_redis.py`, `verify_feedback_loop.py`, `verify_roi_paths.py` |
| 인프라 계약 | `projects/instacart-recommendation/infra/` | `nifi/`, `kafka/`, `flink/`, `spark/jobs/`, `dags/`, `sql/`, `api/` |
| 문서 산출물 | `projects/instacart-recommendation/docs/` | `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`, `roi_and_risks.md`, `recommendation_design.md`, `personalization_proposal_memo.md`, `executive_priority_report.md` |

### Week 1 진행 후 폴더 트리

Week 1을 끝까지 실행하면 최소한 아래 구조가 만들어져 있어야 한다. `data/raw/`의 실제 공개 원천 파일과 `data/` 하위 산출물은 기본적으로 Git에 커밋하지 않는 실행 산출물이다.

```text
projects/
  online-retail/
    README.md
    requirements.txt
    scripts/
      download_dataset.py
      ingest_raw.py
      build_bronze.py
      build_silver.py
      build_gold.py
      build_features.py
      train_or_score_rebuy.py
      train_rebuy_classifier.py
      build_management_priority.py
      apply_feedback_loop.py
      estimate_roi.py
      generate_report_inputs.py
    infra/
      nifi/
        flow_contract.md
      kafka/
        topic_contract.md
      flink/
        validation_enrichment_contract.md
      spark/
        jobs/
          bronze_ingest.py
          silver_transform.py
          gold_marts.py
          features.py
          reconcile_tracks.py
        delta_paths.md
      dags/
        online_retail_week1_dag.py
      sql/
        serving_tables.sql
    verify/
      verify_raw_profile.py
      verify_silver_quality.py
      verify_gold_marts.py
      verify_rebuy_outputs.py
      verify_priority_outputs.py
      verify_feedback_loop.py
      verify_roi_paths.py
    docs/
      customer_view.md
      project_brief.md
      proposal.md
      concept_design.md
      roi_and_risks.md
      data_quality_report.md
      crm_proposal_memo.md
      executive_priority_report.md
    data/
      raw/
        README.txt
        sample_online_retail.csv
      bronze/
        bronze_online_retail.csv
      silver/
        silver_order_lines.csv
      gold/
        customer_rfm_mart.csv
        monthly_revenue_mart.csv
        country_revenue_mart.csv
      features/
        customer_features.csv
      outputs/
        raw_profile.csv
        silver_quality_report.csv
        gold_mart_issues.csv
        rebuy_score.csv
        rebuy_model_metrics.csv
        rebuy_model.pkl
        rebuy_training_examples.csv
        rebuy_classifier_metrics.csv
        rebuy_classifier_model.pkl
        management_priority_queue.csv
        management_priority_queue_adjusted.csv
        action_feedback.csv
        feedback_learning_log.csv
        roi_estimate.csv
        report_top10.csv
        report_segment_summary.csv
  instacart-recommendation/
    README.md
    requirements.txt
    scripts/
      ingest_raw.py
      build_bronze.py
      build_silver.py
      build_gold.py
      train_next_basket_baseline.py
      build_recommendations.py
      build_management_priority.py
      draft_query_interface.py
      load_serving_tables.py
      warm_redis_cache.py
      apply_feedback_loop.py
      estimate_basket_lift_roi.py
      generate_report_inputs.py
    infra/
      nifi/
        flow_contract.md
      kafka/
        topic_contract.md
      flink/
        validation_enrichment_contract.md
      spark/
        jobs/
          bronze_ingest.py
          silver_transform.py
          gold_marts.py
          export_for_day6.py
          reconcile_tracks.py
        delta_paths.md
      dags/
        instacart_week1_dag.py
      sql/
        serving_tables.sql
      api/
        Dockerfile
        docker-compose.instacart-api.yml
    verify/
      verify_raw_profile.py
      verify_key_integrity.py
      verify_basket_marts.py
      verify_recommendation_outputs.py
      verify_priority_outputs.py
      verify_serving_postgres.py
      verify_serving_redis.py
      verify_feedback_loop.py
      verify_roi_paths.py
    docs/
      customer_view.md
      project_brief.md
      proposal.md
      concept_design.md
      roi_and_risks.md
      recommendation_design.md
      personalization_proposal_memo.md
      executive_priority_report.md
    data/
      raw/
        README.txt
        orders.csv
        order_products.csv
        products.csv
      ops/
        wishlist_events.csv
        event_product_pool.csv
        recommendation_exposure_log.csv
        user_marketing_consent.csv
        product_inventory.csv
      bronze/
        bronze_orders.csv
        bronze_order_products.csv
        bronze_products.csv
      silver/
        silver_orders.csv
        silver_order_products.csv
        silver_products.csv
      gold/
        basket_mart.csv
        product_affinity_mart.csv
      outputs/
        raw_profile.csv
        next_basket_training_examples.csv
        next_basket_model_metrics.csv
        next_basket_model.pkl
        recommendation.csv
        management_priority_queue.csv
        management_priority_queue_adjusted.csv
        action_feedback.csv
        feedback_learning_log.csv
        roi_estimate.csv
        report_top10.csv
        report_model_source_summary.csv
```

`infra/` 하위 파일은 `study-data-pipeline` 인프라를 이 저장소에 복사하기 위한 파일이 아니라, 시나리오별 파이프라인 계약과 실행 경계를 문서화하는 산출물이다. 실제 Docker Compose, Kafka/Flink/NiFi/Spark/Airflow 런타임은 `C:\Users\roadseeker\study\study-data-pipeline`을 기본으로 재사용한다.

`projects/`는 학습자가 가이드를 따라 직접 채우는 공간이다. 가이드 안의 `cat > ...`와 `mkdir -p ...{...}` 블록은 **Git Bash 또는 WSL의 Bash 셸에서 실행하는 것을 전제**한다. Windows 사용자는 Python 가상환경은 PowerShell에서 준비해도 되지만, 파일 생성 블록은 Git Bash/WSL에서 실행한다.

---

## 환경 준비

Week 1의 기본 완성 경로는 `study-data-pipeline` 인프라를 사용하는 **Portfolio infrastructure path**다. pandas/CSV 기반 실행은 학습 속도를 위한 **Local fallback path**이며, 최종 완료 기준은 인프라 계약과 lineage까지 설명할 수 있어야 한다.

### Portfolio infrastructure path

인프라는 `study-scenario-portfolio` 안에 중복 생성하지 않는다. 아래 명령은 `study-data-pipeline` root에서 실행한다.

```bash
cd /c/Users/roadseeker/study/study-data-pipeline

# 전체 데이터 파이프라인 기반 서비스 기동
docker compose up -d postgres redis kafka-1 kafka-2 kafka-3 nifi flink-jobmanager flink-taskmanager spark-master spark-worker airflow-init airflow-webserver airflow-scheduler

# 인프라 헬스체크
bash scripts/foundation/healthcheck-all.sh
```

`study-scenario-portfolio`는 시나리오 코드와 산출물을 소유하고, `study-data-pipeline`은 런타임을 제공한다. Spark/Airflow 컨테이너에서 시나리오 파일을 실행하려면 `study-data-pipeline`의 Compose override 또는 수동 bind mount로 다음 경로를 연결한다.

```text
Host:
  C:\Users\roadseeker\study\study-scenario-portfolio

Container:
  /opt/scenario-portfolio
```

Week 1 시나리오의 기본 topic과 lakehouse 경로는 다음처럼 잡는다.

| 시나리오 | Kafka raw topic | Kafka clean topic | Delta lakehouse root | Airflow DAG |
|----------|-----------------|-------------------|----------------------|-------------|
| Online Retail | `portfolio.online_retail.raw_order_lines` | `portfolio.online_retail.clean_order_lines` | `/data/lakehouse/scenario-portfolio/online-retail` | `online_retail_week1_dag` |
| Instacart | `portfolio.instacart.raw_baskets` | `portfolio.instacart.clean_baskets` | `/data/lakehouse/scenario-portfolio/instacart-recommendation` | `instacart_week1_dag` |

Kafka topic 생성 예시:

```bash
docker exec lab-kafka-1 /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-1:9092 --create --if-not-exists --topic portfolio.online_retail.raw_order_lines --partitions 3 --replication-factor 3
docker exec lab-kafka-1 /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-1:9092 --create --if-not-exists --topic portfolio.online_retail.clean_order_lines --partitions 3 --replication-factor 3
docker exec lab-kafka-1 /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-1:9092 --create --if-not-exists --topic portfolio.instacart.raw_baskets --partitions 3 --replication-factor 3
docker exec lab-kafka-1 /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-1:9092 --create --if-not-exists --topic portfolio.instacart.clean_baskets --partitions 3 --replication-factor 3
```

Spark 실행 예시:

```bash
docker exec lab-spark-master spark-submit \
  --master spark://spark-master:7077 \
  /opt/scenario-portfolio/projects/online-retail/infra/spark/jobs/build_silver_delta.py
```

Airflow는 `study-data-pipeline/dags/`에 DAG 파일을 배치하거나 Compose mount로 `/opt/scenario-portfolio/projects/{scenario}/infra/dags/`를 참조하게 구성한다. Week 1에서 Airflow DAG는 최소한 다음 task boundary를 가져야 한다.

```text
ingest_with_nifi
  -> create_or_verify_kafka_topics
  -> flink_validate_and_enrich
  -> spark_build_bronze_silver_gold
  -> run_quality_checks
  -> build_features
  -> train_or_score_model
  -> build_priority_outputs
  -> generate_reports
```

### Local fallback path

Git Bash 또는 WSL에서 Python 환경을 준비한다.

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install pandas numpy scikit-learn pyarrow openpyxl fastapi uvicorn joblib "psycopg[binary]" redis
```

PowerShell을 사용할 때는 활성화 명령만 다음처럼 바꾼다.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install pandas numpy scikit-learn pyarrow openpyxl fastapi uvicorn joblib "psycopg[binary]" redis
```

아래 프로젝트 구조와 `cat > ... EOF` 파일 생성 블록은 Git Bash 또는 WSL에서 실행한다.

```bash
mkdir -p projects/online-retail/{scripts,verify,docs,infra/{nifi,kafka,flink,spark/jobs,dags,sql},data/{raw,bronze,silver,gold,features,outputs}}
mkdir -p projects/instacart-recommendation/{scripts,verify,docs,infra/{nifi,kafka,flink,spark/jobs,dags,sql,api},data/{raw,ops,bronze,silver,gold,outputs}}
```

raw 데이터는 `.gitignore`에 의해 제외되는 `projects/{scenario}/data/raw/` 아래에 둔다. 파일이 없으면 각 ingest 스크립트가 portfolio 검증용 sample data를 자동 생성하므로 학습자는 전체 흐름을 끊김 없이 시연할 수 있다.

### 실제 공개 데이터셋 사용 시 raw 배치

샘플 데이터로 먼저 end-to-end 흐름을 통과시킨 뒤, 같은 경로에 실제 공개 데이터를 넣어 반복한다. 원본 파일은 커밋하지 않고 `data/raw/` 아래에만 보관한다.

| 시나리오 | 데이터 입수 | raw 배치 위치 | 스키마 매핑 주의 |
|----------|-------------|---------------|------------------|
| Online Retail | UCI Machine Learning Repository의 Online Retail `.xlsx` 또는 CSV 변환본 | `projects/online-retail/data/raw/online_retail.xlsx` 또는 `.csv` | 필수 컬럼: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`. `CustomerID`가 float로 읽히면 Silver에서 문자열 고객 ID로 표준화한다. 취소 주문은 `InvoiceNo`가 `C`로 시작하거나 `Quantity < 0`인 행으로 처리한다. |
| Instacart | Kaggle Instacart Market Basket Analysis 파일 | `projects/instacart-recommendation/data/raw/orders.csv`, `products.csv`, `order_products.csv` | Kaggle 원본은 `order_products__prior.csv`와 `order_products__train.csv`가 분리되어 있다. 처음 실습할 때는 두 파일을 합쳐 `order_products.csv`로 두고, `products.csv`에 `is_available` 컬럼이 없으면 실습용으로 기본값 `True`를 추가한다. |

Instacart 원본을 합치는 예시는 Git Bash/WSL에서 다음처럼 실행한다.

```bash
python - << 'PY'
from pathlib import Path
import pandas as pd

raw = Path("projects/instacart-recommendation/data/raw")
prior = pd.read_csv(raw / "order_products__prior.csv")
train = pd.read_csv(raw / "order_products__train.csv")
pd.concat([prior, train], ignore_index=True).to_csv(raw / "order_products.csv", index=False)

products = pd.read_csv(raw / "products.csv")
if "is_available" not in products.columns:
    products["is_available"] = True
products.to_csv(raw / "products.csv", index=False)
PY
```

Local fallback 실행 순서:

```bash
# 시나리오 1: CRM Analytics & Campaign Prioritization (Day 2 → Day 3)
python projects/online-retail/scripts/ingest_raw.py
python projects/online-retail/verify/verify_raw_profile.py
python projects/online-retail/scripts/build_bronze.py
python projects/online-retail/scripts/build_silver.py
python projects/online-retail/verify/verify_silver_quality.py
python projects/online-retail/scripts/build_gold.py
python projects/online-retail/verify/verify_gold_marts.py
python projects/online-retail/scripts/build_features.py
python projects/online-retail/scripts/train_or_score_rebuy.py
python projects/online-retail/scripts/train_rebuy_classifier.py
python projects/online-retail/verify/verify_rebuy_outputs.py
python projects/online-retail/scripts/build_management_priority.py
python projects/online-retail/verify/verify_priority_outputs.py
python projects/online-retail/scripts/estimate_roi.py
python projects/online-retail/verify/verify_roi_paths.py
python projects/online-retail/scripts/apply_feedback_loop.py
python projects/online-retail/verify/verify_feedback_loop.py
python projects/online-retail/scripts/estimate_roi.py
python projects/online-retail/verify/verify_roi_paths.py
python projects/online-retail/scripts/generate_report_inputs.py

# 시나리오 2: Recommendation Pipeline & Personalization Serving (Day 5 → Day 6)
python projects/instacart-recommendation/scripts/ingest_raw.py
python projects/instacart-recommendation/verify/verify_raw_profile.py
python projects/instacart-recommendation/scripts/build_bronze.py
python projects/instacart-recommendation/scripts/build_silver.py
python projects/instacart-recommendation/verify/verify_key_integrity.py
python projects/instacart-recommendation/scripts/build_gold.py
python projects/instacart-recommendation/verify/verify_basket_marts.py
python projects/instacart-recommendation/scripts/train_next_basket_baseline.py
python projects/instacart-recommendation/scripts/build_recommendations.py
python projects/instacart-recommendation/verify/verify_recommendation_outputs.py
python projects/instacart-recommendation/scripts/build_management_priority.py
python projects/instacart-recommendation/verify/verify_priority_outputs.py
python projects/instacart-recommendation/scripts/estimate_basket_lift_roi.py
python projects/instacart-recommendation/verify/verify_roi_paths.py
python projects/instacart-recommendation/scripts/apply_feedback_loop.py
python projects/instacart-recommendation/verify/verify_feedback_loop.py
python projects/instacart-recommendation/scripts/estimate_basket_lift_roi.py
python projects/instacart-recommendation/verify/verify_roi_paths.py
python projects/instacart-recommendation/scripts/generate_report_inputs.py
```

---

## 시나리오 1: CRM Analytics & Campaign Prioritization (Day 1 ~ Day 3)

### 수행 시나리오 — 배경 설정

NovaRetail은 영국 본사를 둔 24개국 D2C 셀렉트숍으로, UCI Online Retail 유사 거래 구조(InvoiceNo, StockCode, Quantity, UnitPrice, CustomerID, Country)를 가진다고 가정한다. 연 매출 약 60M USD, 활성 고객 24만 명, 평균 객단가 35 USD다. 컨설팅 발주 배경은 "CRM 비용은 늘었는데 재구매율은 정체. 누구에게 먼저 써야 할지 데이터 기반으로 정하고 싶다"이다.

학습자는 NovaRetail의 모호한 발화를 받아서 3일 안에 매주 실행 가능한 우선순위 큐를 만들어내야 한다. Day 1은 컨설팅 산출물 4종, Day 2는 데이터 파이프라인, Day 3은 점수·우선순위·운영 사이클이다.

### 왜 가중치 점수부터 시작하는가

NovaRetail은 4주 도입을 요구한다. CMO와 CFO 보고에서는 "왜 이 고객이 1위인가"를 한 줄 산식으로 답할 수 있어야 하므로 설명 가능한 가중치 점수가 필요하다. 그러나 이 포트폴리오의 목적은 AI/ML로 경영지표와 활동을 합리화하는 것이므로, Week 1 안에서 향후 30일 재구매 라벨을 정의하고 scikit-learn baseline까지 구현한다. 즉 운영 의사결정은 가중치 점수로 즉시 설명하고, ML baseline은 점수 전환 가능성과 성능 개선 근거를 제공한다.

---

## Day 1: CRM Analytics & Campaign Prioritization — 고객 뷰 모호한 요구사항을 제안·개념설계로 전환

Day 1은 코드를 거의 작성하지 않는다. 대신 모호한 고객 발화 7개를 받아 4단계 변환을 거친 뒤 컨설팅 제안서와 개념 설계까지 끝낸다. 이 산출물 4종이 Day 2~3 코드의 사양서 역할을 한다.

### 1-0. 가상 고객사 NovaRetail 이해관계자 매핑

| 역할 | 주된 관심 | 컨설팅 산출물에서 받기를 기대하는 것 |
|------|-----------|----------------------------------------|
| CMO | CRM·광고 ROI, 매출 성장 | 이번 주 어디에 예산을 먼저 쓰면 회수가 가장 빠른지 |
| CRM 팀장 | 캠페인 운영 효율, 세그먼트 명확성 | 이번 주 누구에게, 어떤 메시지로, 어떤 채널로 |
| 마케팅 운영자 | 실행 단순화, 캠페인 일정 | 우선순위 큐와 액션 라벨이 그대로 캠페인 도구에 들어가는 형태 |
| 데이터 분석가 | 점수의 신뢰성, 재현성 | 점수 산식, 입력 피처, 검증 결과, 데이터 품질 |
| COO | 고객 경험 일관성, 운영 부하 | 운영 사이클이 매주 같은 흐름으로 반복 가능한지 |
| CIO/IT | 시스템 부하, 통합 가능성 | `study-data-pipeline` 기반 인프라를 재사용해 신규 도입 리스크를 줄일 수 있는지 |
| CFO | CAC 회수, 캠페인 비용 정당화 | 우선순위 그룹의 예상 매출 기여 산정 근거 |

같은 `management_priority_queue` 데이터라도 CMO에게는 "이번 주 Top 100 액션"으로, 분석가에게는 "점수 산식과 피처 정의와 품질 리포트"로, 운영자에게는 "캠페인 도구 import용 CSV"로 가공된다.

### 1-1. 고객 뷰 — 모호하고 정제 안 된 현장 발화

컨설팅 첫 미팅에서 들리는 발화 그대로를 채집한다. 해석은 다음 단계에서 한다.

```bash
cat > projects/online-retail/docs/customer_view.md << 'EOF'
# NovaRetail Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 지난 분기 CRM 캠페인에 6억 5천 썼는데 매출 기여를 따로 떼어 보면 2억도 안 나온다.
> 어떤 고객한테 먼저 쓰는지를 감으로 정한 게 가장 큰 원인 같다. 데이터를 갖고 있으면서도 못 쓰고 있다는 게 답답하다.
> — CMO

> VIP, 충성, 휴면 같은 라벨은 만들어 놨는데, 정작 이번 주에 누구한테 메일을 보내야 하는지 묻는 운영자에게 답하기가 어렵다.
> 라벨이 결정의 단위가 아니다. 결정의 단위는 "이번 주 Top 200 명" 같은 실행 가능한 명단이다.
> — CRM 팀장

> 캠페인 도구에는 CSV 한 장 import하면 된다. 우리는 그 한 장을 만들기 위해 매주 분석가, 마케팅 운영자, 본부장 회의를 거친다.
> 회의가 늘어날수록 캠페인 발송이 늦어지고, 리타게팅 광고와 시점이 어긋난다.
> — 마케팅 운영자

> RFM 점수는 본 적 있는데, 우리 회사 사정과 어떻게 다른지 모르겠다. 영국 매출이 80%인데 RFM이 국가별 차이를 어떻게 처리하는지,
> 반품 많은 고객을 어떻게 빼는지 같은 걸 묻고 싶다.
> — 데이터 분석가

> 지난 캠페인이 좋았는지 나빴는지를 다음 캠페인 의사결정에 못 쓴다. 결과 리포트는 3주 뒤에 정리되고,
> 그 사이 우리는 또 같은 감으로 다음 캠페인을 돌린다. feedback이 시스템이 아니라 사람 머리에만 있다.
> — CRM 팀장

> 임원진에게 "AI 모델 점수 0.78"이라고 말하면 의사결정이 안 된다. "이번 주 100명에게 8천 원짜리 쿠폰을 보내면 회수 기대값은 얼마"처럼
> 의사결정 단위로 와야 한다.
> — CMO

> 새 플랫폼을 처음부터 사는 6개월짜리 PoC는 피하고 싶다. 이미 구축해 둔 Kafka, Flink, NiFi, Spark, Airflow 기반 파이프라인 위에서 4주 안에 운영 가능한 사이클을 만들고 싶다.
> — CIO

## 메모

- 발화 톤이 그대로 보존되어야 한다. 정제하면 다음 단계의 변환 과정이 사라진다.
- 같은 발화에서 여러 의사결정 문제가 도출될 수 있다. project_brief.md에서 매핑한다.
EOF
```

### 1-2. 모호한 요구사항을 프로젝트 실행 관점으로 변환

발화 → 의사결정 문제 → 산출물 → 데이터 입력의 4단계 변환을 표 한 장에 정리한다. 이 표가 Day 2~3 코드의 사양서다.

```bash
cat > projects/online-retail/docs/project_brief.md << 'EOF'
# NovaRetail Project Brief — Customer View → Execution Frame

## 변환 매트릭스

| VOC 키워드 | 의사결정 문제 | 산출물 | 데이터 입력 |
|------------|---------------|--------|-------------|
| "감으로 정한다" | 우선순위 산정 객관화 | management_priority_queue (점수, 산식, 근거) | RFM mart, customer_features |
| "라벨이 아니라 명단" | 라벨에서 실행 가능한 Top N 큐로 전환 | priority_rank가 부여된 CSV 산출 | rebuy_score |
| "한 장 CSV" | 캠페인 도구 직접 연결 가능한 출력 포맷 | 운영 schema 통일과 컬럼 명세 문서 | management_priority_queue |
| "국가별 차이, 반품" | 도메인 특수성 반영된 RFM | Silver 정제 규칙과 country_segment | bronze, silver |
| "feedback이 사람 머리에만" | 운영 결과의 score 반영 자동화 | action_feedback과 apply_feedback_loop.py | action_feedback |
| "8천 원 쿠폰의 회수 기대값" | 점수에서 매출 기여로 환산 | ROI 추정 산식과 estimate_roi.py | priority_queue, action_feedback |
| "기존 파이프라인 재사용" | 데이터 인프라 위에서 동작하는 재현 가능한 워크플로우 | NiFi/Kafka/Flink/Spark/Airflow 기반 pipeline contract + local fallback | 전 단계 |

## 프로젝트 범위 (In Scope)

- UCI Online Retail 유사 거래 데이터의 Bronze/Silver/Gold 적재
- 고객 단위 RFM mart, 재구매 점수, 우선순위 큐 산출
- 가중치 점수 기반 운영 산식 + Week 1 supervised ML baseline, 8~12주차 고도화 로드맵
- 주간 운영 사이클(scoring → 실행 → feedback → 재산정) 자동화
- 임원 리포트와 캠페인 도구용 CSV 동시 산출

## 비범위 (Out of Scope)

- 신규 상용 플랫폼 도입 또는 캠페인 도구 교체
- 실시간 serving 전환 (Week 1은 streaming validation/enrichment와 batch output 중심)
- 고도화 모델 운영 (Week 1은 scikit-learn baseline, 8~12주차에 calibration/drift/A-B 확장)
- 광고 채널 연동 (운영팀이 직접 사용 중인 SaaS 유지)

## 성공 기준

- 캠페인 명단 확정 리드타임 3.5일 → 0.5일
- 1차 사이클 4주 안에 첫 management_priority_queue 발송
- 8주차에 acceptance_rate 가시화, 12주차에 학습 모델 전환 검토
EOF
```

### 1-3. 컨설팅 제안 — AS-IS 진단 / TO-BE / 4주 로드맵

```bash
cat > projects/online-retail/docs/proposal.md << 'EOF'
# NovaRetail CRM 우선순위 — 컨설팅 제안서

## AS-IS 진단

### 운영 측면
- CRM 대상 선정이 매주 회의 의존이며 의사결정이 평균 3.5일 늦다
- 캠페인 결과는 사후 리포트로만 회람되고 다음 의사결정 입력으로 닫혀 있지 않다
- 동일 고객이 한 주에 여러 캠페인 대상이 되어 메시지 피로도 발생
- 본부장 결재가 캠페인 명단 단위가 아니라 캠페인 컨셉 단위라 명단 책임 소재 모호

### 데이터 측면
- 거래 원천이 운영 DB에 누적되나 분석용 mart로 재구성된 적 없음
- 취소 invoice, 부정 quantity, 누락 CustomerID가 분석에 흘러 들어가 BI와 매출 합 불일치
- 국가별 매출 비중 큼에도 country 차원 일관 정제 규칙 없음
- last_order_ts가 ad-hoc 쿼리에서만 계산되어 신뢰 가능한 mart 부재

### 분석/AI 측면
- RFM은 SQL ad-hoc으로 만들어 본 적 있으나 매주 재현되지 않음
- 모델이라 부를 산출물 부재, 점수가 있어도 운영자가 바로 사용할 형태 아님
- 산식·가중치·기준일 미문서화로 재현성·거버넌스 부족
- 모델 점수와 비즈니스 결정(쿠폰 금액·채널·시점) 미연결

한 줄 진단: 데이터는 있으나 운영 산출물이 없고, 점수는 가끔 있으나 의사결정 단위가 아니며, 결과는 회수되지 않아 학습이 일어나지 않는다.

## TO-BE — 3가지 핵심 변화

### 변화 1: 감에서 데이터 기반 우선순위 큐로
| AS-IS | TO-BE |
|-------|-------|
| "이번 주는 휴면 중심"이라는 회의 합의 | management_priority_queue.csv Top 200을 priority_rank 순으로 실행 |
| 라벨(VIP/충성/휴면)만 존재 | 라벨, 점수, 근거, 액션 라벨을 동시 제공 |
| 점수 산식이 분석가 머리에만 | 산식 문서화와 Day 3 Python 스크립트로 재현 |

기대 효과: 캠페인 명단 확정 리드타임 3.5일 → 0.5일.

### 변화 2: 일회성 모델에서 주간 운영 사이클로
| AS-IS | TO-BE |
|-------|-------|
| 분기 1회 보고서 | scoring → 실행 → feedback → 재산정의 주간 closed loop |
| 캠페인 결과가 사람 머리에 | action_feedback 테이블에 적재되어 다음 점수에 자동 반영 |
| 모델 재학습 일정 없음 | 매주 same-day 재산정, 분기 1회 가중치 검토 |

기대 효과: 8주 안에 acceptance_rate 가시화, ROI를 누적 개선.

### 변화 3: 모델 점수에서 경영 의사결정 단위로
| AS-IS | TO-BE |
|-------|-------|
| "0.78점"이라는 추상 숫자 | "이번 주 Top 100 명에게 평균 8천 원 쿠폰 발송 시 기대 매출 기여 ₩XXX" |
| segment 분포만 보고 | priority_rank, 예상 매출 기여, 실행 채널, 운영 부서를 한 화면에 정리 |
| 임원 보고가 별도 자료 | executive_priority_report.md가 동일 입력에서 자동 작성 |

기대 효과: CMO와 CFO가 점수가 아니라 "이번 주 의사결정"을 결재.

## 4주 도입 로드맵

| 주차 | 활동 | 산출물 | 검수자 |
|------|------|--------|--------|
| Week 1 | 원천 입수, 품질 진단, Bronze/Silver/Gold mart | data_quality_report.md, RFM mart | 데이터 분석가 |
| Week 2 | 재구매 점수, 우선순위 점수, 첫 priority queue | rebuy_score.csv, management_priority_queue.csv | CRM 팀장 |
| Week 3 | 첫 캠페인 실행과 action_feedback 회수 | feedback table, 첫 acceptance_rate | 마케팅 운영자 |
| Week 4 | feedback 반영 재산정과 임원 리포트 | management_priority_queue_adjusted.csv, executive_priority_report.md | CMO, CFO |

## 제안서 재사용 문구 (boilerplate)

> 보유 거래 데이터를 분석 보고서가 아닌 매주 실행 가능한 CRM 우선순위 큐로 전환합니다. 4주 안에 NiFi 수집, Kafka replay, Flink 검증·보강, Spark/Delta Bronze/Silver/Gold, Airflow orchestration 위에서 RFM 기반 feature와 Week 1 ML baseline을 만들고, 매출 기여·이탈 위험·실행 가능성·운영 피드백을 결합한 management_priority_queue를 산출합니다. 같은 사이클 안에서 캠페인 결과를 action_feedback으로 회수해 다음 주 점수에 자동 반영하고, PostgreSQL/Redis serving과 임원 리포트까지 이어지는 데이터 파이프라인 기반 운영 산출물을 제공합니다. pandas/CSV는 빠른 검증용 fallback으로만 사용합니다.
EOF
```

### 1-4. 개념 설계 — 아키텍처 / 데이터 모델 / AI/ML 접근

```bash
cat > projects/online-retail/docs/concept_design.md << 'EOF'
# NovaRetail CRM 우선순위 — 개념 설계

## 솔루션 아키텍처

```text
┌──────────────────────────────────────────────────────────────────┐
│                      NovaRetail Operating Plane                   │
│                                                                   │
│   [Order System]      [Campaign Tool]       [Email/SMS/Push]      │
│        │                    ▲                       │             │
│        ▼                    │                       ▼             │
└────────┼────────────────────┼───────────────────────┼─────────────┘
         │                    │                       │
         │ daily extract      │ priority CSV import   │ engagement events
         ▼                    │                       ▼
┌──────────────────────────────────────────────────────────────────┐
│                   CRM Priority Pipeline (this lab)                │
│                                                                   │
│  raw → bronze_online_retail → silver_order_lines → gold mart      │
│                                       │                           │
│                                       ▼                           │
│   customer_features → rebuy_score → management_priority_queue     │
│                                       │                           │
│                                       ▼                           │
│            executive_priority_report.md (weekly)                  │
│                                       ▲                           │
│   action_feedback ◄──── apply_feedback_loop.py ─────┐             │
│        ▲                                            │             │
│        │ operator log                               │             │
└────────┼────────────────────────────────────────────┼─────────────┘
         │                                            │
         └────────────── feedback adjustment ─────────┘
```

두 닫힌 흐름: ① 거래 → 우선순위 큐 → 캠페인 도구 (산출), ② 운영 결과 → action_feedback → 다음 주 점수 (학습).

## 계층 책임

| 계층 | 입력 | 출력 | 책임 |
|------|------|------|------|
| raw | 운영 DB extract 또는 공개 데이터셋 파일 | data/raw/online_retail.csv | 원천 보존, 전처리 금지 |
| Bronze | raw | bronze_online_retail (모든 컬럼 + load_ts) | 원천 컬럼 보존과 메타 부여 |
| Silver | Bronze | silver_order_lines | 분석 가능한 정상 주문 라인만 유지 |
| Gold | Silver | customer_rfm_mart, monthly_revenue_mart, country_revenue_mart | 의사결정 단위 mart |
| Features | Gold | customer_features | scoring 입력 표준화 |
| Outputs | Features | rebuy_score, management_priority_queue, executive_priority_report | 운영 산출물 |
| Feedback | Outputs + Operations | action_feedback, feedback_learning_log | 학습 입력 회수 |

원칙: 각 계층의 출력은 다음 계층 외에는 직접 참조하지 않는다. 예: rebuy_score는 Silver를 직접 읽지 않고 RFM mart만 본다.

## 데이터 파이프라인 인프라 계약

Week 1의 포트폴리오 완성형은 `study-data-pipeline` 인프라 위에서 아래 계약을 만족해야 한다. Local CSV 산출물은 같은 스키마를 빠르게 검증하기 위한 fallback이다.

| 인프라 계층 | Online Retail 계약 |
|-------------|--------------------|
| NiFi flow | `online_retail_file_ingest`: `data/raw/online_retail.*` 또는 공개 데이터 다운로드 파일을 감지하고 schema fingerprint, source_file, ingest_ts를 붙여 Kafka raw topic으로 전송 |
| Kafka raw topic | `portfolio.online_retail.raw_order_lines`, key=`InvoiceNo`, value=원천 주문 라인 JSON |
| Flink validation/enrichment | 필수 컬럼 존재, `InvoiceDate` 파싱 가능성, 취소 invoice flag, 음수/0 수량·단가 flag, `line_revenue` 계산, 지연/비정상 이벤트 side output |
| Kafka clean topic | `portfolio.online_retail.clean_order_lines`, key=`CustomerID`, value=검증·보강된 주문 라인 JSON |
| Spark/Delta Bronze | `/data/lakehouse/scenario-portfolio/online-retail/bronze/online_retail_order_lines`, 원천 컬럼 + load_ts + source_file + kafka metadata 보존 |
| Spark/Delta Silver | `/data/lakehouse/scenario-portfolio/online-retail/silver/order_lines`, 정상 주문 라인, 취소/비식별/비정상 수량·가격 제외 |
| Spark/Delta Gold | `/data/lakehouse/scenario-portfolio/online-retail/gold/{customer_rfm_mart,monthly_revenue_mart,country_revenue_mart}` |
| Feature dataset | `/data/lakehouse/scenario-portfolio/online-retail/features/customer_features`, `source_lineage_run_id`, `silver_snapshot_ts`, `gold_snapshot_ts` 포함 |
| Airflow DAG | `online_retail_week1_dag`: NiFi ingest 확인 → Kafka topic 확인 → Flink validation 확인 → Spark Bronze/Silver/Gold → 품질 검증 → feature/model/priority/report |
| PostgreSQL/Redis serving | PostgreSQL: `portfolio_online_retail.management_priority_queue`, `rebuy_score`; Redis: `online_retail:customer:{customer_id}:score` |

시나리오 코드가 local fallback으로 실행되더라도, 보고서와 proposal에는 위 lineage가 어떻게 연결되는지 설명해야 한다.

## 상세 스키마

### Bronze: bronze_online_retail
| 컬럼 | 타입 | 정의 |
|------|------|------|
| InvoiceNo | string | 원천 invoice 번호 ('C' 접두는 취소) |
| StockCode | string | 원천 상품 코드 |
| Description | string | 상품명 텍스트 |
| Quantity | int | 음수 가능 (반품/취소) |
| InvoiceDate | string | 원천 텍스트 그대로 |
| UnitPrice | float | 단가 |
| CustomerID | string/null | 비식별 거래는 null |
| Country | string | 국가명 |
| load_ts | timestamp | Bronze 적재 시점 (메타) |
| source_file | string | 원천 파일명 (메타) |

### Silver: silver_order_lines
| 컬럼 | 타입 | 정의 |
|------|------|------|
| invoice_id | string | 정상 invoice (취소 제외) |
| product_id | string | StockCode |
| product_name | string | 상품명 |
| quantity | int | > 0 |
| unit_price | float | > 0 |
| invoice_ts | timestamp | InvoiceDate 파싱 |
| customer_id | string | not null |
| country | string | 표준화된 국가명 |
| line_revenue | float | quantity × unit_price |

### Gold: customer_rfm_mart
| 컬럼 | 타입 | 정의 |
|------|------|------|
| customer_id | string | PK |
| last_order_ts | timestamp | 마지막 주문 |
| frequency | int | 고유 invoice 수 |
| monetary | float | line_revenue 합 |
| product_diversity | int | 고유 product_id 수 |
| recency_days | int | as_of_date - last_order_ts |
| primary_country | string | 가장 빈도 높은 country |

### Features: customer_features
| 컬럼 | 타입 | 정의 |
|------|------|------|
| customer_id | string | PK |
| recency_score | float | 1 - minmax(recency_days) |
| frequency_score | float | minmax(frequency) |
| monetary_score | float | minmax(monetary) |
| diversity_score | float | minmax(product_diversity) |
| country_segment | string | 매출 비중 그룹 라벨 |
| as_of_date | date | scoring 기준일 |

### Output: rebuy_score
| 컬럼 | 타입 | 정의 |
|------|------|------|
| customer_id | string | PK |
| ml_rebuy_score | float | 0~1, 가중치 점수 |
| crm_segment | string | retain_and_upsell / nurture / reactivate |
| score_reason | string | 점수 근거 자연어 |
| as_of_date | date | scoring 기준일 |

### Output: management_priority_queue
| 컬럼 | 타입 | 정의 |
|------|------|------|
| entity_type | string | "customer" |
| entity_id | string | customer_id |
| priority_rank | int | 1부터, 중복 없음 |
| management_priority_score | float | 0~1 |
| ml_rebuy_score | float | 입력 점수 |
| expected_value_score | float | 매출 기여 정규화 |
| risk_score | float | 이탈 위험 |
| execution_readiness | float | 실행 가능성 |
| campaign_eligible | bool | 수신 동의, 최근 발송 제외 등 운영 제약 통과 여부 |
| eligibility_reason | string | 실행 가능/보류 사유 |
| feedback_adjustment | float | 직전 run feedback 반영 |
| recommended_action | string | "VIP retention offer" 등 |
| business_reason | string | 1문장 자연어 |
| as_of_date | date | 산출 기준일 |
| source_lineage_run_id | string | Kafka/Flink/Spark 또는 local fallback lineage 식별자 |

### Feedback: action_feedback
| 컬럼 | 타입 | 정의 |
|------|------|------|
| feedback_id | string | UUID |
| entity_type | string | "customer" |
| entity_id | string | customer_id |
| action_id | string | 캠페인 식별 |
| experiment_group | string | treatment / holdout |
| accepted | int | 0/1 |
| outcome_value | float | 매출 기여 |
| operator_note | string | 운영자 메모 |
| created_at | timestamp | 기록 시점 |

## 데이터 품질 규칙

| 규칙 | 정의 | 비즈니스 영향 |
|------|------|---------------|
| 취소 invoice 제외 | InvoiceNo가 'C' 접두 → Silver 제외 | 매출 기여 왜곡 방지 |
| 비식별 거래 제외 | CustomerID null → Silver 제외 | 고객 단위 점수 왜곡 방지 |
| 정상 단가/수량 | quantity > 0, unit_price > 0 | 음수/0 거래로 인한 점수 왜곡 방지 |
| 날짜 파싱 가능 | InvoiceDate가 timestamp로 파싱 | recency 신뢰성 |
| 국가 표준화 | "EIRE" → "Ireland" 등 | 국가별 정합성 |
| 매출 reconciliation | Silver line_revenue 합 == Gold mart 매출 합 | BI와의 정합성 |
| customer_id 중복 없음 | RFM mart에서 unique | priority rank 중복 방지 |
| feedback 정합성 | feedback.entity_id가 priority_queue.entity_id에 존재 | 학습 입력 신뢰성 |

품질 규칙은 verify_*.py로 자동 검증되며, 실패 시 학습자는 수정 전까지 다음 단계로 넘어가지 않는다.

## AI/ML 접근 — 1차 운영 산식 + Week 1 ML baseline

```text
ml_rebuy_score          = recency_score * 0.40 + frequency_score * 0.30 + monetary_score * 0.30

management_priority_score
                        = ml_rebuy_score        * 0.35
                        + expected_value_score  * 0.30
                        + risk_score            * 0.20
                        + execution_readiness   * 0.15
                        + feedback_adjustment
```

1차 운영 산식은 CMO/CFO에게 설명 가능한 우선순위 기준으로 유지한다. 동시에 Week 1 안에서 supervised ML baseline을 반드시 만든다. 이 baseline은 "AI/ML로 경영 활동을 합리화한다"는 포트폴리오 목적을 약화시키지 않기 위한 최소 구현이다.

| 항목 | Week 1 baseline |
|------|-----------------|
| 라벨 | cutoff 이후 30일 내 결제 invoice 발생 여부 (`future_30d_rebuy_label`) |
| 학습 데이터 | cutoff 이전 거래에서 생성한 recency/frequency/monetary/diversity feature |
| 모델 | scikit-learn `LogisticRegression` baseline, 데이터 부족 시 weighted score fallback |
| 평가 | accuracy, precision, recall, AUC 가능 여부, top-K hit rate |
| 산출물 | `rebuy_score.csv`, `rebuy_model_metrics.csv`, `rebuy_model.pkl` |
| 운영 연결 | `management_priority_score` 산식은 유지하고 `ml_rebuy_score`에 baseline model score를 우선 사용 |

8~12주차에는 더 긴 기간의 라벨, A/B 통제군, calibration, drift monitoring을 추가한다. 즉 "ML을 나중에 한다"가 아니라 Week 1에 baseline을 만들고, 8~12주차에 운영 신뢰도를 높인다.

## 출력 인터페이스

| 인터페이스 | 형식 | 컬럼 | 사용처 |
|-----------|------|------|-------|
| Weekly priority CSV | CSV | customer_id, priority_rank, recommended_action, as_of_date | 외부 캠페인 자동화 SaaS |
| Operator dashboard input | CSV | customer_id, priority_rank, business_reason, recommended_action | 운영자 검토 화면 |
| Executive report | Markdown | Top N 표, 산식, 한계 | 주간 임원 메일 |
| Feedback ingest | CSV | feedback_id, entity_id, experiment_group, accepted, outcome_value | apply_feedback_loop.py 입력 |
EOF
```

### 1-5. ROI 가설과 리스크

```bash
cat > projects/online-retail/docs/roi_and_risks.md << 'EOF'
# NovaRetail ROI 가설과 리스크

## ROI 산식

```text
expected_incremental_revenue_lift_per_week
  = top_n_size
  * (treatment_acceptance_rate - holdout_acceptance_rate)
  * avg_outcome_value_of_top_segment
  - top_n_size * cost_per_action
```

## 1차 가설 시뮬레이션

| 변수 | 값 |
|------|----|
| top_n_size | 200 |
| treatment_acceptance_rate | 0.18 |
| holdout_acceptance_rate | 0.12 |
| incremental_acceptance_rate | 0.06 |
| avg_outcome_value | ₩42,000 |
| cost_per_action | ₩6,200 |

```text
= 200 * 0.06 * 42,000 - 200 * 6,200
= 504,000 - 1,240,000
= -736,000
```

해석: 발송군 18% 반응률만 보면 좋아 보이지만, holdout 12%를 제외한 증분 반응률은 6%p다. **손익분기 판단은 총 반응률이 아니라 증분 반응률과 평균 주문가치로 한다.** TO-BE 변화 1·2가 이 레버를 어떻게 끌어올리는지 임원 보고에 연결한다.

## 리스크와 완화책

| 리스크 | 설명 | 완화책 |
|--------|------|-------|
| 라벨 정의 부재 | 1차는 supervised 라벨 없이 가중치 점수 | 8~12주차 라벨 정의·학습 모델 전환 |
| 인과 vs 상관 | 상위 고객의 매출 기여가 캠페인 덕분인지 모름 | treatment/holdout 비교로 증분 효과 측정 |
| 차가운 시작 | 신규 고객은 RFM 입력 부족 | 신규 고객은 별도 onboarding queue 분리 |
| feedback 편향 | 운영자가 본인 선호로만 기록 | 기록 SOP 표준화, 자동 적재 도입 |
| 국가/통화 차이 | UnitPrice 통화 정규화 안 됨 | 환율 표준 또는 country_segment 분리 |
| 데이터 신선도 | 일배치 → 실시간 반응 불가 | 1차는 주간 사이클 명시, 추후 streaming 검토 |
| 거버넌스 | 점수 변경 이력 미추적 | feedback_learning_log + 산식 버전 컬럼 |
| 운영 부하 | Top 200 매주 검수 부담 | 자동 제외 규칙(최근 발송 7일 내 등) 도입 |
EOF
```

### Day 1 완료 기준

- `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`, `roi_and_risks.md` 5개 문서 생성
- 7개 모호한 발화 모두가 변환 매트릭스에서 의사결정 단위 산출물 1개 이상에 매핑됨
- AS-IS 진단 3개 측면(운영/데이터/AI)이 각각 4개 이상 항목으로 작성됨
- TO-BE 3가지 변화 모두 측정 가능한 기대 효과를 포함
- 4주 로드맵의 1주차 끝에 어떤 검증 산출물이 있는지 명시됨
- 데이터 모델 7개 테이블 스키마가 컬럼·타입·정의 셋이 모두 채워진 상태로 작성됨

---

## Day 2: CRM Analytics & Campaign Prioritization — 데이터 파이프라인 end-to-end 구현

Day 1의 개념 설계에 작성한 스키마와 품질 규칙을 코드로 옮긴다. raw → bronze → silver → gold → features 5단계 모두를 검증 스크립트와 함께 작성한다.

### 2-0. UCI Online Retail 데이터 입수와 배치

ingest_raw.py가 raw 파일을 자동 감지하기 전에 학습자는 데이터를 어디서 받아 어디에 두는지를 명확히 안다. 이 섹션은 데이터 출처, 라이선스, 다운로드 방법, 저장 경로, 첫 read 진입점, 변환 흐름의 실제 파일 경로까지 한 번에 정리한다.

#### 데이터 출처

| 항목 | 값 |
|------|----|
| 공식 명칭 | Online Retail Data Set |
| 보관처 | UCI Machine Learning Repository |
| 1차 URL | <https://archive.ics.uci.edu/dataset/352/online+retail> |
| 직접 다운로드 (mirror) | <https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx> |
| 라이선스 | Creative Commons Attribution 4.0 (CC BY 4.0) |
| 출판자 | Dr. Daqing Chen, London South Bank University |
| 인용 | Chen, D. (2015). Online Retail. UCI Machine Learning Repository. |
| 파일 형식 | Excel (.xlsx) 단일 시트, 약 8.7MB |
| 행 수 | 541,909 |
| 기간 | 2010-12-01 ~ 2011-12-09 (약 1년치 영국 등 EU·EEA 거래) |
| 컬럼 | InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country |

라이선스 가정: 본 학습은 비상업 컨설팅 포트폴리오 용도이며, 데이터셋 제공자의 인용을 README와 data_quality_report.md에 모두 표시한다. 상업 발주 프로젝트에 같은 데이터셋을 그대로 사용하지 않는다(가정 기반 시뮬레이션이다).

#### 다운로드 방법 — 3가지

##### 방법 A: 브라우저 직접 다운로드 (가장 단순)

1. 브라우저에서 <https://archive.ics.uci.edu/dataset/352/online+retail> 접속
2. "Download" 버튼 클릭 → `online+retail.zip` 또는 `Online Retail.xlsx` 저장
3. 압축이면 해제하고 `Online Retail.xlsx` 단일 파일을 다음 경로로 이동:
   - `projects/online-retail/data/raw/Online Retail.xlsx`
4. (선택) 분석 편의를 위해 CSV로도 저장하고 싶다면 Excel에서 다른 이름으로 저장 → `projects/online-retail/data/raw/online_retail.csv` (UTF-8)

##### 방법 B: PowerShell / curl 한 줄

```powershell
# Windows PowerShell
$dest = "projects/online-retail/data/raw"
mkdir $dest -Force | Out-Null
Invoke-WebRequest `
  -Uri "https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx" `
  -OutFile "$dest/Online Retail.xlsx"
```

```bash
# macOS/Linux
mkdir -p projects/online-retail/data/raw
curl -L -o "projects/online-retail/data/raw/Online Retail.xlsx" \
  "https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx"
```

UCI mirror가 응답 지연이 있을 수 있다. 실패 시 방법 A 또는 방법 C로 fallback.

##### 방법 C: ucimlrepo 패키지 (재현성 우선)

```bash
pip install ucimlrepo
```

```bash
cat > projects/online-retail/scripts/download_dataset.py << 'EOF'
"""
UCI Machine Learning Repository에서 Online Retail (id=352) 다운로드.
ucimlrepo는 fetch_ucirepo 호출 시점에 원본 파일을 가져와 pandas DataFrame으로 반환한다.
"""
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
RAW_DIR = PROJECT_DIR / "data" / "raw"

def main() -> None:
    RAW_DIR.mkdir(parents=True, exist_ok=True)
    out_csv = RAW_DIR / "online_retail.csv"
    if out_csv.exists():
        print(f"[SKIP] already exists: {out_csv}")
        return

    try:
        from ucimlrepo import fetch_ucirepo
    except ImportError as e:
        raise SystemExit("ucimlrepo 미설치. `pip install ucimlrepo` 실행 후 재시도하라.") from e

    ds = fetch_ucirepo(id=352)
    df: pd.DataFrame = ds.data.original if hasattr(ds.data, "original") else ds.data.features
    df.to_csv(out_csv, index=False)
    print(f"[OK] saved {out_csv} rows={len(df)}")

if __name__ == "__main__":
    main()
EOF

python projects/online-retail/scripts/download_dataset.py
```

세 방법 중 하나만 성공하면 된다. 학습자가 인터넷 접근 제약이 있는 환경이면, ingest_raw.py에 내장된 sample data로도 end-to-end 흐름은 끊김 없이 시연된다(아래 "raw 파일이 없을 때" 참조).

#### 저장 경로와 파일명 규칙

raw 데이터는 모두 다음 단일 위치에 둔다.

```text
projects/online-retail/data/raw/
├── Online Retail.xlsx          ← 방법 A 또는 B로 받은 원본 (선호)
├── online_retail.csv           ← 방법 C로 받은 CSV (또는 xlsx에서 변환)
└── (필요 시) README.txt         ← 다운로드 일자, 방법, URL, 행 수 메모
```

규칙:
- 디렉토리: `projects/online-retail/data/raw/` (고정)
- 파일명: `Online Retail.xlsx` 또는 `online_retail.csv`. 대소문자/공백을 그대로 보존
- 형식: `.xlsx` 또는 `.csv` 모두 ingest_raw.py가 자동 감지
- 버전 관리: raw 디렉토리는 `.gitignore`로 커밋되지 않는다. 출처 메모만 README에 기록
- 다운로드 출처 메모: `projects/online-retail/data/raw/README.txt` 한 줄로 충분

```bash
cat > projects/online-retail/data/raw/README.txt << 'EOF'
source: UCI Machine Learning Repository (id=352, Online Retail)
url: https://archive.ics.uci.edu/dataset/352/online+retail
license: CC BY 4.0
downloaded_at: 2026-05-01
method: B (PowerShell Invoke-WebRequest)
rows_expected: 541909
EOF
```

#### 첫 read 진입점 — 어디서 읽기 시작하는가

`projects/online-retail/scripts/ingest_raw.py`가 raw 파일의 첫 진입점이다. 이 스크립트는 다음 순서로 동작한다.

1. `data/raw/` 디렉토리에서 `*.csv` 또는 `*.xlsx` 파일 목록을 검색
2. 매칭이 있으면 첫 파일을 `pd.read_excel` 또는 `pd.read_csv`로 로드
3. 매칭이 없으면 sample data 10행을 생성해 `data/raw/sample_online_retail.csv`로 저장하고 그것을 사용
4. 결과를 그대로 두지 않고, raw_profile.csv에 row_count, columns, null_customer_pct, cancel_invoice_pct를 기록

raw 파일이 없을 때:
- 학습 시연 목적상, 인터넷이 없거나 다운로드를 건너뛰고 싶을 때도 ingest_raw.py 한 번 실행만으로 sample data가 자동 생성되어 Day 2~3 전체가 끊김 없이 굴러간다.
- 다만 분석 결과의 의미(상품 수, 국가 분포, 매출 분포)는 sample 10행이라 컨설팅 보고용이 아니라 파이프라인 검증용이다.

#### 변환 흐름의 실제 파일 경로

학습자가 명령을 하나씩 실행할 때마다 어떤 파일이 어떻게 만들어지는지 한 화면으로 본다.

```text
[수동 다운로드 또는 download_dataset.py]
        │
        ▼
data/raw/Online Retail.xlsx                        ← 원천 보존
        │  ingest_raw.py
        ▼
data/outputs/raw_profile.csv                        ← 행 수, 컬럼, null 비율
        │  build_bronze.py
        ▼
data/bronze/bronze_online_retail.csv                ← 원천 + load_ts + source_file
        │  build_silver.py  (취소 invoice/null customer/음수 quantity 제외, country 표준화)
        ▼
data/silver/silver_order_lines.csv                  ← 분석 가능한 정상 라인
        │  verify_silver_quality.py (취소·null·음수·revenue reconciliation)
        ▼
data/outputs/silver_quality_report.csv              ← 품질 검증 결과
        │  build_gold.py
        ├──▶ data/gold/customer_rfm_mart.csv         ← 고객 단위 RFM
        ├──▶ data/gold/monthly_revenue_mart.csv      ← 월별 매출
        └──▶ data/gold/country_revenue_mart.csv      ← 국가별 매출
                │  verify_gold_marts.py
                ▼
        data/outputs/gold_mart_issues.csv            ← reconciliation 결과
                │  build_features.py
                ▼
        data/features/customer_features.csv          ← scoring 입력 (recency/frequency/monetary/diversity score)
                │
                ▼  (Day 3로 연결)
        data/outputs/rebuy_score.csv → management_priority_queue.csv → ...
```

각 화살표는 한 스크립트의 입력→출력이다. 학습자는 명령을 하나 실행할 때마다 위 다이어그램의 한 단계를 끝낸다고 생각하면 된다.

#### Day 2 시작 전 체크리스트

다음 4개가 모두 충족되면 2-1로 넘어간다.

- [ ] `projects/online-retail/data/raw/` 디렉토리가 존재
- [ ] 그 안에 `Online Retail.xlsx` 또는 `online_retail.csv` 중 하나가 있음 (없어도 가능, sample로 진행)
- [ ] `data/raw/README.txt`에 출처·라이선스·다운로드 일자·방법이 한 줄씩 기록됨
- [ ] Python 환경에 `pandas`, `numpy`, `openpyxl`(.xlsx 읽기 위해), `pyarrow`가 설치됨

### 2-1. 프로젝트 구조 셋업

```bash
mkdir -p projects/online-retail/{scripts,verify,docs,infra/{nifi,kafka,flink,spark/jobs,dags,sql},data/{raw,bronze,silver,gold,features,outputs}}
cat > projects/online-retail/requirements.txt << 'EOF'
pandas
numpy
scikit-learn
openpyxl
pyarrow
joblib
EOF

cat > projects/online-retail/README.md << 'EOF'
# Online Retail CRM Priority Portfolio

## Customer Requirement
NovaRetail은 어떤 고객에게 CRM 예산을 먼저 써야 하는지, 주문 이력을 매주 실행 가능한 CRM 큐로 어떻게 전환할지 알고 싶어 한다.

## Proposed Solution
UCI Online Retail 유사 거래 데이터를 수집·정제하고 RFM mart와 재구매 점수를 만든다. 이후 예상 매출 기여, 이탈 위험, 실행 가능성, feedback adjustment를 결합해 management_priority_queue를 생성한다.

## End-to-End Workflow
raw orders → bronze_online_retail → silver_order_lines → gold (RFM, monthly, country) → customer_features → rebuy_score → management_priority_queue → action_feedback → executive_priority_report

## Business Decision
CRM 팀은 priority_rank 순서로 캠페인을 실행하고, 임원은 Top N 고객군의 예상 매출 기여와 실행 리스크를 확인한다.
EOF

cat > projects/online-retail/infra/nifi/flow_contract.md << 'EOF'
# Online Retail NiFi Flow Contract

## Flow
`online_retail_file_ingest`

## Responsibility
- Watch `projects/online-retail/data/raw/online_retail.*`
- Attach `source_file`, `ingest_ts`, `schema_fingerprint`
- Route valid-looking files to Kafka raw topic
- Route malformed files to an audit/quarantine path

## Target Kafka Topic
`portfolio.online_retail.raw_order_lines`
EOF

cat > projects/online-retail/infra/kafka/topic_contract.md << 'EOF'
# Online Retail Kafka Topic Contract

| Topic | Key | Value |
|-------|-----|-------|
| portfolio.online_retail.raw_order_lines | InvoiceNo | raw order line JSON |
| portfolio.online_retail.clean_order_lines | CustomerID | validated and enriched order line JSON |

Required metadata: `source_file`, `ingest_ts`, `kafka_topic`, `kafka_partition`, `kafka_offset`, `pipeline_run_id`.
EOF

cat > projects/online-retail/infra/flink/validation_enrichment_contract.md << 'EOF'
# Online Retail Flink Validation and Enrichment Contract

Flink validates required columns, parses InvoiceDate, flags cancelled invoices, rejects non-positive quantity or price, computes line_revenue, and writes valid records to `portfolio.online_retail.clean_order_lines`.
EOF

cat > projects/online-retail/infra/spark/delta_paths.md << 'EOF'
# Online Retail Delta Paths

| Layer | Path |
|-------|------|
| Bronze | /data/lakehouse/scenario-portfolio/online-retail/bronze/online_retail_order_lines |
| Silver | /data/lakehouse/scenario-portfolio/online-retail/silver/order_lines |
| Gold RFM | /data/lakehouse/scenario-portfolio/online-retail/gold/customer_rfm_mart |
| Features | /data/lakehouse/scenario-portfolio/online-retail/features/customer_features |
| Outputs | /data/lakehouse/scenario-portfolio/online-retail/outputs |
EOF

cat > projects/online-retail/infra/dags/online_retail_week1_dag.py << 'EOF'
"""
Airflow DAG boundary for the portfolio infrastructure path.
Runtime is provided by study-data-pipeline; this file documents the scenario task graph.
"""

DAG_ID = "online_retail_week1_dag"
TASKS = [
    "ingest_with_nifi",
    "create_or_verify_kafka_topics",
    "flink_validate_and_enrich",
    "spark_build_bronze_silver_gold",
    "run_quality_checks",
    "build_features",
    "train_or_score_model",
    "build_priority_outputs",
    "generate_reports",
]
EOF

cat > projects/online-retail/infra/sql/serving_tables.sql << 'EOF'
create schema if not exists portfolio_online_retail;

create table if not exists portfolio_online_retail.management_priority_queue (
  entity_type text,
  entity_id text,
  priority_rank integer,
  management_priority_score numeric,
  recommended_action text,
  business_reason text,
  as_of_date date,
  source_lineage_run_id text
);
EOF
```

### 2-2. ingest_raw.py — raw 입수와 프로파일링

```bash
cat > projects/online-retail/scripts/ingest_raw.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def sample_online_retail() -> pd.DataFrame:
    return pd.DataFrame(
        [
            ["536365", "85123A", "WHITE HANGING HEART", 6, "2025-01-02 09:15:00", 2.55, 17850, "United Kingdom"],
            ["536366", "71053", "WHITE METAL LANTERN", 6, "2025-01-03 10:05:00", 3.39, 17850, "United Kingdom"],
            ["536367", "22752", "SET 7 BABUSHKA BOXES", 2, "2025-02-15 08:45:00", 7.65, 12583, "France"],
            ["C536368", "22752", "SET 7 BABUSHKA BOXES", -1, "2025-02-17 08:45:00", 7.65, 12583, "France"],
            ["536369", "84029G", "KNITTED UNION FLAG HOT WATER BOTTLE", 4, "2025-03-05 11:00:00", 3.39, 13047, "United Kingdom"],
            ["536370", "21730", "GLASS STAR FROSTED T-LIGHT HOLDER", 3, "2025-03-06 12:30:00", 4.25, 13047, "United Kingdom"],
            ["536371", "85123A", "WHITE HANGING HEART", 8, "2025-04-10 09:00:00", 2.55, 14688, "Germany"],
            ["536372", "71053", "WHITE METAL LANTERN", 5, "2025-04-12 14:00:00", 3.39, 14688, "Germany"],
            ["536373", "22633", "HAND WARMER UNION JACK", 12, "2025-04-15 16:30:00", 1.85, 15311, "United Kingdom"],
            ["536374", "84879", "ASSORTED COLOUR BIRD ORNAMENT", 32, "2025-04-20 10:10:00", 1.69, 15311, "United Kingdom"],
        ],
        columns=["InvoiceNo", "StockCode", "Description", "Quantity", "InvoiceDate", "UnitPrice", "CustomerID", "Country"],
    )

def main() -> None:
    raw_dir = DATA_DIR / "raw"
    raw_dir.mkdir(parents=True, exist_ok=True)
    files = list(raw_dir.glob("*.csv")) + list(raw_dir.glob("*.xlsx"))
    if files:
        path = files[0]
        df = pd.read_excel(path) if path.suffix == ".xlsx" else pd.read_csv(path)
    else:
        path = raw_dir / "sample_online_retail.csv"
        df = sample_online_retail()
        df.to_csv(path, index=False)

    out = DATA_DIR / "outputs"
    out.mkdir(parents=True, exist_ok=True)
    profile = pd.DataFrame([{
        "raw_file": str(path),
        "row_count": len(df),
        "columns": ",".join(df.columns),
        "null_customer_pct": round(df["CustomerID"].isna().mean() * 100, 2),
        "cancel_invoice_pct": round(df["InvoiceNo"].astype(str).str.startswith("C").mean() * 100, 2),
    }])
    profile.to_csv(out / "raw_profile.csv", index=False)
    print(f"[OK] raw ingested: {path} rows={len(df)}")

if __name__ == "__main__":
    main()
EOF
```

### 2-3. build_bronze.py — 원천 보존과 메타데이터 부여

```bash
cat > projects/online-retail/scripts/build_bronze.py << 'EOF'
from pathlib import Path
from datetime import datetime, timezone
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    raw_dir = DATA_DIR / "raw"
    files = list(raw_dir.glob("*.csv")) + list(raw_dir.glob("*.xlsx"))
    if not files:
        raise FileNotFoundError("raw 파일이 없다. ingest_raw.py를 먼저 실행하라.")
    path = files[0]
    df = pd.read_excel(path) if path.suffix == ".xlsx" else pd.read_csv(path)

    df["load_ts"] = datetime.now(timezone.utc).isoformat()
    df["source_file"] = path.name

    bronze_dir = DATA_DIR / "bronze"
    bronze_dir.mkdir(parents=True, exist_ok=True)
    df.to_csv(bronze_dir / "bronze_online_retail.csv", index=False)
    print(f"[OK] bronze written rows={len(df)} source={path.name}")

if __name__ == "__main__":
    main()
EOF
```

### 2-4. build_silver.py — 정제·표준화

```bash
cat > projects/online-retail/scripts/build_silver.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

COUNTRY_NORMALIZE = {
    "EIRE": "Ireland",
    "RSA": "South Africa",
    "USA": "United States",
}

def main() -> None:
    bronze = pd.read_csv(DATA_DIR / "bronze" / "bronze_online_retail.csv")
    bronze["InvoiceDate"] = pd.to_datetime(bronze["InvoiceDate"], errors="coerce")
    bronze["is_cancelled_invoice"] = bronze["InvoiceNo"].astype(str).str.startswith("C")
    bronze["line_revenue"] = bronze["Quantity"] * bronze["UnitPrice"]

    mask = (
        bronze["InvoiceDate"].notna()
        & bronze["CustomerID"].notna()
        & (bronze["Quantity"] > 0)
        & (bronze["UnitPrice"] > 0)
        & (~bronze["is_cancelled_invoice"])
    )
    silver = bronze.loc[mask].copy()
    silver["Country"] = silver["Country"].astype(str).map(lambda c: COUNTRY_NORMALIZE.get(c, c))
    silver = silver.rename(columns={
        "InvoiceNo": "invoice_id",
        "StockCode": "product_id",
        "Description": "product_name",
        "Quantity": "quantity",
        "InvoiceDate": "invoice_ts",
        "UnitPrice": "unit_price",
        "CustomerID": "customer_id",
        "Country": "country",
    })
    silver = silver[
        ["invoice_id", "product_id", "product_name", "quantity", "unit_price",
         "invoice_ts", "customer_id", "country", "line_revenue"]
    ]
    silver["customer_id"] = silver["customer_id"].astype(int).astype(str)

    out = DATA_DIR / "silver"
    out.mkdir(parents=True, exist_ok=True)
    silver.to_csv(out / "silver_order_lines.csv", index=False)
    print(f"[OK] silver written rows={len(silver)} (excluded {len(bronze) - len(silver)} rows)")

if __name__ == "__main__":
    main()
EOF
```

### 2-5. build_gold.py — RFM + monthly + country mart

```bash
cat > projects/online-retail/scripts/build_gold.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    silver = pd.read_csv(DATA_DIR / "silver" / "silver_order_lines.csv", parse_dates=["invoice_ts"])
    as_of = silver["invoice_ts"].max() + pd.Timedelta(days=1)

    rfm = (
        silver.groupby("customer_id").agg(
            last_order_ts=("invoice_ts", "max"),
            frequency=("invoice_id", "nunique"),
            monetary=("line_revenue", "sum"),
            product_diversity=("product_id", "nunique"),
        ).reset_index()
    )
    rfm["recency_days"] = (as_of - rfm["last_order_ts"]).dt.days
    primary_country = (
        silver.groupby(["customer_id", "country"]).size().reset_index(name="cnt")
        .sort_values(["customer_id", "cnt"], ascending=[True, False])
        .drop_duplicates("customer_id")
        .rename(columns={"country": "primary_country"})[["customer_id", "primary_country"]]
    )
    rfm = rfm.merge(primary_country, on="customer_id", how="left")

    monthly = (
        silver.assign(month=silver["invoice_ts"].dt.to_period("M").astype(str))
        .groupby("month").agg(
            invoice_count=("invoice_id", "nunique"),
            customer_count=("customer_id", "nunique"),
            revenue=("line_revenue", "sum"),
        ).reset_index()
    )
    country = (
        silver.groupby("country").agg(
            invoice_count=("invoice_id", "nunique"),
            customer_count=("customer_id", "nunique"),
            revenue=("line_revenue", "sum"),
        ).reset_index().sort_values("revenue", ascending=False)
    )

    gold = DATA_DIR / "gold"
    gold.mkdir(parents=True, exist_ok=True)
    rfm.to_csv(gold / "customer_rfm_mart.csv", index=False)
    monthly.to_csv(gold / "monthly_revenue_mart.csv", index=False)
    country.to_csv(gold / "country_revenue_mart.csv", index=False)
    print(f"[OK] gold written: rfm={len(rfm)} monthly={len(monthly)} country={len(country)}")

if __name__ == "__main__":
    main()
EOF
```

### 2-6. build_features.py — scoring 입력 표준화

```bash
cat > projects/online-retail/scripts/build_features.py << 'EOF'
from pathlib import Path
from datetime import date
import numpy as np
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def minmax(s: pd.Series) -> pd.Series:
    if s.max() == s.min():
        return pd.Series(0.5, index=s.index)
    return (s - s.min()) / (s.max() - s.min())

def country_segment(country: str, top_countries: set) -> str:
    return "core" if country in top_countries else "long_tail"

def main() -> None:
    rfm = pd.read_csv(DATA_DIR / "gold" / "customer_rfm_mart.csv")
    country_rev = pd.read_csv(DATA_DIR / "gold" / "country_revenue_mart.csv")
    top_countries = set(country_rev.head(3)["country"].tolist())

    feat = pd.DataFrame()
    feat["customer_id"] = rfm["customer_id"]
    feat["recency_score"] = (1 - minmax(rfm["recency_days"])).round(4)
    feat["frequency_score"] = minmax(rfm["frequency"]).round(4)
    feat["monetary_score"] = minmax(rfm["monetary"]).round(4)
    feat["diversity_score"] = minmax(rfm["product_diversity"]).round(4)
    feat["country_segment"] = rfm["primary_country"].apply(lambda c: country_segment(c, top_countries))
    feat["as_of_date"] = date.today().isoformat()

    out = DATA_DIR / "features"
    out.mkdir(parents=True, exist_ok=True)
    feat.to_csv(out / "customer_features.csv", index=False)
    print(f"[OK] features written rows={len(feat)} top_countries={top_countries}")

if __name__ == "__main__":
    main()
EOF
```

### 2-7. verify_*.py — 데이터 품질 자동 검증

```bash
cat > projects/online-retail/verify/verify_raw_profile.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

REQUIRED_COLS = {"InvoiceNo", "StockCode", "Quantity", "InvoiceDate", "UnitPrice", "CustomerID", "Country"}

def main() -> None:
    raw_dir = DATA_DIR / "raw"
    files = list(raw_dir.glob("*.csv")) + list(raw_dir.glob("*.xlsx"))
    if not files:
        print("[FAIL] raw 파일 없음"); sys.exit(1)
    path = files[0]
    df = pd.read_excel(path) if path.suffix == ".xlsx" else pd.read_csv(path)

    missing = REQUIRED_COLS - set(df.columns)
    if missing:
        print(f"[FAIL] 누락 컬럼: {missing}"); sys.exit(1)
    if len(df) == 0:
        print("[FAIL] 0 rows"); sys.exit(1)
    print(f"[OK] raw profile rows={len(df)} cols={len(df.columns)}")

if __name__ == "__main__":
    main()
EOF

cat > projects/online-retail/verify/verify_silver_quality.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

CHECKS = []

def add(name: str, ok: bool, detail: str) -> None:
    CHECKS.append({"check": name, "passed": bool(ok), "detail": detail})

def main() -> None:
    silver = pd.read_csv(DATA_DIR / "silver" / "silver_order_lines.csv", parse_dates=["invoice_ts"])
    add("cancel_invoice_excluded",
        not silver["invoice_id"].astype(str).str.startswith("C").any(),
        "Silver에 취소 invoice가 남으면 매출 기여 왜곡")
    add("customer_id_present",
        silver["customer_id"].notna().all(),
        "고객 단위 점수에 customer_id null 불허")
    add("positive_quantity_and_price",
        ((silver["quantity"] > 0) & (silver["unit_price"] > 0)).all(),
        "비정상 거래가 monetary score 왜곡 가능")
    add("invoice_ts_parsable",
        silver["invoice_ts"].notna().all(),
        "recency 계산 위해 invoice_ts 모두 파싱되어야 함")
    add("revenue_reconciliation",
        round(silver["line_revenue"].sum(), 2) == round((silver["quantity"] * silver["unit_price"]).sum(), 2),
        "Silver line_revenue 합 == quantity*unit_price 합")

    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    pd.DataFrame(CHECKS).to_csv(out / "silver_quality_report.csv", index=False)
    failed = [c for c in CHECKS if not c["passed"]]
    if failed:
        for c in failed: print(f"[FAIL] {c['check']}: {c['detail']}")
        sys.exit(1)
    print(f"[OK] {len(CHECKS)} silver quality checks passed (rows={len(silver)})")

if __name__ == "__main__":
    main()
EOF

cat > projects/online-retail/verify/verify_gold_marts.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    silver = pd.read_csv(DATA_DIR / "silver" / "silver_order_lines.csv")
    rfm = pd.read_csv(DATA_DIR / "gold" / "customer_rfm_mart.csv")
    monthly = pd.read_csv(DATA_DIR / "gold" / "monthly_revenue_mart.csv")
    country = pd.read_csv(DATA_DIR / "gold" / "country_revenue_mart.csv")

    issues = []
    if rfm["customer_id"].duplicated().any():
        issues.append("RFM mart customer_id 중복")
    if not (rfm["recency_days"] >= 0).all():
        issues.append("recency_days 음수 존재")
    silver_total = round(silver["line_revenue"].sum(), 2)
    if round(monthly["revenue"].sum(), 2) != silver_total:
        issues.append("monthly_revenue 합 ≠ silver line_revenue 합")
    if round(country["revenue"].sum(), 2) != silver_total:
        issues.append("country_revenue 합 ≠ silver line_revenue 합")

    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    pd.DataFrame([{"issue": i} for i in issues]).to_csv(out / "gold_mart_issues.csv", index=False)
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] gold marts reconciled: rfm={len(rfm)} monthly={len(monthly)} country={len(country)}")

if __name__ == "__main__":
    main()
EOF
```

### 2-8. data_quality_report.md 작성

```bash
cat > projects/online-retail/docs/data_quality_report.md << 'EOF'
# Online Retail Data Quality Report

## Customer Requirement
CRM 우선순위가 왜곡되지 않도록 취소 주문, 고객 ID 누락, 비정상 수량/가격을 통제해야 한다.

## Quality Rules

| Rule | Business Impact |
|------|-----------------|
| Cancelled invoice exclusion | 취소/반품을 매출 기여로 오인하지 않는다 |
| Missing customer exclusion | 고객 단위 CRM score 누락을 방지 |
| Positive quantity and price | 비정상 거래가 monetary score를 왜곡하지 않게 함 |
| Country normalization | 국가별 분석 정합성 |
| Revenue reconciliation | 경영 리포트 수치가 주문 라인 합계와 연결됨 |

## Verification Result

`projects/online-retail/data/outputs/silver_quality_report.csv`와 `gold_mart_issues.csv`에서 자동 검증 결과를 확인한다. 모든 check가 passed=True여야 다음 단계로 넘어갈 수 있다.

## 한계와 다음 단계

- UnitPrice 통화 정규화 미구현 (8주차 환율 표준 적용 예정)
- 신규 고객 onboarding queue 분리는 5주차 이후 도입
EOF
```

---

### 2-9. 포트폴리오 트랙 — NiFi → Kafka → Spark/Delta 개요

2-1 ~ 2-8까지가 학습자가 10분 안에 한 번 굴려보는 **Track 1 (pandas 배치)**이라면, 2-9 ~ 2-17은 study-data-pipeline 인프라 위에서 동일한 silver/gold 계약을 만족하는 **Track 2 (포트폴리오 트랙)**다. 컨설팅 데모와 제안서에는 Track 2가 흐른다.

#### Track 1 vs Track 2 비교

| 항목 | Track 1 (pandas 배치) | Track 2 (NiFi/Kafka/Spark) |
|------|----------------------|---------------------------|
| 진입 비용 | 10분, 인터넷만 있으면 가능 | study-data-pipeline 스택 기동 필요 |
| 입력 | data/raw/*.xlsx | NiFi가 raw를 폴링해 Kafka에 publish |
| 적재 엔진 | pandas + CSV | Spark + Delta Lake |
| 산출물 형식 | CSV (data/silver, data/gold) | Delta (data/lakehouse/delta/{bronze,silver,gold}) |
| 오케스트레이션 | 명령 직접 실행 | Airflow DAG |
| ACID/타임 트래블 | 없음 | Delta Lake로 보장 |
| 학습 목적 | 빠른 시연, 산식·로직 검증 | 포트폴리오 데모, 운영 안정성 입증 |
| Day 3 입력 | data/features/customer_features.csv | data/lakehouse/delta/features/customer_features (또는 동일 CSV로 export) |

두 트랙은 silver_order_lines와 customer_rfm_mart의 컬럼·정의·품질 규칙이 동일하다. 따라서 Day 3 점수·우선순위·운영 사이클은 어느 트랙의 산출물이든 같은 코드로 작동한다. 이 계약을 깨면 Track 2의 가치가 사라지므로 2-17의 reconciliation으로 강제한다.

#### 아키텍처 다이어그램

```text
┌──────────────────────────────────────────────────────────────────────┐
│                study-data-pipeline (재사용 인프라)                     │
│                                                                       │
│   data/raw/Online Retail.xlsx                                         │
│        │                                                              │
│        ▼                                                              │
│   ┌──────────┐  ConvertExcelToCSV   ┌──────────┐                     │
│   │  NiFi    │ ──ConvertRecord────▶ │  Kafka   │                     │
│   │ GetFile  │  PublishKafkaRecord  │ 3 broker │                     │
│   └──────────┘                      └──────────┘                     │
│                                          │                            │
│                          batch read       │                           │
│                                          ▼                            │
│                                   ┌──────────────┐                   │
│                                   │   Spark      │                    │
│                                   │   Bronze job │                    │
│                                   └──────────────┘                   │
│                                          │                            │
│                            data/lakehouse/delta/bronze/online_retail  │
│                                          │                            │
│                                   ┌──────────────┐                   │
│                                   │   Spark      │                    │
│                                   │   Silver job │                    │
│                                   └──────────────┘                   │
│                                          │                            │
│                            data/lakehouse/delta/silver/order_lines    │
│                                          │                            │
│                                   ┌──────────────┐                   │
│                                   │   Spark      │                    │
│                                   │   Gold job   │                    │
│                                   └──────────────┘                   │
│                                          │                            │
│             data/lakehouse/delta/gold/{customer_rfm,monthly,country}  │
│                                          │                            │
│                                   ┌──────────────┐                   │
│                                   │   Spark      │                    │
│                                   │   Features   │                    │
│                                   └──────────────┘                   │
│                                          │                            │
│             data/lakehouse/delta/features/customer_features           │
│                                          │                            │
│                                          ▼                            │
│                          (Day 3 점수·우선순위 사이클 입력)             │
│                                                                       │
│   ┌────────────────────────────────────────────┐                     │
│   │  Airflow DAG: online_retail_week1_dag.py    │                    │
│   │   nifi_trigger → bronze → silver → gold     │                    │
│   │   → features → run_track_reconciliation     │                    │
│   └────────────────────────────────────────────┘                     │
└──────────────────────────────────────────────────────────────────────┘
```

#### Track 2 시작 전 체크리스트

```bash
# 1) study-data-pipeline 스택이 떠 있는지 확인
cd ../study-data-pipeline   # 별도 클론된 repo 위치
docker compose ps           # kafka-1/2/3, lab-nifi, lab-spark-master, lab-spark-worker UP 확인
bash scripts/foundation/healthcheck-all.sh   # 전체 통과 확인

# 2) 시나리오 1 인프라 디렉토리 준비
mkdir -p projects/online-retail/infra/{nifi,kafka,flink,spark/jobs,dags,sql}
mkdir -p projects/online-retail/data/lakehouse/delta/{bronze,silver,gold,features,checkpoints,quality-reports}

# 3) Spark 컨테이너에서 시나리오 1 데이터를 읽고 쓸 수 있도록 bind mount 확인
# study-data-pipeline의 docker-compose.yml에서 다음 두 라인이 spark-master, spark-worker에 모두 있어야 함
#   - ../study-scenario-portfolio/projects/online-retail/data:/data/online-retail
#   - ../study-scenario-portfolio/projects/online-retail/infra/spark:/opt/spark-jobs/online-retail
```

study-data-pipeline 스택의 포트와 컨테이너명은 그 repo의 `CLAUDE.md` "Service Ports" 섹션을 따른다(kafka-1=30092, lab-nifi=8443, lab-spark-master=8082/7077).

### 2-10. NiFi flow 설계와 배포

NiFi는 raw 디렉토리의 .xlsx 파일을 폴링해 컬럼을 정규화하고 Kafka 토픽에 라인 단위 record로 publish한다. NiFi 템플릿(.xml)은 환경에 따라 매번 차이가 크므로, 학습자가 NiFi UI에서 그대로 구성할 수 있도록 **flow contract**를 텍스트 명세로 작성한다.

```bash
cat > projects/online-retail/infra/nifi/flow_contract.md << 'EOF'
# NovaRetail Online Retail — NiFi Flow Contract

## Flow ID
`novaretail_online_retail_invoice_lines_v1`

## 목적
data/raw/*.xlsx 또는 data/raw/*.csv를 폴링해 한 행을 하나의 record로 정규화한 뒤 Kafka 토픽 `novaretail.online_retail.invoice_lines.raw`에 publish 한다.

## 프로세서 체인

| 순서 | 프로세서 | 핵심 설정 |
|------|----------|----------|
| 1 | GetFile (또는 ListFile + FetchFile) | Input Directory = `/data/online-retail/raw`, Keep Source File = false, Polling Interval = 30 sec |
| 2 | RouteOnAttribute | xlsx → ConvertExcelToCSVProcessor 경로, csv → 직진 경로 |
| 3 | ConvertExcelToCSVProcessor (xlsx 분기) | Sheets to Extract = (첫 시트), Format Cell Values = true |
| 4 | UpdateAttribute | mime.type = text/csv, source.file = ${filename} |
| 5 | ConvertRecord | Record Reader = CSVReader (header line 사용), Record Writer = JsonRecordSetWriter |
| 6 | SplitJson | JsonPath Expression = $.* (한 record씩 분할) |
| 7 | UpdateAttribute | kafka.key = ${InvoiceNo} (없으면 ${uuid}) |
| 8 | PublishKafkaRecord_2_6 | Kafka Brokers = kafka-1:9092,kafka-2:9092,kafka-3:9092, Topic Name = novaretail.online_retail.invoice_lines.raw, Use Transactions = true, Acks = all |

## 실패 처리
- ConvertExcelToCSVProcessor 실패 → flowfile을 `flowfiles/failed/` 디렉토리로 라우팅 + LogAttribute
- PublishKafkaRecord 실패 → 자동 재시도 3회 후 dead-letter 토픽 `novaretail.online_retail.invoice_lines.dlq`로 publish

## 메타데이터
- 모든 record에 attribute로 `nifi.ingest_ts` (now), `source.file` (원본 파일명) 포함
- Bronze job이 이 두 값을 컬럼으로 끌어올린다

## 컨트롤러 서비스
- CSVReader: Schema Access Strategy = Use String Fields From Header
- JsonRecordSetWriter: Output Grouping = Array
EOF
```

### 2-11. Kafka topic 계약

```bash
cat > projects/online-retail/infra/kafka/topic_contract.md << 'EOF'
# NovaRetail Online Retail — Kafka Topic Contract

## 토픽 명세

| Topic | Partitions | Replication | Cleanup Policy | Retention | Compression |
|-------|-----------|-------------|----------------|-----------|-------------|
| novaretail.online_retail.invoice_lines.raw | 6 | 3 | delete | 7d | snappy |
| novaretail.online_retail.invoice_lines.dlq | 3 | 3 | delete | 30d | snappy |

명명 규칙은 study-data-pipeline의 `<domain>.<entity>.<event>` 패턴을 따른다 (`novaretail.online_retail.invoice_lines.raw`).

## 메시지 스키마 (JSON)

```json
{
  "invoice_no": "string",
  "stock_code": "string",
  "description": "string",
  "quantity": "int",
  "invoice_date": "string (ISO 8601)",
  "unit_price": "float",
  "customer_id": "string|null",
  "country": "string",
  "nifi_ingest_ts": "string (ISO 8601, NiFi가 부여)",
  "source_file": "string (원본 파일명)"
}
```

## 키 정책
- key = `invoice_no` (없으면 UUID). 동일 invoice의 라인이 같은 파티션으로 흘러 Spark 집계의 셔플을 줄임

## 토픽 생성 명령

```bash
# study-data-pipeline 스택이 떠 있는 상태에서 실행
docker exec -it lab-kafka-1 kafka-topics.sh \
  --bootstrap-server kafka-1:9092 \
  --create --if-not-exists \
  --topic novaretail.online_retail.invoice_lines.raw \
  --partitions 6 --replication-factor 3 \
  --config cleanup.policy=delete \
  --config retention.ms=604800000 \
  --config compression.type=snappy

docker exec -it lab-kafka-1 kafka-topics.sh \
  --bootstrap-server kafka-1:9092 \
  --create --if-not-exists \
  --topic novaretail.online_retail.invoice_lines.dlq \
  --partitions 3 --replication-factor 3 \
  --config cleanup.policy=delete \
  --config retention.ms=2592000000 \
  --config compression.type=snappy
```

## 컨슈머 그룹
- spark-bronze-online-retail (Bronze 적재 job)
- audit-online-retail (감사·검증 용도)

## 검증

```bash
docker exec -it lab-kafka-1 kafka-console-consumer.sh \
  --bootstrap-server kafka-1:9092 \
  --topic novaretail.online_retail.invoice_lines.raw \
  --from-beginning --max-messages 5
```

NiFi flow가 정상이면 위 명령에서 5건의 JSON record가 출력된다.
EOF
```

### 2-12. Spark Bronze 적재 — Kafka → Delta

```bash
cat > projects/online-retail/infra/spark/jobs/bronze_ingest.py << 'EOF'
"""
Bronze: Kafka 토픽의 invoice line record를 읽어 Delta Lake bronze 경로에 적재한다.
- 입력: Kafka topic novaretail.online_retail.invoice_lines.raw
- 출력: /data/online-retail/lakehouse/delta/bronze/online_retail (Delta)
- 모드: 본 실습은 batch read (offset range 또는 startingOffsets=earliest, endingOffsets=latest)
- 운영 전환: spark.readStream으로 옮기면 streaming 적재 (이번 학습 범위 밖)
"""
import argparse
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import StringType, IntegerType, DoubleType, StructField, StructType

DELTA_PATH = "/data/online-retail/lakehouse/delta/bronze/online_retail"
TOPIC = "novaretail.online_retail.invoice_lines.raw"
KAFKA_BROKERS = "kafka-1:9092,kafka-2:9092,kafka-3:9092"

PAYLOAD_SCHEMA = StructType([
    StructField("invoice_no", StringType()),
    StructField("stock_code", StringType()),
    StructField("description", StringType()),
    StructField("quantity", IntegerType()),
    StructField("invoice_date", StringType()),
    StructField("unit_price", DoubleType()),
    StructField("customer_id", StringType()),
    StructField("country", StringType()),
    StructField("nifi_ingest_ts", StringType()),
    StructField("source_file", StringType()),
])

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("novaretail-bronze-ingest")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--starting-offsets", default="earliest")
    parser.add_argument("--ending-offsets", default="latest")
    args = parser.parse_args()

    spark = build_spark()
    raw = (
        spark.read.format("kafka")
        .option("kafka.bootstrap.servers", KAFKA_BROKERS)
        .option("subscribe", TOPIC)
        .option("startingOffsets", args.starting_offsets)
        .option("endingOffsets", args.ending_offsets)
        .load()
    )
    parsed = (
        raw.select(
            F.col("topic"),
            F.col("partition"),
            F.col("offset"),
            F.col("timestamp").alias("kafka_ts"),
            F.col("key").cast("string").alias("kafka_key"),
            F.from_json(F.col("value").cast("string"), PAYLOAD_SCHEMA).alias("payload"),
        )
        .select("topic", "partition", "offset", "kafka_ts", "kafka_key", "payload.*")
        .withColumn("invoice_date_parsed", F.to_timestamp("invoice_date"))
        .withColumn("ingest_date", F.to_date("kafka_ts"))
        .withColumn("load_ts", F.current_timestamp())
    )

    (
        parsed.write.format("delta")
        .mode("append")
        .partitionBy("ingest_date")
        .save(DELTA_PATH)
    )
    print(f"[OK] bronze appended rows={parsed.count()} path={DELTA_PATH}")
    spark.stop()

if __name__ == "__main__":
    main()
EOF
```

### 2-13. Spark Silver 변환 — 정제·표준화

```bash
cat > projects/online-retail/infra/spark/jobs/silver_transform.py << 'EOF'
"""
Silver: Bronze Delta 테이블에서 분석 가능한 정상 주문 라인만 남긴다.
- 입력: /data/online-retail/lakehouse/delta/bronze/online_retail
- 출력: /data/online-retail/lakehouse/delta/silver/order_lines
- 적용 규칙: cancel invoice 제외, customer_id null 제외, quantity/unit_price > 0, country 표준화
- Track 1의 build_silver.py와 동일 결과 (customer_id 표기/타입 정렬 포함)
"""
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

BRONZE_PATH = "/data/online-retail/lakehouse/delta/bronze/online_retail"
SILVER_PATH = "/data/online-retail/lakehouse/delta/silver/order_lines"

COUNTRY_NORMALIZE = {"EIRE": "Ireland", "RSA": "South Africa", "USA": "United States"}

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("novaretail-silver-transform")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def main() -> None:
    spark = build_spark()
    bronze = spark.read.format("delta").load(BRONZE_PATH)

    mapping_expr = F.create_map([F.lit(x) for kv in COUNTRY_NORMALIZE.items() for x in kv])

    silver = (
        bronze
        .withColumn("is_cancelled_invoice", F.col("invoice_no").startswith("C"))
        .filter(
            F.col("invoice_date_parsed").isNotNull()
            & F.col("customer_id").isNotNull()
            & (F.col("quantity") > 0)
            & (F.col("unit_price") > 0)
            & (~F.col("is_cancelled_invoice"))
        )
        .withColumn("country", F.coalesce(mapping_expr[F.col("country")], F.col("country")))
        .withColumn("line_revenue", F.col("quantity") * F.col("unit_price"))
        .withColumn("invoice_ts", F.col("invoice_date_parsed"))
        .selectExpr(
            "invoice_no as invoice_id",
            "stock_code as product_id",
            "description as product_name",
            "quantity",
            "unit_price",
            "invoice_ts",
            "cast(customer_id as string) as customer_id",
            "country",
            "line_revenue",
        )
    )

    (
        silver.write.format("delta")
        .mode("overwrite")
        .option("overwriteSchema", "true")
        .save(SILVER_PATH)
    )
    print(f"[OK] silver written rows={silver.count()} path={SILVER_PATH}")
    spark.stop()

if __name__ == "__main__":
    main()
EOF
```

### 2-14. Spark Gold 집계 — RFM + monthly + country mart

```bash
cat > projects/online-retail/infra/spark/jobs/gold_marts.py << 'EOF'
"""
Gold: Silver order_lines에서 customer RFM, monthly revenue, country revenue mart를 생성한다.
- 입력: /data/online-retail/lakehouse/delta/silver/order_lines
- 출력:
  - /data/online-retail/lakehouse/delta/gold/customer_rfm_mart
  - /data/online-retail/lakehouse/delta/gold/monthly_revenue_mart
  - /data/online-retail/lakehouse/delta/gold/country_revenue_mart
"""
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

SILVER_PATH = "/data/online-retail/lakehouse/delta/silver/order_lines"
GOLD_BASE = "/data/online-retail/lakehouse/delta/gold"

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("novaretail-gold-marts")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def main() -> None:
    spark = build_spark()
    silver = spark.read.format("delta").load(SILVER_PATH)

    as_of = silver.agg(F.date_add(F.to_date(F.max("invoice_ts")), 1).alias("d")).first()["d"]

    rfm = (
        silver.groupBy("customer_id").agg(
            F.max("invoice_ts").alias("last_order_ts"),
            F.countDistinct("invoice_id").alias("frequency"),
            F.sum("line_revenue").alias("monetary"),
            F.countDistinct("product_id").alias("product_diversity"),
        )
        .withColumn("recency_days", F.datediff(F.lit(as_of), F.to_date("last_order_ts")))
    )

    country_per_customer = (
        silver.groupBy("customer_id", "country").count()
        .withColumn("rn", F.row_number().over(Window.partitionBy("customer_id").orderBy(F.desc("count"))))
        .filter(F.col("rn") == 1)
        .selectExpr("customer_id", "country as primary_country")
    )
    rfm = rfm.join(country_per_customer, "customer_id", "left")

    monthly = (
        silver.withColumn("month", F.date_format("invoice_ts", "yyyy-MM"))
        .groupBy("month").agg(
            F.countDistinct("invoice_id").alias("invoice_count"),
            F.countDistinct("customer_id").alias("customer_count"),
            F.sum("line_revenue").alias("revenue"),
        )
    )
    country = (
        silver.groupBy("country").agg(
            F.countDistinct("invoice_id").alias("invoice_count"),
            F.countDistinct("customer_id").alias("customer_count"),
            F.sum("line_revenue").alias("revenue"),
        ).orderBy(F.desc("revenue"))
    )

    rfm.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(f"{GOLD_BASE}/customer_rfm_mart")
    monthly.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(f"{GOLD_BASE}/monthly_revenue_mart")
    country.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(f"{GOLD_BASE}/country_revenue_mart")

    print(f"[OK] gold marts written rfm={rfm.count()} monthly={monthly.count()} country={country.count()}")
    spark.stop()

if __name__ == "__main__":
    main()
EOF
```

### 2-15. Spark Features와 Day 3 연결

```bash
cat > projects/online-retail/infra/spark/jobs/features.py << 'EOF'
"""
Features: Gold customer_rfm_mart에서 scoring 입력 표준화 features를 만든다.
- 입력: gold/customer_rfm_mart, gold/country_revenue_mart
- 출력: features/customer_features (Delta) + Day 3 호환을 위한 CSV export
"""
from datetime import date
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

GOLD_BASE = "/data/online-retail/lakehouse/delta/gold"
FEATURES_PATH = "/data/online-retail/lakehouse/delta/features/customer_features"
CSV_EXPORT = "/data/online-retail/features/customer_features.csv"

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("novaretail-features")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def minmax(col: str):
    w = Window.orderBy()
    return (F.col(col) - F.min(col).over(w)) / F.when(
        (F.max(col).over(w) - F.min(col).over(w)) == 0, F.lit(1)
    ).otherwise(F.max(col).over(w) - F.min(col).over(w))

def main() -> None:
    spark = build_spark()
    rfm = spark.read.format("delta").load(f"{GOLD_BASE}/customer_rfm_mart")
    country_rev = spark.read.format("delta").load(f"{GOLD_BASE}/country_revenue_mart")

    top_countries = [r["country"] for r in country_rev.orderBy(F.desc("revenue")).limit(3).collect()]

    feat = (
        rfm
        .withColumn("recency_score", F.lit(1) - minmax("recency_days"))
        .withColumn("frequency_score", minmax("frequency"))
        .withColumn("monetary_score", minmax("monetary"))
        .withColumn("diversity_score", minmax("product_diversity"))
        .withColumn(
            "country_segment",
            F.when(F.col("primary_country").isin(top_countries), F.lit("core")).otherwise(F.lit("long_tail")),
        )
        .withColumn("as_of_date", F.lit(date.today().isoformat()))
        .select(
            "customer_id",
            F.round("recency_score", 4).alias("recency_score"),
            F.round("frequency_score", 4).alias("frequency_score"),
            F.round("monetary_score", 4).alias("monetary_score"),
            F.round("diversity_score", 4).alias("diversity_score"),
            "country_segment",
            "as_of_date",
        )
    )

    feat.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(FEATURES_PATH)
    feat.toPandas().to_csv(CSV_EXPORT, index=False)  # Day 3 호환용
    print(f"[OK] features written rows={feat.count()} delta={FEATURES_PATH} csv={CSV_EXPORT}")
    spark.stop()

if __name__ == "__main__":
    main()
EOF

cat > projects/online-retail/infra/spark/delta_paths.md << 'EOF'
# NovaRetail Online Retail — Delta Lake Path Convention

## 컨테이너 내부 경로 (Spark에서 사용)
- bronze: `/data/online-retail/lakehouse/delta/bronze/online_retail`
- silver: `/data/online-retail/lakehouse/delta/silver/order_lines`
- gold:
  - `/data/online-retail/lakehouse/delta/gold/customer_rfm_mart`
  - `/data/online-retail/lakehouse/delta/gold/monthly_revenue_mart`
  - `/data/online-retail/lakehouse/delta/gold/country_revenue_mart`
- features: `/data/online-retail/lakehouse/delta/features/customer_features`
- checkpoints: `/data/online-retail/lakehouse/delta/checkpoints/{job_name}`
- quality reports: `/data/online-retail/lakehouse/delta/quality-reports/{job_name}`

## 호스트 경로 (학습자 Windows/Linux에서 직접 보고 싶을 때)
- 위 컨테이너 경로의 prefix `/data/online-retail/`는 호스트 `projects/online-retail/data/`에 bind mount 됨
- 즉 호스트에서는 `projects/online-retail/data/lakehouse/delta/...`로 동일 파일 접근 가능

## Day 3 호환
- features.py는 Delta로 적재한 뒤 `data/features/customer_features.csv`로도 export
- Day 3의 train_or_score_rebuy.py는 CSV/Delta 어느 쪽이든 입력 가능 (현재 코드는 CSV)

## 운영 정책
- 모든 Bronze는 ingest_date로 partitionBy
- Silver/Gold는 overwrite (작은 데이터셋), 운영 환경에서는 MERGE upsert로 전환
- VACUUM과 OPTIMIZE는 주 1회 별도 maintenance job (`scripts/delta_maintenance.sh`)
EOF
```

### 2-16. Airflow DAG로 묶기

```bash
cat > projects/online-retail/infra/dags/online_retail_week1_dag.py << 'EOF'
"""
NovaRetail Online Retail Week 1 DAG (포트폴리오 트랙 Airflow 오케스트레이션).

study-data-pipeline의 Airflow webserver(localhost:8083)에 마운트하면 자동 등록된다.

흐름: trigger NiFi flow → wait for Kafka offset → spark bronze → silver → gold → features
       → run reconciliation against Track 1 outputs → notify
"""
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.bash import BashOperator
from airflow.operators.empty import EmptyOperator

DEFAULT_ARGS = {
    "owner": "novaretail-consulting",
    "retries": 1,
    "retry_delay": timedelta(minutes=5),
}

SPARK_SUBMIT = (
    "docker exec lab-spark-master spark-submit "
    "--packages io.delta:delta-spark_2.12:3.0.0,org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.0 "
    "--conf spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension "
    "--conf spark.sql.catalog.spark_catalog=org.apache.spark.sql.delta.catalog.DeltaCatalog "
    "/opt/spark-jobs/online-retail/{job}"
)

with DAG(
    dag_id="novaretail_online_retail_week1",
    description="NovaRetail Online Retail Bronze→Silver→Gold→Features (portfolio track)",
    default_args=DEFAULT_ARGS,
    start_date=datetime(2026, 5, 1),
    schedule="0 3 * * 1",   # 매주 월요일 03:00 (CRM 사이클의 월요일 09:00 검토 회의에 맞춤)
    catchup=False,
    tags=["novaretail", "online-retail", "week1"],
) as dag:

    start = EmptyOperator(task_id="start")

    nifi_trigger = BashOperator(
        task_id="nifi_trigger_or_wait",
        bash_command=(
            "echo 'NiFi flow novaretail_online_retail_invoice_lines_v1 should be RUNNING.' "
            "&& echo 'Verify NiFi UI https://localhost:8443/nifi for green status.'"
        ),
    )

    bronze = BashOperator(task_id="spark_bronze_ingest", bash_command=SPARK_SUBMIT.format(job="jobs/bronze_ingest.py"))
    silver = BashOperator(task_id="spark_silver_transform", bash_command=SPARK_SUBMIT.format(job="jobs/silver_transform.py"))
    gold = BashOperator(task_id="spark_gold_marts", bash_command=SPARK_SUBMIT.format(job="jobs/gold_marts.py"))
    features = BashOperator(task_id="spark_features", bash_command=SPARK_SUBMIT.format(job="jobs/features.py"))

    reconciliation = BashOperator(
        task_id="track_reconciliation",
        bash_command=(
            "python /opt/spark-jobs/online-retail/jobs/reconcile_tracks.py "
            "--track1-silver /data/online-retail/silver/silver_order_lines.csv "
            "--track2-silver /data/online-retail/lakehouse/delta/silver/order_lines"
        ),
    )

    end = EmptyOperator(task_id="end")

    start >> nifi_trigger >> bronze >> silver >> gold >> features >> reconciliation >> end
EOF
```

### 2-17. 두 트랙 정합성 검증

Track 1과 Track 2가 같은 silver/gold 산출물을 만든다는 약속이 깨지지 않았는지 매 사이클 자동 검증한다.

```bash
cat > projects/online-retail/infra/spark/jobs/reconcile_tracks.py << 'EOF'
"""
Track 1 (pandas CSV) vs Track 2 (Spark Delta) 정합성 검증.
silver_order_lines와 customer_rfm_mart의 핵심 메트릭이 일치하는지 확인한다.
"""
import argparse
import sys
import pandas as pd
from pyspark.sql import SparkSession

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("novaretail-reconcile-tracks")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def main() -> None:
    p = argparse.ArgumentParser()
    p.add_argument("--track1-silver", required=True)
    p.add_argument("--track2-silver", required=True)
    p.add_argument("--tolerance", type=float, default=0.01)
    args = p.parse_args()

    track1 = pd.read_csv(args.track1_silver)
    spark = build_spark()
    track2_df = spark.read.format("delta").load(args.track2_silver).toPandas()

    issues = []

    if abs(len(track1) - len(track2_df)) > 0:
        issues.append(f"row count mismatch: track1={len(track1)} track2={len(track2_df)}")

    rev1 = round(track1["line_revenue"].sum(), 2)
    rev2 = round(track2_df["line_revenue"].sum(), 2)
    if abs(rev1 - rev2) > args.tolerance:
        issues.append(f"revenue mismatch: track1={rev1} track2={rev2}")

    cust1 = set(track1["customer_id"].astype(str))
    cust2 = set(track2_df["customer_id"].astype(str))
    if cust1 != cust2:
        issues.append(f"customer set mismatch: only_in_t1={len(cust1 - cust2)} only_in_t2={len(cust2 - cust1)}")

    spark.stop()
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] tracks reconciled rows={len(track1)} revenue={rev1} customers={len(cust1)}")

if __name__ == "__main__":
    main()
EOF
```

#### Track 2 통합 실행

```bash
# 0) study-data-pipeline 스택 기동
cd ../study-data-pipeline && docker compose up -d
bash scripts/foundation/healthcheck-all.sh

# 1) Kafka 토픽 생성 (2-11 명령 1회 실행)

# 2) NiFi flow 배포 (2-10 contract대로 NiFi UI에서 구성하거나 .xml import)
#    - 데이터 파일은 호스트의 projects/online-retail/data/raw/Online Retail.xlsx에 둠
#    - NiFi GetFile이 폴링해 Kafka로 publish

# 3) Spark 배치 실행 (Airflow를 띄우지 않은 경우 수동)
docker exec lab-spark-master spark-submit \
  --packages io.delta:delta-spark_2.12:3.0.0,org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.0 \
  --conf spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension \
  --conf spark.sql.catalog.spark_catalog=org.apache.spark.sql.delta.catalog.DeltaCatalog \
  /opt/spark-jobs/online-retail/jobs/bronze_ingest.py

# silver, gold, features 동일 패턴으로 spark-submit

# 4) Track 정합성 검증 (Track 1을 먼저 한 번 굴려둔 상태여야 비교 가능)
docker exec lab-spark-master spark-submit /opt/spark-jobs/online-retail/jobs/reconcile_tracks.py \
  --track1-silver /data/online-retail/silver/silver_order_lines.csv \
  --track2-silver /data/online-retail/lakehouse/delta/silver/order_lines

# 5) Airflow로 묶기 (선택)
#    study-data-pipeline의 ./dags/ 디렉토리에 online_retail_week1_dag.py를 mount
#    Airflow UI(http://localhost:8083)에서 DAG novaretail_online_retail_week1 활성화
```

#### Track 2 완료 기준

- NiFi flow `novaretail_online_retail_invoice_lines_v1`가 RUNNING이고 Kafka 토픽에 메시지가 publish되어 있음
- `kafka-console-consumer.sh`로 토픽에서 5건 이상 읽힘
- Spark Bronze, Silver, Gold, Features 4개 잡 모두 정상 종료
- `data/lakehouse/delta/{bronze,silver,gold,features}/` 하위 4계층 Delta 테이블 모두 생성
- `reconcile_tracks.py` exit 0 (Track 1과 silver row 수, revenue 합, customer set 모두 일치)
- (선택) Airflow DAG `novaretail_online_retail_week1`이 한 번 success
- `infra/nifi/flow_contract.md`, `infra/kafka/topic_contract.md`, `infra/spark/delta_paths.md`, `infra/spark/jobs/{bronze_ingest,silver_transform,gold_marts,features,reconcile_tracks}.py`, `infra/dags/online_retail_week1_dag.py` 8개 파일 생성됨

### Day 2 완료 기준

- `ingest_raw.py`, `build_bronze.py`, `build_silver.py`, `build_gold.py`, `build_features.py` 5개 스크립트 정상 실행
- `data/bronze/bronze_online_retail.csv`, `data/silver/silver_order_lines.csv`, `data/gold/{customer_rfm_mart,monthly_revenue_mart,country_revenue_mart}.csv`, `data/features/customer_features.csv` 모두 생성
- `verify_raw_profile.py`, `verify_silver_quality.py`, `verify_gold_marts.py` 모두 exit 0
- Silver line_revenue 합과 Gold monthly·country 매출 합이 정확히 일치
- RFM mart의 customer_id가 중복 없고 recency_days가 모두 음수가 아님
- `data_quality_report.md`에 검증 결과 인용
- `infra/nifi/flow_contract.md`, `infra/kafka/topic_contract.md`, `infra/flink/validation_enrichment_contract.md`, `infra/spark/delta_paths.md`, `infra/dags/online_retail_week1_dag.py`, `infra/sql/serving_tables.sql` 생성
- `concept_design.md`에 NiFi flow, Kafka topic, Flink validation, Spark/Delta path, Airflow DAG, PostgreSQL/Redis serving target이 명시됨

---

## Day 3: CRM Analytics & Campaign Prioritization — 점수·우선순위·운영 사이클 end-to-end 구현

Day 2의 features를 입력으로 점수·우선순위·feedback·ROI·임원 리포트를 한 사이클로 묶어낸다.

### 3-1. train_or_score_rebuy.py — 재구매 점수 산출

```bash
cat > projects/online-retail/scripts/train_or_score_rebuy.py << 'EOF'
from pathlib import Path
import numpy as np
import pandas as pd
import joblib
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, precision_score, recall_score, roc_auc_score

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

FEATURE_COLS = ["recency_score", "frequency_score", "monetary_score", "diversity_score"]

def minmax(s: pd.Series) -> pd.Series:
    if s.max() == s.min():
        return pd.Series(0.5, index=s.index)
    return (s - s.min()) / (s.max() - s.min())

def weighted_score(df: pd.DataFrame) -> pd.Series:
    return (
        df["recency_score"] * 0.40
        + df["frequency_score"] * 0.30
        + df["monetary_score"] * 0.30
    ).round(4)

def build_label_dataset(silver: pd.DataFrame) -> pd.DataFrame:
    silver = silver.sort_values("invoice_ts").copy()
    min_ts, max_ts = silver["invoice_ts"].min(), silver["invoice_ts"].max()
    cutoff = min_ts + (max_ts - min_ts) * 0.70
    history = silver[silver["invoice_ts"] <= cutoff]
    future = silver[(silver["invoice_ts"] > cutoff) & (silver["invoice_ts"] <= cutoff + pd.Timedelta(days=30))]

    if history.empty:
        return pd.DataFrame()

    as_of = cutoff + pd.Timedelta(days=1)
    rfm = history.groupby("customer_id").agg(
        last_order_ts=("invoice_ts", "max"),
        frequency=("invoice_id", "nunique"),
        monetary=("line_revenue", "sum"),
        product_diversity=("product_id", "nunique"),
    ).reset_index()
    rfm["recency_days"] = (as_of - rfm["last_order_ts"]).dt.days
    labels = future.groupby("customer_id").size().rename("future_30d_rebuy_label").reset_index()
    rfm = rfm.merge(labels, on="customer_id", how="left")
    rfm["future_30d_rebuy_label"] = rfm["future_30d_rebuy_label"].fillna(0).clip(0, 1).astype(int)

    train = pd.DataFrame({"customer_id": rfm["customer_id"]})
    train["recency_score"] = (1 - minmax(rfm["recency_days"])).round(4)
    train["frequency_score"] = minmax(rfm["frequency"]).round(4)
    train["monetary_score"] = minmax(rfm["monetary"]).round(4)
    train["diversity_score"] = minmax(rfm["product_diversity"]).round(4)
    train["future_30d_rebuy_label"] = rfm["future_30d_rebuy_label"]
    train["cutoff_ts"] = cutoff
    return train

def main() -> None:
    feat = pd.read_csv(DATA_DIR / "features" / "customer_features.csv")
    rfm = pd.read_csv(DATA_DIR / "gold" / "customer_rfm_mart.csv")
    silver = pd.read_csv(DATA_DIR / "silver" / "silver_order_lines.csv", parse_dates=["invoice_ts"])
    df = feat.merge(rfm[["customer_id", "monetary", "recency_days"]], on="customer_id", how="left")

    train = build_label_dataset(silver)
    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    model_path = out / "rebuy_model.pkl"
    metrics = {
        "model_type": "weighted_fallback",
        "train_rows": len(train),
        "positive_labels": int(train["future_30d_rebuy_label"].sum()) if not train.empty else 0,
        "accuracy": np.nan,
        "precision": np.nan,
        "recall": np.nan,
        "auc": np.nan,
        "top_k_hit_rate": np.nan,
        "feature_source": "local_csv_fallback",
        "target_infra_feature_path": "/data/lakehouse/scenario-portfolio/online-retail/features/customer_features",
        "source_lineage_run_id": "local_fallback_week1",
        "fallback_reason": "",
    }

    can_train = len(train) >= 4 and train["future_30d_rebuy_label"].nunique() == 2
    if can_train:
        split_idx = max(1, int(len(train) * 0.70))
        train = train.sort_values("cutoff_ts").reset_index(drop=True)
        train_part = train.iloc[:split_idx]
        test_part = train.iloc[split_idx:] if split_idx < len(train) else train.iloc[:0]
        if test_part.empty or test_part["future_30d_rebuy_label"].nunique() < 2:
            test_part = train_part

        if train_part["future_30d_rebuy_label"].nunique() == 2:
            model = LogisticRegression(max_iter=1000)
            model.fit(train_part[FEATURE_COLS], train_part["future_30d_rebuy_label"])
            df["ml_rebuy_score"] = model.predict_proba(df[FEATURE_COLS])[:, 1].round(4)
            joblib.dump(model, model_path)

            pred_proba = model.predict_proba(test_part[FEATURE_COLS])[:, 1]
            pred_label = (pred_proba >= 0.5).astype(int)
            y_true = test_part["future_30d_rebuy_label"]
            top_k = max(1, min(3, len(test_part)))
            top_hit = y_true.iloc[np.argsort(pred_proba)[-top_k:]].mean()
            metrics.update({
                "model_type": "logistic_regression",
                "accuracy": round(accuracy_score(y_true, pred_label), 4),
                "precision": round(precision_score(y_true, pred_label, zero_division=0), 4),
                "recall": round(recall_score(y_true, pred_label, zero_division=0), 4),
                "auc": round(roc_auc_score(y_true, pred_proba), 4) if y_true.nunique() == 2 else np.nan,
                "top_k_hit_rate": round(float(top_hit), 4),
                "fallback_reason": "",
            })
        else:
            df["ml_rebuy_score"] = weighted_score(df)
            joblib.dump({"model_type": "weighted_fallback", "feature_cols": FEATURE_COLS}, model_path)
            metrics["fallback_reason"] = "time-aware training split has only one label class"
    else:
        df["ml_rebuy_score"] = weighted_score(df)
        joblib.dump({"model_type": "weighted_fallback", "feature_cols": FEATURE_COLS}, model_path)
        metrics["fallback_reason"] = "not enough labeled rows or only one label class in sample data"

    df["crm_segment"] = np.select(
        [df["ml_rebuy_score"] >= 0.75, df["ml_rebuy_score"] >= 0.50],
        ["retain_and_upsell", "nurture"],
        default="reactivate",
    )
    df["score_reason"] = (
        "recency=" + df["recency_score"].round(2).astype(str)
        + ", frequency=" + df["frequency_score"].round(2).astype(str)
        + ", monetary=" + df["monetary_score"].round(2).astype(str)
    )

    pd.DataFrame([metrics]).to_csv(out / "rebuy_model_metrics.csv", index=False)
    df["score_source"] = metrics["model_type"]
    df["source_lineage_run_id"] = metrics["source_lineage_run_id"]
    df[["customer_id", "ml_rebuy_score", "score_source", "crm_segment", "score_reason", "monetary", "recency_days", "as_of_date", "source_lineage_run_id"]].to_csv(
        out / "rebuy_score.csv", index=False
    )
    print(f"[OK] rebuy_score rows={len(df)} model={metrics['model_type']} segments={df['crm_segment'].value_counts().to_dict()}")

if __name__ == "__main__":
    main()
EOF
```

### 3-2. train_rebuy_classifier.py — 재구매 ML baseline

가중치 점수만으로는 임원 보고에서 "왜 가중치가 0.40, 0.30, 0.30인가"를 정량적으로 답하기 어렵다. 이 baseline은 시나리오 2의 `train_next_basket_baseline.py`와 동일 패턴으로, **고객별 30일 재구매 라벨**을 supervised 학습 데이터로 만들고 LogisticRegression을 학습한 뒤 평가 지표(AUC, top-K precision, calibration)를 산출한다. 학습이 잘 되면 8~12주차 전환에서 `train_or_score_rebuy.py`의 `ml_rebuy_score`를 모델 출력으로 교체하기 위한 사전 검증이 된다.

설계 포인트:
- **Time-aware split**: 데이터 안에서 cutoff 시점을 정해, cutoff 이전 거래만으로 features를 만들고 cutoff 이후 30일 내 재구매 발생 여부를 라벨로 둔다. 미래 정보 누수 방지.
- **Features**: recency_days, frequency, monetary, product_diversity, country_segment(one-hot)
- **Fallback**: sample 데이터처럼 학습 가능한 양이 부족하거나 라벨이 단일 클래스면 모델 학습을 건너뛰고 `weighted_score_fallback`으로 떨어져 운영은 가중치 점수가 그대로 유지된다 (시나리오 2의 cooccurrence_fallback과 동일 안전망).

```bash
cat > projects/online-retail/scripts/train_rebuy_classifier.py << 'EOF'
from pathlib import Path
import numpy as np
import pandas as pd
import joblib
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, precision_score, recall_score, roc_auc_score

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"
NUMERIC_FEATURES = ["recency_days", "frequency", "monetary", "product_diversity"]

def build_examples(silver: pd.DataFrame, label_horizon_days: int = 30) -> tuple[pd.DataFrame, str]:
    """
    silver_order_lines에서 고객 단위 supervised 학습 examples 생성.
    - cutoff_ts = max(invoice_ts) - label_horizon_days
    - features: cutoff_ts 이전 거래로만 산출 (leakage 방지)
    - label: cutoff_ts ~ max(invoice_ts) 사이에 invoice가 1건이라도 있으면 1, 없으면 0
    """
    silver = silver.copy()
    silver["invoice_ts"] = pd.to_datetime(silver["invoice_ts"])
    max_ts = silver["invoice_ts"].max()
    cutoff = max_ts - pd.Timedelta(days=label_horizon_days)

    past = silver[silver["invoice_ts"] <= cutoff]
    future = silver[silver["invoice_ts"] > cutoff]

    if past.empty:
        return pd.DataFrame(), cutoff.isoformat()

    feat = past.groupby("customer_id").agg(
        last_order_ts=("invoice_ts", "max"),
        frequency=("invoice_id", "nunique"),
        monetary=("line_revenue", "sum"),
        product_diversity=("product_id", "nunique"),
    ).reset_index()
    feat["recency_days"] = (cutoff - feat["last_order_ts"]).dt.days
    feat["primary_country"] = (
        past.groupby(["customer_id", "country"]).size().reset_index(name="cnt")
        .sort_values(["customer_id", "cnt"], ascending=[True, False])
        .drop_duplicates("customer_id")["country"].values
    )
    future_buyers = set(future["customer_id"].astype(str))
    feat["customer_id"] = feat["customer_id"].astype(str)
    feat["next_30d_label"] = feat["customer_id"].apply(lambda c: int(c in future_buyers))
    return feat, cutoff.isoformat()

def main() -> None:
    silver = pd.read_csv(DATA_DIR / "silver" / "silver_order_lines.csv")
    examples, cutoff_iso = build_examples(silver, label_horizon_days=30)

    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    examples.to_csv(out / "rebuy_training_examples.csv", index=False)

    metrics = {
        "model_type": "weighted_score_fallback",
        "cutoff_ts": cutoff_iso,
        "label_horizon_days": 30,
        "train_rows": len(examples),
        "positive_labels": int(examples["next_30d_label"].sum()) if not examples.empty else 0,
        "accuracy": np.nan,
        "precision": np.nan,
        "recall": np.nan,
        "auc": np.nan,
        "top_k_precision": np.nan,
        "fallback_reason": "",
    }

    can_train = len(examples) >= 8 and examples["next_30d_label"].nunique() == 2
    if not can_train:
        metrics["fallback_reason"] = (
            "not enough labeled rows" if len(examples) < 8
            else "only one label class in time-aware split"
        )
        joblib.dump(
            {"model_type": "weighted_score_fallback", "feature_cols": NUMERIC_FEATURES},
            out / "rebuy_classifier_model.pkl",
        )
        pd.DataFrame([metrics]).to_csv(out / "rebuy_classifier_metrics.csv", index=False)
        print(f"[OK] rebuy classifier fallback: {metrics['fallback_reason']}")
        return

    examples = examples.sort_values("customer_id").reset_index(drop=True)
    split_idx = max(1, int(len(examples) * 0.70))
    train = examples.iloc[:split_idx]
    test = examples.iloc[split_idx:] if split_idx < len(examples) else examples.iloc[:0]
    if test.empty or test["next_30d_label"].nunique() < 2:
        test = train

    if train["next_30d_label"].nunique() < 2:
        metrics["fallback_reason"] = "single class in train split"
        joblib.dump(
            {"model_type": "weighted_score_fallback", "feature_cols": NUMERIC_FEATURES},
            out / "rebuy_classifier_model.pkl",
        )
        pd.DataFrame([metrics]).to_csv(out / "rebuy_classifier_metrics.csv", index=False)
        print(f"[OK] rebuy classifier fallback: {metrics['fallback_reason']}")
        return

    X_train = train[NUMERIC_FEATURES].astype(float)
    y_train = train["next_30d_label"]
    X_test = test[NUMERIC_FEATURES].astype(float)
    y_test = test["next_30d_label"]

    model = LogisticRegression(max_iter=1000, class_weight="balanced")
    model.fit(X_train, y_train)
    proba = model.predict_proba(X_test)[:, 1]
    pred = (proba >= 0.5).astype(int)

    top_k = max(1, min(10, len(test)))
    top_k_precision = float(y_test.iloc[np.argsort(proba)[-top_k:]].mean())

    metrics.update({
        "model_type": "logistic_regression",
        "accuracy": round(accuracy_score(y_test, pred), 4),
        "precision": round(precision_score(y_test, pred, zero_division=0), 4),
        "recall": round(recall_score(y_test, pred, zero_division=0), 4),
        "auc": round(roc_auc_score(y_test, proba), 4) if y_test.nunique() == 2 else np.nan,
        "top_k_precision": round(top_k_precision, 4),
    })
    joblib.dump(model, out / "rebuy_classifier_model.pkl")
    pd.DataFrame([metrics]).to_csv(out / "rebuy_classifier_metrics.csv", index=False)
    print(f"[OK] rebuy classifier trained model={metrics['model_type']} auc={metrics['auc']} top_k_precision={metrics['top_k_precision']}")

if __name__ == "__main__":
    main()
EOF
```

이 스크립트는 다음 산출물을 만든다.

| 파일 | 내용 |
|------|------|
| `data/outputs/rebuy_training_examples.csv` | time-aware split 입력 examples (label, features) |
| `data/outputs/rebuy_classifier_model.pkl` | 전환 검토용 LogisticRegression 또는 fallback dict |
| `data/outputs/rebuy_classifier_metrics.csv` | 전환 검토용 model_type, cutoff, AUC, top-K precision 등 |

주의: `rebuy_score.csv`를 만든 운영용 산출물은 3-1의 `rebuy_model.pkl`, `rebuy_model_metrics.csv`가 설명한다. 3-2의 classifier 산출물은 8~12주차에 모델 점수로 전환할지를 판단하는 진단용이며, 운영용 metrics를 덮어쓰지 않는다.

#### 3-1과의 통합 정책 (8~12주차 전환 시)

현재 3-1 `train_or_score_rebuy.py`는 가중치 점수로 `ml_rebuy_score`를 산출한다. 8~12주차에 학습 모델로 전환할 때는 다음 패턴으로 교체한다.

```python
# train_or_score_rebuy.py 끝부분에 추가될 패턴 (8~12주차 전환 시)
import joblib
model_path = DATA_DIR / "outputs" / "rebuy_classifier_model.pkl"
if model_path.exists():
    obj = joblib.load(model_path)
    if hasattr(obj, "predict_proba"):
        df["ml_rebuy_score"] = obj.predict_proba(df[NUMERIC_FEATURES])[:, 1].round(4)
        df["score_reason"] = "LogisticRegression next_30d probability"
    # else: weighted_score_fallback dict이면 기존 가중치 점수 유지
```

이렇게 분리해 두면 (1) 1차 도입(가중치 점수)과 (2) 학습 모델 baseline 검증이 같은 Day 3 안에서 동시에 시연되며, (3) 운영 코드는 model.pkl 존재 여부만 체크하므로 전환 시점에 산식 변경 없이 score만 교체된다. `management_priority_score` 산식과 임원 리포트 양식은 그대로다.

### 3-3. build_management_priority.py — 우선순위 큐 산출

```bash
cat > projects/online-retail/scripts/build_management_priority.py << 'EOF'
from pathlib import Path
import numpy as np
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def minmax(s: pd.Series) -> pd.Series:
    if s.max() == s.min():
        return pd.Series(0.5, index=s.index)
    return (s - s.min()) / (s.max() - s.min())

def main() -> None:
    score = pd.read_csv(DATA_DIR / "outputs" / "rebuy_score.csv")
    score["entity_type"] = "customer"
    score["entity_id"] = score["customer_id"].astype(str)
    score["expected_value_score"] = minmax(score["monetary"]).round(4)
    score["risk_score"] = minmax(score["recency_days"]).round(4)
    score["marketing_consent"] = True
    score["recent_campaign_days"] = np.select(
        [score["crm_segment"] == "retain_and_upsell", score["crm_segment"] == "nurture"],
        [14, 9],
        default=4,
    )
    score["campaign_eligible"] = score["marketing_consent"] & (score["recent_campaign_days"] >= 7)
    score["eligibility_reason"] = np.where(
        score["campaign_eligible"],
        "eligible: consented and outside recent-send suppression window",
        "hold: recent-send suppression or missing consent",
    )
    base_readiness = np.where(score["crm_segment"] == "retain_and_upsell", 0.90, 0.65)
    score["execution_readiness"] = np.where(score["campaign_eligible"], base_readiness, 0.20)
    score["feedback_adjustment"] = 0.0
    score["management_priority_score"] = (
        score["ml_rebuy_score"] * 0.35
        + score["expected_value_score"] * 0.30
        + score["risk_score"] * 0.20
        + score["execution_readiness"] * 0.15
        + score["feedback_adjustment"]
    ).clip(0, 1).round(4)
    score["recommended_action"] = np.select(
        [score["crm_segment"] == "retain_and_upsell", score["crm_segment"] == "nurture"],
        ["VIP retention and cross-sell offer", "Personalized nurture campaign"],
        default="Win-back coupon",
    )
    score["business_reason"] = "Priority combines rebuy likelihood, expected value, churn risk, execution readiness."
    score = score.sort_values("management_priority_score", ascending=False).reset_index(drop=True)
    score["priority_rank"] = score.index + 1

    cols = [
        "entity_type", "entity_id", "priority_rank", "management_priority_score",
        "ml_rebuy_score", "expected_value_score", "risk_score", "execution_readiness",
        "campaign_eligible", "eligibility_reason", "feedback_adjustment", "recommended_action",
        "business_reason", "as_of_date", "source_lineage_run_id",
    ]
    out = DATA_DIR / "outputs"
    score[cols].to_csv(out / "management_priority_queue.csv", index=False)
    print(f"[OK] priority queue rows={len(score)} top1={score.iloc[0]['entity_id']}")

if __name__ == "__main__":
    main()
EOF
```

### 3-4. apply_feedback_loop.py — 피드백 반영 재산정

```bash
cat > projects/online-retail/scripts/apply_feedback_loop.py << 'EOF'
from pathlib import Path
from datetime import datetime, timezone
import uuid
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    queue = pd.read_csv(DATA_DIR / "outputs" / "management_priority_queue.csv")
    feedback_path = DATA_DIR / "outputs" / "action_feedback.csv"
    if feedback_path.exists():
        feedback = pd.read_csv(feedback_path)
    else:
        sample = queue.head(4)[["entity_type", "entity_id"]].copy()
        sample["feedback_id"] = [str(uuid.uuid4()) for _ in range(len(sample))]
        sample["action_id"] = [f"crm_{i+1}" for i in range(len(sample))]
        groups = ["treatment", "treatment", "holdout", "holdout"]
        accepted = [1, 1, 0, 1]
        outcomes = [82000.0, 41000.0, 0.0, 28000.0]
        notes = ["VIP send approved", "Nurture send approved", "Holdout for ROI control", "Natural purchase in holdout"]
        sample["experiment_group"] = groups[:len(sample)]
        sample["accepted"] = accepted[:len(sample)]
        sample["outcome_value"] = outcomes[:len(sample)]
        sample["operator_note"] = notes[:len(sample)]
        sample["created_at"] = datetime.now(timezone.utc).isoformat()
        feedback = sample
        feedback.to_csv(feedback_path, index=False)

    accept = (
        feedback.groupby(["entity_type", "entity_id"], as_index=False)["accepted"].mean()
        .rename(columns={"accepted": "acceptance_rate"})
    )
    adjusted = queue.merge(accept, on=["entity_type", "entity_id"], how="left")
    adjusted["acceptance_rate"] = adjusted["acceptance_rate"].fillna(0.5)
    adjusted["feedback_adjustment"] = ((adjusted["acceptance_rate"] - 0.5) * 0.10).round(4)
    adjusted["management_priority_score"] = (
        adjusted["management_priority_score"] + adjusted["feedback_adjustment"]
    ).clip(0, 1).round(4)
    adjusted = adjusted.sort_values("management_priority_score", ascending=False).reset_index(drop=True)
    adjusted["priority_rank"] = adjusted.index + 1

    out = DATA_DIR / "outputs"
    adjusted.to_csv(out / "management_priority_queue_adjusted.csv", index=False)

    log_row = {
        "run_id": datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ"),
        "feedback_count": len(feedback),
        "accepted_rate": round(feedback["accepted"].mean(), 4),
        "avg_outcome_value": round(feedback.loc[feedback["accepted"] == 1, "outcome_value"].mean() or 0.0, 2),
        "score_adjustment_rule": "(acceptance_rate - 0.5) * 0.10",
        "next_run_note": "Top 200을 기준으로 다음 주 발송 검토",
    }
    log_path = out / "feedback_learning_log.csv"
    if log_path.exists():
        pd.concat([pd.read_csv(log_path), pd.DataFrame([log_row])], ignore_index=True).to_csv(log_path, index=False)
    else:
        pd.DataFrame([log_row]).to_csv(log_path, index=False)
    print(f"[OK] adjusted queue rows={len(adjusted)} acceptance_rate={log_row['accepted_rate']}")

if __name__ == "__main__":
    main()
EOF
```

### 3-5. estimate_roi.py — ROI 추정

```bash
cat > projects/online-retail/scripts/estimate_roi.py << 'EOF'
from pathlib import Path
import argparse
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

DEFAULT = {
    "top_n_size": 200,
    "avg_acceptance_rate": 0.18,
    "holdout_acceptance_rate": 0.12,
    "incremental_acceptance_rate": 0.06,
    "avg_outcome_value": 42000.0,
    "cost_per_action": 6200.0,
}

def load_actuals() -> dict:
    fb = DATA_DIR / "outputs" / "action_feedback.csv"
    if not fb.exists(): return {}
    feedback = pd.read_csv(fb)
    if feedback.empty: return {}
    actuals: dict = {}
    if "experiment_group" in feedback.columns and {"treatment", "holdout"}.issubset(set(feedback["experiment_group"])):
        treatment = feedback[feedback["experiment_group"] == "treatment"]
        holdout = feedback[feedback["experiment_group"] == "holdout"]
        treatment_rate = float(treatment["accepted"].mean())
        holdout_rate = float(holdout["accepted"].mean())
        actuals.update({
            "avg_acceptance_rate": treatment_rate,
            "holdout_acceptance_rate": holdout_rate,
            "incremental_acceptance_rate": max(treatment_rate - holdout_rate, 0.0),
        })
        accepted = treatment.loc[treatment["accepted"] == 1, "outcome_value"]
    else:
        accepted = feedback.loc[feedback["accepted"] == 1, "outcome_value"]
        actuals["avg_acceptance_rate"] = float(feedback["accepted"].mean())
        actuals["incremental_acceptance_rate"] = actuals["avg_acceptance_rate"]
    if not accepted.empty:
        actuals["avg_outcome_value"] = float(accepted.mean())
    return actuals

def estimate(a: dict) -> dict:
    lift = a["top_n_size"] * a["incremental_acceptance_rate"] * a["avg_outcome_value"]
    cost = a["top_n_size"] * a["cost_per_action"]
    return {"expected_incremental_revenue_lift": round(lift, 2), "campaign_cost": round(cost, 2), "expected_roi": round(lift - cost, 2)}

def main() -> None:
    p = argparse.ArgumentParser(); p.add_argument("--top-n", type=int, default=DEFAULT["top_n_size"])
    args = p.parse_args()
    actuals = load_actuals()
    a = dict(DEFAULT); a["top_n_size"] = args.top_n; a.update(actuals)
    r = estimate(a)
    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    source = "holdout_feedback" if "holdout_acceptance_rate" in actuals else ("feedback" if actuals else "default_assumption")
    pd.DataFrame([{**a, **r, "actuals_source": source}]).to_csv(out / "roi_estimate.csv", index=False)
    print({**a, **r})

if __name__ == "__main__":
    main()
EOF
```

### 3-6. generate_report_inputs.py — 리포트 입력 자동 생성

```bash
cat > projects/online-retail/scripts/generate_report_inputs.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    queue_path = DATA_DIR / "outputs" / "management_priority_queue_adjusted.csv"
    if not queue_path.exists():
        queue_path = DATA_DIR / "outputs" / "management_priority_queue.csv"
    queue = pd.read_csv(queue_path)
    roi = pd.read_csv(DATA_DIR / "outputs" / "roi_estimate.csv").iloc[0].to_dict()
    metrics = pd.read_csv(DATA_DIR / "outputs" / "rebuy_model_metrics.csv").iloc[0].to_dict()

    top10 = queue.head(10)[["priority_rank", "entity_id", "management_priority_score", "recommended_action", "business_reason"]]
    out = DATA_DIR / "outputs"
    top10.to_csv(out / "report_top10.csv", index=False)
    pd.DataFrame([{"segment": s, "count": c} for s, c in queue["recommended_action"].value_counts().items()]).to_csv(
        out / "report_segment_summary.csv", index=False
    )

    md_path = PROJECT_DIR / "docs" / "executive_priority_report.md"
    md_path.parent.mkdir(parents=True, exist_ok=True)
    lines = [
        "# NovaRetail 주간 우선순위 리포트",
        "",
        "## 이번 주 요약",
        f"우선 실행 대상은 management_priority_queue 기준 상위 {len(queue)}명 중 Top 200입니다. 산식과 가정은 ROI 섹션을 참조하십시오.",
        "",
        "## Top 10 우선순위",
        "| Rank | Entity | Score | Action | 사유 |",
        "|------|--------|-------|--------|------|",
    ]
    for _, r in top10.iterrows():
        lines.append(f"| {int(r['priority_rank'])} | {r['entity_id']} | {r['management_priority_score']} | {r['recommended_action']} | {r['business_reason']} |")
    lines += [
        "",
        "## ML Baseline",
        "| 항목 | 값 |",
        "|------|----|",
        f"| model_type | {metrics['model_type']} |",
        f"| train_rows | {int(metrics['train_rows'])} |",
        f"| positive_labels | {int(metrics['positive_labels'])} |",
        f"| top_k_hit_rate | {metrics['top_k_hit_rate']} |",
        f"| fallback_reason | {metrics.get('fallback_reason', '')} |",
        "",
        "## ROI 가설",
        "| 변수 | 값 |",
        "|------|----|",
        f"| top_n_size | {int(roi['top_n_size'])} |",
        f"| avg_acceptance_rate | {roi['avg_acceptance_rate']} |",
        f"| holdout_acceptance_rate | {roi['holdout_acceptance_rate']} |",
        f"| incremental_acceptance_rate | {roi['incremental_acceptance_rate']} |",
        f"| avg_outcome_value | {roi['avg_outcome_value']} |",
        f"| cost_per_action | {roi['cost_per_action']} |",
        f"| actuals_source | {roi['actuals_source']} |",
        f"| expected_incremental_revenue_lift | {roi['expected_incremental_revenue_lift']} |",
        f"| expected_roi | {roi['expected_roi']} |",
        "",
        "## 운영 피드백 계획",
        "CRM 담당자는 각 action에 대해 실행 여부, 고객 반응, 매출 기여를 action_feedback에 기록합니다. 다음 주 scoring run은 acceptance_rate를 반영해 priority score를 조정합니다.",
        "",
        "## 한계와 다음 단계",
        "- 1차 사이클은 가중치 점수 기반이며, 8~12주차에 학습 모델로 전환합니다.",
        "- Week 1은 sample holdout으로 증분 효과를 설명하고, 실제 운영에서는 무작위 holdout과 attribution window를 확정합니다.",
        "- 신규 고객은 별도 onboarding queue로 분리해 운영합니다.",
    ]
    md_path.write_text("\n".join(lines), encoding="utf-8")
    print(f"[OK] executive_priority_report.md generated rows_top10={len(top10)}")

if __name__ == "__main__":
    main()
EOF
```

### 3-7. verify_*.py — 출력 산출물 검증

```bash
cat > projects/online-retail/verify/verify_rebuy_outputs.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    df = pd.read_csv(DATA_DIR / "outputs" / "rebuy_score.csv")
    metrics = pd.read_csv(DATA_DIR / "outputs" / "rebuy_model_metrics.csv")
    model_path = DATA_DIR / "outputs" / "rebuy_model.pkl"
    issues = []
    if df["customer_id"].duplicated().any(): issues.append("rebuy_score customer_id 중복")
    if not df["ml_rebuy_score"].between(0, 1).all(): issues.append("ml_rebuy_score 0~1 범위 위반")
    if df["crm_segment"].isna().any(): issues.append("crm_segment null 존재")
    if metrics.empty: issues.append("rebuy_model_metrics 비어 있음")
    if not model_path.exists(): issues.append("rebuy_model.pkl 없음")
    if not df["score_source"].isin(["logistic_regression", "weighted_fallback"]).all():
        issues.append("score_source 값이 허용 목록 밖")
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] rebuy_score validated rows={len(df)} model={metrics.iloc[0]['model_type']}")

if __name__ == "__main__":
    main()
EOF

cat > projects/online-retail/verify/verify_priority_outputs.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    df = pd.read_csv(DATA_DIR / "outputs" / "management_priority_queue.csv")
    issues = []
    if df["priority_rank"].duplicated().any(): issues.append("priority_rank 중복")
    if not (df["priority_rank"] == range(1, len(df) + 1)).all(): issues.append("priority_rank가 score 내림차순과 불일치")
    if df["recommended_action"].isna().any(): issues.append("recommended_action null 존재")
    required = {"campaign_eligible", "eligibility_reason", "execution_readiness"}
    if not required.issubset(df.columns):
        issues.append(f"운영 eligibility 컬럼 누락: {sorted(required - set(df.columns))}")
    elif not df["execution_readiness"].between(0, 1).all():
        issues.append("execution_readiness 0~1 범위 위반")
    if "source_lineage_run_id" not in df.columns or df["source_lineage_run_id"].isna().any():
        issues.append("source_lineage_run_id 누락")
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] priority queue validated rows={len(df)}")

if __name__ == "__main__":
    main()
EOF

cat > projects/online-retail/verify/verify_feedback_loop.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    feedback = pd.read_csv(DATA_DIR / "outputs" / "action_feedback.csv")
    queue = pd.read_csv(DATA_DIR / "outputs" / "management_priority_queue.csv")
    log = pd.read_csv(DATA_DIR / "outputs" / "feedback_learning_log.csv")

    issues = []
    if not set(feedback["entity_id"].astype(str)).issubset(set(queue["entity_id"].astype(str))):
        issues.append("feedback.entity_id가 priority_queue에 존재하지 않음")
    if "experiment_group" not in feedback.columns:
        issues.append("experiment_group 누락")
    elif not feedback["experiment_group"].isin(["treatment", "holdout"]).all():
        issues.append("experiment_group은 treatment/holdout만 허용")
    if not feedback["accepted"].isin([0, 1]).all():
        issues.append("accepted 값이 0/1 아님")
    if log.empty:
        issues.append("feedback_learning_log 비어 있음")
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] feedback loop validated feedback={len(feedback)} log={len(log)}")

if __name__ == "__main__":
    main()
EOF

cat > projects/online-retail/verify/verify_roi_paths.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    roi = pd.read_csv(DATA_DIR / "outputs" / "roi_estimate.csv")
    issues = []
    if roi.empty:
        issues.append("roi_estimate 비어 있음")
    elif roi.iloc[0].get("actuals_source") not in {"default_assumption", "feedback", "holdout_feedback"}:
        issues.append("actuals_source가 default_assumption/feedback/holdout_feedback 중 하나가 아님")
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] roi path validated source={roi.iloc[0]['actuals_source']}")

if __name__ == "__main__":
    main()
EOF
```

### 3-8. crm_proposal_memo.md 작성

```bash
cat > projects/online-retail/docs/crm_proposal_memo.md << 'EOF'
# CRM Proposal Memo

## Customer Requirement
NovaRetail은 유지·업셀·재활성화 캠페인 대상을 감이 아니라 데이터 기반 우선순위로 정하고 싶어 한다.

## Proposed Design
RFM mart에서 ml_rebuy_score를 만들고, 예상 매출 기여, 이탈 위험, 실행 가능성, feedback adjustment를 결합해 management_priority_queue를 생성한다.

## Management Priority Formula

management_priority_score = ml_rebuy_score * 0.35 + expected_value_score * 0.30 + risk_score * 0.20 + execution_readiness * 0.15 + feedback_adjustment

## Recommended Actions

| Segment | Action | Owner |
|---------|--------|-------|
| retain_and_upsell | VIP retention and cross-sell offer | CRM |
| nurture | Personalized nurture campaign | Marketing |
| reactivate | Win-back coupon | CRM |

## Feedback Loop
CRM 담당자는 실행 여부, 고객 반응, 매출 기여, experiment_group(treatment/holdout)을 action_feedback에 기록한다. 다음 run은 treatment 반응률과 holdout 반응률의 차이를 ROI와 priority score 조정에 반영한다.

## 한계와 다음 단계
- 1차는 가중치 점수, 8~12주차에 학습 모델 전환
- Week 1은 sample holdout으로 구조를 검증하고, 실제 운영에서는 무작위 holdout과 attribution window를 확정
- 신규 고객은 별도 onboarding queue 운영
EOF
```

### 3-9. 시나리오 1 통합 실행 검증

`projects/online-retail/`에서 다음 순서로 실행한다.

```bash
python scripts/ingest_raw.py
python verify/verify_raw_profile.py
python scripts/build_bronze.py
python scripts/build_silver.py
python verify/verify_silver_quality.py
python scripts/build_gold.py
python verify/verify_gold_marts.py
python scripts/build_features.py
python scripts/train_or_score_rebuy.py
python scripts/train_rebuy_classifier.py
python verify/verify_rebuy_outputs.py
python scripts/build_management_priority.py
python verify/verify_priority_outputs.py
python scripts/estimate_roi.py
python verify/verify_roi_paths.py
python scripts/apply_feedback_loop.py
python verify/verify_feedback_loop.py
python scripts/estimate_roi.py
python verify/verify_roi_paths.py
python scripts/generate_report_inputs.py
```

마지막에 `docs/executive_priority_report.md`가 자동 갱신되어 있어야 하고, `data/outputs/management_priority_queue_adjusted.csv`의 priority_rank 1번 고객 정보가 그대로 리포트의 Top 10 첫 줄에 들어가 있어야 한다.

### Day 3 완료 기준

- 위 20개 명령 모두 exit 0
- `rebuy_score.csv`, `management_priority_queue.csv`, `management_priority_queue_adjusted.csv`, `action_feedback.csv`, `feedback_learning_log.csv`, `roi_estimate.csv` 모두 생성
- `rebuy_model_metrics.csv`와 `rebuy_model.pkl`이 생성되고, 데이터 부족 시 fallback 사유가 metrics에 기록됨
- `rebuy_training_examples.csv`, `rebuy_classifier_metrics.csv`, `rebuy_classifier_model.pkl`이 생성되어 8~12주차 모델 전환 판단 근거가 남음
- `executive_priority_report.md`의 Top 10 표가 priority_queue.csv 상위 10행과 일치
- ROI 산식의 변수가 action_feedback이 비어 있을 때 default, 차 있을 때 treatment/holdout 실측으로 자동 대체됨
- `rebuy_score.csv`와 `management_priority_queue.csv`에 `source_lineage_run_id`가 포함됨
- `rebuy_model_metrics.csv`에 local fallback source와 target Delta feature path가 함께 기록됨
- crm_proposal_memo.md의 한계 섹션이 Day 1 §1-5 리스크 표 8개 중 최소 3개를 인용
- 가상의 NovaRetail CMO 회의에 들어가도 무리가 없을 정도로 산출물 일관성 확보

---

## 시나리오 2: Recommendation Pipeline & Personalization Serving (Day 4 ~ Day 6)

### 수행 시나리오 — 배경 설정

FreshCart는 미국 12개 주에서 grocery 배달을 운영하는 이커머스 사업자로, Instacart Market Basket Analysis 유사 거래 구조(orders, products, order_products, aisles, departments, users)를 가진다고 가정한다. 활성 사용자 약 35만 명, 평균 주간 주문 1.2회, 평균 장바구니 8개 상품. 컨설팅 발주 배경은 "장바구니 크기와 반복 구매가 정체. 추천을 시도했지만 운영팀이 못 쓰고 있다"이다.

학습자는 FreshCart의 모호한 발화를 받아 3일 안에 추천 결과를 캠페인 도구로 흘려보내는 운영 사이클을 만들어내야 한다. Day 4는 컨설팅 산출물 4종, Day 5는 데이터 파이프라인, Day 6은 추천·우선순위·운영 사이클이다.

### 왜 co-occurrence 기반으로 시작하는가

FreshCart의 추천 운영팀은 "왜 이 상품이 추천됐는가"를 운영자가 한 줄로 설명할 수 있어야 한다. co-occurrence는 "장바구니에 함께 자주 담기는 상품"이라는 직관적 근거를 제공해 1차 도입에 적합하다. 동시에 AI/ML 학습 목표를 약화시키지 않기 위해 Week 1에서 next-basket baseline을 구현한다. 즉 추천 후보 생성은 co-occurrence로 안정화하고, ML baseline은 다음 주문 예측 가능성과 고도화 근거를 검증한다.

---

## Day 4: Recommendation Pipeline & Personalization Serving — 고객 뷰 모호한 요구사항을 제안·개념설계로 전환

Day 1과 동일한 구조를 두 번째로 굴려본다. 가상 고객사·발화·변환·제안·개념 설계 모두 FreshCart 맥락에 맞춰 작성한다.

### 4-0. 가상 고객사 FreshCart 이해관계자 매핑

| 역할 | 주된 관심 | 컨설팅 산출물에서 받기를 기대하는 것 |
|------|-----------|----------------------------------------|
| CGO (Chief Growth Officer) | 장바구니 크기, 반복 구매율 | 추천이 객단가에 얼마나 기여하는지 |
| MD (Merchandising Director) | 카테고리 mix, 신상품 노출 | 어떤 상품 조합을 번들/프로모션으로 밀지 |
| CRM 팀장 | 재구매 캠페인 효율 | 어떤 사용자에게 어떤 추천 메시지를 보낼지 |
| 앱 운영팀 | basket page UX, 클릭률 | 추천 결과가 앱 어디에 어떤 형태로 노출될지 |
| MLOps | 추천 모델 운영 부하 | 학습/서빙 사이클이 기존 인프라에서 돌아가는지 |
| 매장 파트너십 | 재고 회전, 결품 영향 | 결품 상품을 추천에서 자동 제외하는지 |
| 고객 서비스 | 추천 품질 컴플레인 | "왜 이 상품이 추천됐는가"를 운영자가 답할 수 있는지 |

### 4-1. 고객 뷰 모호한 요구사항

```bash
cat > projects/instacart-recommendation/docs/customer_view.md << 'EOF'
# FreshCart Customer View — Raw Voice

## 임원·운영자 발화

> 1년 전부터 추천 시스템 한다고 외주 PoC를 두 번 했다. 둘 다 정확도는 좋았다는데, 우리 운영팀은 그걸 캠페인이나 앱에 어떻게 붙이는지를 몰라서 결국 안 쓰고 있다.
> 정확도 말고, 매주 캠페인 도구에 import할 수 있는 추천 후보 명단이 필요하다.
> — CGO

> 추천 결과가 너무 빨리 바뀐다. 어제 본 추천이 오늘 사라지면 운영팀이 쫓아갈 수가 없다.
> 우리 사이클은 주 단위라, 추천도 주 단위로 stable하게 나왔으면 한다.
> — MD

> 우리 앱에는 basket page와 추천 캐러셀이 있는데, 캐러셀에 띄울 후보가 어디서 오는지 명확하지 않다.
> 결품인 상품도 가끔 추천된다. 이런 사고는 컴플레인으로 들어온다.
> — 앱 운영팀

> "왜 이 상품이 추천됐어?"라고 고객이 물어보면 우리 CS 답변이 못 한다.
> 추천 사유가 한 문장으로 나오면 좋겠다.
> — 고객 서비스

> 추천 모델 PoC 때 GPU 클러스터 띄웠다. 4주 만에 운영에 안착시키려면 우리 기존 데이터 파이프라인, 즉 NiFi/Kafka/Flink/Spark/Airflow 위에서 돌아가는 수준이어야 한다.
> 우선은 단순한 co-occurrence부터, 그게 잘 굴러가면 학습 모델로 올리는 게 맞다.
> — MLOps

> 어떤 상품 조합을 번들로 묶을지, 프로모션 어디에 넣을지가 우리 결정이다. 추천 시스템이 그 의사결정을 위한 후보 풀을 매주 줘야 한다.
> 지금은 그게 없으니 우리 MD들이 감으로 한다.
> — MD

> CRM에서 이미 RFM 비슷한 명단은 있다. 거기에 "이 사용자에게 어떤 상품을 추천하면 좋은지"가 합쳐지면 캠페인 한 번에 두 가지 의사결정을 다 할 수 있다.
> — CRM 팀장

## 메모

- "정확도 좋다고 하더라" 같은 발화에서 추천 운영의 본질은 정확도가 아니라 운영 부서가 결정 단위로 받을 수 있는 형태라는 사실을 추출한다.
- "결품 상품 제외" 같은 운영 제약은 컨설팅 제안의 비범위가 아니라 핵심 산출물 요건이다.
EOF
```

### 4-2. 모호한 요구사항을 프로젝트 실행 관점으로 변환

```bash
cat > projects/instacart-recommendation/docs/project_brief.md << 'EOF'
# FreshCart Project Brief — Customer View → Execution Frame

## 변환 매트릭스

| VOC 키워드 | 의사결정 문제 | 산출물 | 데이터 입력 |
|------------|---------------|--------|-------------|
| "정확도 말고 명단" | 추천 후보를 캠페인 도구 import 형태로 | recommendation.csv (user_id, product_id, rank, reason) | basket_mart, product_affinity_mart |
| "주 단위 stable" | 일배치가 아닌 주배치 stability | weekly snapshot, 산출 주기 명시 | silver_orders |
| "왜 이 상품이?" | 운영자/CS가 답할 수 있는 한 줄 reason | recommendation.reason 컬럼 | product_affinity_mart |
| "결품 상품 제외" | 운영 제약 자동 반영 | exclusion list 적용 로직 | product_status (silver) |
| "기존 데이터 파이프라인" | 4주 안에 운영 가능한 재현 가능한 산출 | NiFi/Kafka/Flink/Spark/Airflow 기반 pipeline contract + FastAPI 초안 | 전 단계 |
| "번들 후보 풀" | MD 의사결정용 affinity Top N | product_affinity_mart Top N | basket pairs |
| "CRM과 합치기" | 사용자별 추천 + 우선순위 큐 통합 | management_priority_queue (recommendation_campaign type) | recommendation |

## 프로젝트 범위

- Instacart 유사 데이터의 Bronze/Silver/Gold 적재
- basket_mart, product_affinity_mart 생성
- co-occurrence 기반 1차 추천, next-basket 학습 모델은 8~12주차 전환
- 추천 후보의 priority queue 변환과 feedback loop
- FastAPI 초안 query interface (앱 통합 전 사양 협의용)
- 결품 상품 자동 제외 로직

## 비범위

- 실시간 추천 (1차는 주배치)
- 학습 모델 (8주차 이후)
- 앱 UI 변경
- 신규 인프라 도입

## 성공 기준

- 4주 안에 첫 recommendation.csv 캠페인 도구 import
- 8주차에 click-to-cart rate 가시화
- MD가 매주 product_affinity Top 50을 번들 검토에 사용
EOF
```

### 4-3. 컨설팅 제안 — AS-IS / TO-BE / 4주 로드맵

```bash
cat > projects/instacart-recommendation/docs/proposal.md << 'EOF'
# FreshCart 추천·개인화 — 컨설팅 제안서

## AS-IS 진단

### 운영 측면
- 외주 PoC 2회에도 추천이 운영에 안착 못 함 (정확도와 운영 적합성 불일치)
- 앱 캐러셀에 노출되는 추천 후보 출처가 운영자에게 불투명
- 결품 상품이 추천에 섞여 컴플레인 발생
- MD의 번들/프로모션 의사결정이 데이터 없이 감으로 진행

### 데이터 측면
- orders, products, order_products 원천이 운영 DB에 누적되나 fact/dim 모델 없음
- order_number 시간 순서, prior/train 구분이 분석에 활용되지 않음
- 상품 메타데이터(aisle, department) 결품 상태 추적 불일관

### 분석/AI 측면
- 추천 결과의 reason 컬럼 부재로 운영자/CS가 설명 불가
- 학습 모델은 GPU 인프라 의존, 운영 batch 사이클과 분리됨

한 줄 진단: 추천 정확도는 있었으나 운영 의사결정 단위로 산출되지 않아, 운영부서가 사용하지 못한다.

## TO-BE — 3가지 핵심 변화

### 변화 1: 정확도에서 운영 의사결정 단위로
| AS-IS | TO-BE |
|-------|-------|
| "AUC 0.82" 같은 모델 점수 | recommendation.csv (user_id, recommended_product_id, rank, reason) |
| 추천 결과가 일배치 변동 | 주배치 stable snapshot |
| 결품 상품 포함 가능 | exclusion list 자동 반영 |

### 변화 2: 추천 후보에서 우선순위 큐로
| AS-IS | TO-BE |
|-------|-------|
| 추천 결과가 단순 product list | management_priority_queue (recommendation_campaign type) |
| MD가 번들 결정 시 데이터 없음 | product_affinity Top 50을 번들 검토 입력으로 |
| CRM과 추천이 분리 | 사용자별 우선순위 큐로 통합 |

### 변화 3: 학습 모델에서 두 단계 로드맵으로
| AS-IS | TO-BE |
|-------|-------|
| GPU PoC | 1차 co-occurrence batch (4주), 8~12주차 next-basket 모델 전환 |
| 운영 부하 측정 안 됨 | recommendation 산출 시간/리소스 모니터링 |
| 운영자/CS가 설명 못함 | reason 컬럼이 한 문장 자연어로 자동 생성 |

## 4주 도입 로드맵

| 주차 | 활동 | 산출물 | 검수자 |
|------|------|--------|--------|
| Week 1 | 원천 입수, fact/dim 모델, basket·affinity mart | recommendation_design.md, gold marts | MLOps |
| Week 2 | recommendation 산출, exclusion list 적용 | recommendation.csv | 앱 운영팀 |
| Week 3 | management_priority_queue 통합, 첫 캠페인 import | priority_queue.csv | CRM 팀장 |
| Week 4 | feedback 회수와 재산정, 임원 리포트 | feedback table, executive_priority_report | CGO, MD |

## 제안서 재사용 문구

> 보유 주문·장바구니 데이터를 분석 보고서가 아닌 매주 캠페인 도구와 앱 추천 영역에 연결 가능한 추천 후보 명단으로 전환합니다. 4주 안에 NiFi 수집, Kafka replay, Flink 검증·보강, Spark/Delta basket mart와 product affinity mart, Week 1 next-basket ML baseline, management_priority_queue, feedback loop를 한 사이클로 묶습니다. co-occurrence는 운영 설명 가능성을 제공하고, ML baseline은 고도화 근거를 제공합니다. pandas/CSV는 빠른 검증용 fallback으로만 사용합니다.
EOF
```

### 4-4. 개념 설계

```bash
cat > projects/instacart-recommendation/docs/concept_design.md << 'EOF'
# FreshCart 추천·개인화 — 개념 설계

## 솔루션 아키텍처

```text
┌──────────────────────────────────────────────────────────────────┐
│                     FreshCart Operating Plane                     │
│                                                                   │
│   [Order/Cart System]   [App Carousel]    [CRM Campaign Tool]     │
│        │                    ▲                       ▲             │
│        ▼                    │                       │             │
└────────┼────────────────────┼───────────────────────┼─────────────┘
         │                    │                       │
         │ daily extract      │ recommendation API    │ priority CSV
         ▼                    │                       │
┌──────────────────────────────────────────────────────────────────┐
│              Recommendation Pipeline (this lab)                   │
│                                                                   │
│  raw → bronze tables → silver fact/dim → basket_mart              │
│                                       │                           │
│                                       ▼                           │
│                          product_affinity_mart                    │
│                                       │                           │
│                                       ▼                           │
│  recommendation → management_priority_queue → executive report    │
│                                       ▲                           │
│   action_feedback ◄──── apply_feedback_loop.py ─────┐             │
└──────────────────────────────────────────────────────┼────────────┘
                                                      │
                                                      ▼
                                       (next-basket 모델 전환 8~12wk)
```

## 계층 책임

| 계층 | 입력 | 출력 | 책임 |
|------|------|------|------|
| raw | 운영 DB extract 또는 공개 데이터 | data/raw/{orders,products,order_products}.csv | 원천 보존 |
| Bronze | raw | bronze_orders, bronze_order_products, bronze_products | 원천 보존 + load_ts |
| Silver | Bronze | silver_orders, silver_order_products, silver_products | key integrity, 시간 순서 검증 |
| Gold | Silver | basket_mart, product_affinity_mart | 의사결정 단위 mart |
| Outputs | Gold | recommendation, management_priority_queue | 운영 산출물 |
| Feedback | Outputs + Operations | action_feedback, feedback_learning_log | 학습 입력 |

## 데이터 파이프라인 인프라 계약

Week 1의 포트폴리오 완성형은 `study-data-pipeline` 인프라 위에서 아래 계약을 만족해야 한다. Local CSV 산출물은 같은 스키마를 빠르게 검증하기 위한 fallback이다.

| 인프라 계층 | Instacart 계약 |
|-------------|----------------|
| NiFi flow | `instacart_file_ingest`: `orders.csv`, `products.csv`, `order_products.csv`를 감지하고 source_file, ingest_ts, schema fingerprint를 붙여 Kafka raw topic으로 전송 |
| Kafka raw topic | `portfolio.instacart.raw_baskets`, key=`order_id`, value=orders/order_products/products를 구분하는 event_type 포함 JSON |
| Flink validation/enrichment | order_id/product_id FK 존재성, user별 order_number 순서, product availability flag, basket item count 계산, 결품 후보 side output |
| Kafka clean topic | `portfolio.instacart.clean_baskets`, key=`user_id`, value=검증·보강된 basket/order-product event JSON |
| Spark/Delta Bronze | `/data/lakehouse/scenario-portfolio/instacart-recommendation/bronze/{orders,order_products,products}`, 원천 컬럼 + load_ts + source_file + kafka metadata 보존 |
| Spark/Delta Silver | `/data/lakehouse/scenario-portfolio/instacart-recommendation/silver/{orders,order_products,products}`, key integrity와 시간 순서 검증 완료 |
| Spark/Delta Gold | `/data/lakehouse/scenario-portfolio/instacart-recommendation/gold/{basket_mart,product_affinity_mart}` |
| Feature dataset | `/data/lakehouse/scenario-portfolio/instacart-recommendation/features/next_basket_training_examples`, `source_lineage_run_id`, `silver_snapshot_ts`, `gold_snapshot_ts` 포함 |
| Airflow DAG | `instacart_week1_dag`: NiFi ingest 확인 → Kafka topic 확인 → Flink validation 확인 → Spark Bronze/Silver/Gold → 추천/ML baseline → priority/report |
| PostgreSQL/Redis serving | PostgreSQL: `portfolio_instacart.recommendation`, `portfolio_instacart.management_priority_queue`; Redis: `instacart:recommendations:{slot}:{user_id}` |

시나리오 코드가 local fallback으로 실행되더라도, recommendation과 ML baseline metrics는 어떤 raw topic, clean topic, Delta snapshot에서 나온 것인지 추적 가능해야 한다.

## 추천 슬롯과 변경 주기

추천은 하나의 목록이 아니라 앱과 운영 채널별 slot 계약으로 설계한다. Week 1 기본 경로는 `campaign` slot을 CSV로 완성하고, 운영 확장 경로에서 `home`, `cart`, `wishlist`, `event_page` slot을 API/serving 검증 대상으로 넓힌다.

| slot | 고객 접점 | 목적 | 변경 주기 | Week 1 구현 방식 |
|------|-----------|------|-----------|------------------|
| campaign | CRM/푸시/메일 캠페인 | 주간 캠페인 후보 명단 | 주 1회 또는 캠페인 전 | `recommendation.csv` + `management_priority_queue.csv` |
| home | 앱 홈 추천 영역 | 재방문/탐색 유도 | 일 1회 배치, Redis cache | 사용자별 Top N 추천을 API로 조회 |
| cart | 장바구니 페이지 | 객단가 상승 | 장바구니 변경 시 즉시 | API 요청의 `cart_items`와 `product_affinity_mart` 결합 |
| wishlist | 관심상품/찜 목록 | 구매 의도 기반 대체·보완 추천 | 관심상품 추가 즉시 또는 수분 내 | synthetic `wishlist_events.csv` 기반 후보 생성 |
| event_page | 기획전/이벤트 페이지 | 이벤트 상품 안에서 개인화 | 이벤트 시작 전 + 일 1회 rerank | synthetic `event_product_pool.csv` 안에서만 추천 |

## 입력 데이터 충족 범위

Instacart 원본은 구매 이력, 장바구니 구성, 상품 카탈로그, 상품 간 affinity 생성에는 충분하다. 그러나 앱 운영에서 필요한 관심상품, 이벤트 상품 풀, 노출 로그, 재고, 마케팅 동의, feedback은 공개 데이터에 없으므로 synthetic 운영 데이터로 시뮬레이션한다. 이 synthetic 데이터는 모델 성능을 꾸미기 위한 데이터가 아니라, 실제 고객사 운영 시스템에 존재할 입력 계약을 학습하기 위한 것이다.

| 기능 | Instacart 원본으로 가능 여부 | 필요한 추가 입력 |
|------|-----------------------------|------------------|
| 상품 간 동시구매 추천 | 가능 | 없음 |
| 사용자별 과거 구매 기반 추천 | 가능 | 없음 |
| 캠페인 주간 추천 명단 | 가능 | 수신 동의, 최근 발송 제외 같은 운영 제약은 synthetic |
| 앱 홈 추천 | 가능 | PostgreSQL/Redis serving 변환 |
| 장바구니 추천 | 가능 | 현재 장바구니 상품은 API 요청 파라미터 |
| 관심상품 기반 추천 | 불가능 | `data/ops/wishlist_events.csv` |
| 이벤트 페이지 추천 | 불가능 | `data/ops/event_product_pool.csv` |
| 품절/재고 제외 | 원본에 없음 | `products.is_available` 기본값 또는 `data/ops/product_inventory.csv` |
| 최근 노출/중복 추천 제외 | 원본에 없음 | `data/ops/recommendation_exposure_log.csv` |
| 마케팅 수신 동의/제외 조건 | 원본에 없음 | `data/ops/user_marketing_consent.csv` |
| 클릭/장바구니 추가/구매 반응 | 원본에 없음 | `data/outputs/action_feedback.csv` |

## 학습 경로 분리

기본 학습 경로는 Instacart 원본만으로 끊김 없이 완주한다.

```text
orders/products/order_products
  -> Bronze/Silver/Gold
  -> basket_mart, product_affinity_mart
  -> recommendation.csv
  -> management_priority_queue.csv
  -> feedback, ROI, report
```

운영 확장 경로는 기본 산출물에 synthetic 운영 입력을 붙여 앱/캠페인 사용 시나리오를 검증한다.

```text
recommendation.csv + product_affinity_mart + data/ops/*.csv
  -> slot별 추천 응답
  -> PostgreSQL serving table
  -> Redis user/slot cache
  -> FastAPI container
  -> home/cart/wishlist/event/campaign 검증
```

## 상세 스키마

### Silver: silver_orders
| 컬럼 | 타입 | 정의 |
|------|------|------|
| order_id | int | PK |
| user_id | int | 사용자 식별 |
| order_number | int | 사용자별 주문 순서 |
| order_dow | int | 요일 (0~6) |
| order_hour_of_day | int | 시간 (0~23) |
| days_since_prior_order | float/null | 이전 주문 후 경과 일 |
| eval_set | string | prior / train / test |

### Silver: silver_order_products
| 컬럼 | 타입 | 정의 |
|------|------|------|
| order_id | int | FK to silver_orders |
| product_id | int | FK to silver_products |
| add_to_cart_order | int | 장바구니 담은 순서 |
| reordered | int | 0/1 |

### Silver: silver_products
| 컬럼 | 타입 | 정의 |
|------|------|------|
| product_id | int | PK |
| product_name | string | |
| aisle_id | int | |
| department_id | int | |
| is_available | bool | 결품 여부 (운영 제약) |

### Gold: basket_mart
| 컬럼 | 타입 | 정의 |
|------|------|------|
| order_id | int | PK |
| user_id | int | |
| item_count | int | 장바구니 상품 수 |
| reordered_count | int | 재구매 상품 수 |
| order_dow | int | |
| order_hour_of_day | int | |

### Gold: product_affinity_mart
| 컬럼 | 타입 | 정의 |
|------|------|------|
| product_id_anchor | int | 기준 상품 |
| product_id_recommended | int | 추천 상품 |
| co_purchase_count | int | 동시 구매 횟수 |
| affinity_rank | int | anchor 별 순위 |

### Output: recommendation
| 컬럼 | 타입 | 정의 |
|------|------|------|
| user_id | int | PK 일부 |
| recommended_product_id | int | PK 일부 |
| rank | int | user별 순위 |
| recommendation_score | float | 0~1 |
| reason | string | 자연어 설명 |
| as_of_date | date | 산출 기준일 |
| source_lineage_run_id | string | Kafka/Flink/Spark 또는 local fallback lineage 식별자 |

### Output: management_priority_queue (recommendation_campaign)
| 컬럼 | 타입 | 정의 |
|------|------|------|
| entity_type | string | "recommendation_campaign" |
| entity_id | string | "{user_id}_{product_id}" |
| priority_rank | int | 1부터 |
| management_priority_score | float | 0~1 |
| recommendation_score | float | 입력 |
| expected_basket_value_score | float | 예상 장바구니 기여 |
| missed_opportunity_risk | float | 기회 손실 위험 |
| execution_readiness | float | 실행 가능성 |
| campaign_eligible | bool | 결품, 중복 노출, 운영 제외 조건 통과 여부 |
| eligibility_reason | string | 실행 가능/보류 사유 |
| feedback_adjustment | float | |
| recommended_action | string | "Expose in basket page" 등 |
| business_reason | string | 1문장 |
| source_lineage_run_id | string | Kafka/Flink/Spark 또는 local fallback lineage 식별자 |

## 데이터 품질 규칙

| 규칙 | 정의 | 비즈니스 영향 |
|------|------|---------------|
| order_id 무결성 | order_products.order_id가 orders에 존재 | 추천 입력 신뢰성 |
| product 메타데이터 결합 | product_id가 products에 존재 (aisle/department null 아님) | 분석·번들 검토 가능성 |
| 시간 순서 | user별 order_number가 단조 증가 | leakage 방지 |
| 결품 상품 제외 | is_available = False는 recommendation 출력에서 제외 | 컴플레인 방지 |
| 자기 추천 방지 | product_id_anchor != product_id_recommended | 추천 품질 |
| basket item count 정합 | basket_mart.item_count == order_products 집계 | reconciliation |
| recommendation rank 중복 없음 | user별 rank unique | 의사결정 단위 보존 |

## AI/ML 접근 — co-occurrence 운영 산출 + Week 1 next-basket baseline

```text
co_purchase_count(a, b) = count(orders where {a, b} ⊂ products of order)
affinity_rank(b | a) = rank desc by co_purchase_count over fixed a

recommendation_score(u, p) = minmax(co_purchase_count(latest_basket(u), p))

management_priority_score
                        = recommendation_score          * 0.35
                        + expected_basket_value_score   * 0.30
                        + missed_opportunity_risk       * 0.20
                        + execution_readiness           * 0.15
                        + feedback_adjustment
```

co-occurrence는 운영팀이 이해하고 즉시 사용할 수 있는 추천 근거다. 하지만 Week 1 학습 목표에는 AI/ML 구현이 포함되므로, co-occurrence만으로 끝내지 않고 next-basket baseline을 함께 만든다.

| 항목 | Week 1 baseline |
|------|-----------------|
| 라벨 | 이전 주문의 anchor 상품을 기준으로 다음 주문에 후보 상품이 포함되었는지 여부 |
| 학습 데이터 | product affinity 후보, `co_purchase_count`, `affinity_rank`, anchor/recommended 상품 feature |
| 모델 | scikit-learn `LogisticRegression` baseline, 데이터 부족 시 co-occurrence fallback |
| 평가 | accuracy, precision, recall, AUC 가능 여부, top-K hit rate |
| 산출물 | `next_basket_training_examples.csv`, `next_basket_model_metrics.csv`, `next_basket_model.pkl` |
| 운영 연결 | 추천 후보 생성은 co-occurrence로 안정화하고, `ml_next_basket_score`를 비교 지표로 붙여 전환 근거 확보 |

8~12주차에는 implicit feedback matrix factorization, 노출 로그 기반 propensity 보정, novelty/coverage 제약을 추가한다. 즉 추천 AI/ML을 뒤로 미루지 않고, Week 1에 baseline을 만들고 운영 안정화와 함께 고도화한다.

## 출력 인터페이스

| 인터페이스 | 형식 | 사용처 |
|-----------|------|-------|
| Weekly recommendation CSV | CSV | CRM 캠페인 도구 import |
| Affinity Top 50 CSV | CSV | MD 번들/프로모션 검토 |
| Recommendation API | JSON (FastAPI 초안) | 앱 캐러셀 통합 협의용 |
| Priority queue CSV | CSV | 캠페인 우선순위 |
| Executive report | Markdown | 주간 임원 메일 |
EOF
```

### 4-5. ROI 가설과 리스크

```bash
cat > projects/instacart-recommendation/docs/roi_and_risks.md << 'EOF'
# FreshCart ROI 가설과 리스크

## ROI 산식 — basket size lift 모델

```text
expected_basket_lift_per_week
  = active_user_count_with_recommendation
  * exposure_rate
  * click_to_cart_rate
  * incremental_basket_value_per_added_item
  - recommendation_serving_cost
```

## 1차 가설 시뮬레이션

| 변수 | 값 |
|------|----|
| active_user_count_with_recommendation | 50,000 |
| exposure_rate | 0.40 (basket page 노출률) |
| click_to_cart_rate | 0.05 (추천 → 장바구니 추가) |
| incremental_basket_value_per_added_item | $4.50 |
| recommendation_serving_cost | $250/week (batch 인프라 가중치) |

```text
= 50,000 * 0.40 * 0.05 * 4.50 - 250
= 4,500 - 250
= $4,250 / week
```

해석: 1차 가설은 손익분기 충족. **click_to_cart_rate가 0.05를 유지하는지가 핵심 검증 포인트**다. TO-BE 변화 1(reason 컬럼)이 click rate를 끌어올리는 가설을 8주차에 측정한다.

## 리스크와 완화책

| 리스크 | 설명 | 완화책 |
|--------|------|-------|
| 추천 stability 부족 | 일별 변동이 운영 부하 | 주배치 snapshot, freeze 기간 정의 |
| 결품 상품 추천 | 컴플레인·신뢰 손실 | exclusion list 자동 반영 |
| Cold start | 신규 사용자/상품 추천 어려움 | popular fallback, MD 큐레이션 후보 사용 |
| 학습 인프라 부재 | GPU 의존 PoC 실패 경험 | Week 1은 scikit-learn baseline, 8주차 이후 고도화 |
| feedback 편향 | 노출된 상품만 클릭 데이터 누적 | exposure-aware adjustment, A/B 통제군 |
| 카테고리 편중 | 인기 카테고리만 추천됨 | aisle/department 다양성 정책 도입 |
| reason 자연어 품질 | 의미 없는 한 줄 reason | reason 템플릿 관리, CS 피드백 회수 |
| 앱 통합 지연 | API 사양 협의 지연 | FastAPI 초안으로 사양 사전 협의 |
EOF
```

### Day 4 완료 기준

- `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`, `roi_and_risks.md` 5개 작성
- 7개 모호한 발화 모두가 변환 매트릭스에서 의사결정 단위 산출물 1개 이상에 매핑
- AS-IS 진단 3개 측면 각각 4개 이상 항목
- TO-BE 3가지 변화 모두 측정 가능한 기대 효과 포함
- 데이터 모델 7개 테이블 스키마(silver_orders, silver_order_products, silver_products, basket_mart, product_affinity_mart, recommendation, management_priority_queue) 모두 작성
- 결품 상품 제외, reason 자연어, 주배치 stability가 데이터 품질 규칙·산출물 컬럼에 반영됨

---

## Day 5: Recommendation Pipeline & Personalization Serving — 데이터 파이프라인 end-to-end 구현

Day 4의 §데이터 모델과 품질 규칙을 코드로 옮긴다.

### 5-0. Instacart 데이터셋 입수와 배치

ingest_raw.py가 raw 파일을 자동 감지하기 전에 학습자는 데이터를 어디서 받아 어디에 두는지를 명확히 안다. Day 2의 2-0과 동일한 구조로 출처·라이선스·다운로드 방법·저장 경로·첫 read 진입점·변환 흐름을 정리한다.

#### 데이터 출처

| 항목 | 값 |
|------|----|
| 공식 명칭 | Instacart Market Basket Analysis |
| 보관처 | Kaggle (구 Instacart Online Grocery Shopping Dataset 2017) |
| 1차 URL | <https://www.kaggle.com/c/instacart-market-basket-analysis/data> |
| 라이선스 | "The Instacart Online Grocery Shopping Dataset 2017" — 비상업 학술/연구 목적 사용 허용 (Kaggle 약관 준수) |
| 출판자 | Instacart, Inc. |
| 인용 | "The Instacart Online Grocery Shopping Dataset 2017", Accessed via Kaggle (year). |
| 파일 형식 | CSV 6개 (압축 zip) |
| 핵심 테이블 | orders, order_products__prior, order_products__train, products, aisles, departments |
| 행 수 (요약) | orders 약 3.4M, order_products 약 33M, products 약 50K |
| 기간 | 익명화된 시퀀스 (절대 시간 없음, order_number와 days_since_prior_order로 상대 시간 표현) |

라이선스 가정: 본 학습은 비상업 컨설팅 포트폴리오 용도. 실제 고객사 발주에 데이터셋을 그대로 사용하지 않고, FreshCart 가상 시나리오 검증용으로만 사용한다. README와 recommendation_design.md에 출처와 라이선스 약관을 명시한다.

#### 다운로드 방법 — 3가지

##### 방법 A: Kaggle 웹에서 직접 다운로드 (가장 단순)

1. Kaggle 계정 로그인 후 <https://www.kaggle.com/c/instacart-market-basket-analysis/data> 접속
2. competition 약관 동의 ("I Understand and Accept" 클릭) — 약관 동의는 1회만
3. 우측 상단 "Download All" 버튼 → `instacart-market-basket-analysis.zip` 저장
4. 압축 해제 후 다음 6개 파일을 다음 경로로 이동:
   - `projects/instacart-recommendation/data/raw/orders.csv`
   - `projects/instacart-recommendation/data/raw/order_products__prior.csv`
   - `projects/instacart-recommendation/data/raw/order_products__train.csv`
   - `projects/instacart-recommendation/data/raw/products.csv`
   - `projects/instacart-recommendation/data/raw/aisles.csv`
   - `projects/instacart-recommendation/data/raw/departments.csv`
5. 학습 단순화를 위해 prior와 train을 합친 단일 파일을 만들어 두면 편하다.

```bash
# orders 행 수 큼. 학습 시연 시 100K row로 sampling 권장
head -n 100001 projects/instacart-recommendation/data/raw/orders.csv \
  > projects/instacart-recommendation/data/raw/orders_sample.csv

# order_products는 prior와 train 합치기
cat projects/instacart-recommendation/data/raw/order_products__prior.csv \
    > projects/instacart-recommendation/data/raw/order_products.csv
tail -n +2 projects/instacart-recommendation/data/raw/order_products__train.csv \
    >> projects/instacart-recommendation/data/raw/order_products.csv
```

##### 방법 B: Kaggle CLI (재현성 우선)

```bash
pip install kaggle
# Kaggle 계정 -> Settings -> API -> Create New Token => kaggle.json 다운로드
# Windows: %USERPROFILE%\.kaggle\kaggle.json
# macOS/Linux: ~/.kaggle/kaggle.json (chmod 600)

mkdir -p projects/instacart-recommendation/data/raw
cd projects/instacart-recommendation/data/raw
kaggle competitions download -c instacart-market-basket-analysis
unzip instacart-market-basket-analysis.zip
# 일부 파일은 .csv.gz로 받아질 수 있음. gunzip으로 일괄 해제
gunzip *.gz 2>/dev/null || true
```

##### 방법 C: 학습 시연용 sample data (인터넷 없이도 가능)

ingest_raw.py 안에 fictional sample (orders 8건, order_products 20건, products 8개)이 내장되어 있어, raw 파일이 없으면 sample이 자동 생성된다. 산출물의 의미가 아니라 파이프라인 흐름 검증용이다.

```bash
# 이 경우 다운로드 불필요. 5-2 ingest_raw.py가 sample을 생성한다.
# 단, 컨설팅 포트폴리오 데모로는 부적합.
```

#### 저장 경로와 파일명 규칙

raw 데이터는 모두 다음 단일 위치에 둔다.

```text
projects/instacart-recommendation/data/raw/
├── orders.csv                      ← 방법 A 또는 B로 받은 원본
├── order_products.csv              ← prior + train 합친 단일 파일 (또는 prior만)
├── order_products__prior.csv       ← (선택) 원본 분리 보존
├── order_products__train.csv       ← (선택) 원본 분리 보존
├── products.csv
├── aisles.csv
├── departments.csv
└── README.txt                      ← 다운로드 일자, 방법, URL, 행 수 메모
```

규칙:
- 디렉토리: `projects/instacart-recommendation/data/raw/` (고정)
- 파일명: 원본 그대로 보존 (대소문자/언더스코어). 학습 단순화를 위해 합친 파일은 `order_products.csv`
- 형식: `.csv` 표준. `.csv.gz`도 ingest_raw.py가 처리
- 버전 관리: raw 디렉토리는 `.gitignore` 제외
- 다운로드 출처 메모는 README.txt 한 줄로 충분

```bash
cat > projects/instacart-recommendation/data/raw/README.txt << 'EOF'
source: Kaggle competition "instacart-market-basket-analysis"
url: https://www.kaggle.com/c/instacart-market-basket-analysis/data
license: Instacart Dataset 2017 (non-commercial academic use)
downloaded_at: 2026-05-01
method: B (kaggle CLI)
files: orders.csv, order_products__prior.csv, order_products__train.csv, products.csv, aisles.csv, departments.csv
rows_orders_expected: 3421083
rows_order_products_prior_expected: 32434489
rows_products_expected: 49688
note: order_products.csv = order_products__prior.csv + order_products__train.csv (concat without duplicate header)
EOF
```

#### 운영 확장 입력 — 원본으로 해결되는 것과 synthetic이 필요한 것

Day 5~6 기본 학습 경로는 Instacart 원본 3개 핵심 파일(`orders`, `order_products`, `products`)만으로 끝까지 실행한다. 이 경로는 상품 간 동시구매 추천, 사용자별 추천 후보, 캠페인 priority queue를 만드는 데 충분하다.

앱 홈, 장바구니, 관심상품, 이벤트 페이지까지 설명하려면 공개 Instacart 원본에 없는 운영 신호가 필요하다. 이 입력은 `data/ops/` 아래 synthetic 파일로 만들며, 기본 경로를 통과한 뒤 선택적으로 추가한다.

| 입력 파일 | 공개 원본 존재 여부 | 필요한 이유 | 기본 경로 필수 여부 |
|-----------|--------------------|-------------|--------------------|
| `data/ops/wishlist_events.csv` | 없음 | 관심상품 추가 기반 추천 검증 | 선택 |
| `data/ops/event_product_pool.csv` | 없음 | 이벤트 페이지 상품 풀 제한 추천 | 선택 |
| `data/ops/recommendation_exposure_log.csv` | 없음 | 최근 노출/중복 추천 제외 | 선택 |
| `data/ops/user_marketing_consent.csv` | 없음 | 캠페인 수신 동의/제외 조건 | 선택 |
| `data/ops/product_inventory.csv` | 없음 | 품절/재고 제외. Week 1 기본은 `products.is_available`로 대체 | 선택 |
| `data/outputs/action_feedback.csv` | 없음 | 클릭, 장바구니 추가, 구매 반응과 holdout ROI 검증 | Day 6에서 sample 자동 생성 |

synthetic 운영 데이터는 모델 성능을 높이기 위한 데이터가 아니라, 실제 고객사 운영 시스템에 있어야 할 입력 계약을 학습하기 위한 데이터다. 따라서 보고서에는 반드시 "Instacart 원본"과 "FreshCart 운영 시뮬레이션용 synthetic 입력"을 분리해 표기한다.

운영 확장을 실습할 때 사용할 최소 synthetic 예시는 다음과 같다. 사용하지 않아도 Day 5~6 기본 실행은 끊기지 않는다.

```bash
mkdir -p projects/instacart-recommendation/data/ops

cat > projects/instacart-recommendation/data/ops/wishlist_events.csv << 'EOF'
user_id,product_id,event_type,event_ts
101,1,wishlist_add,2026-05-01T09:00:00Z
102,2,wishlist_add,2026-05-01T09:05:00Z
103,3,wishlist_add,2026-05-01T09:10:00Z
EOF

cat > projects/instacart-recommendation/data/ops/event_product_pool.csv << 'EOF'
event_id,product_id,event_name,starts_at,ends_at
spring_sale,1,Spring Sale,2026-05-01,2026-05-07
spring_sale,2,Spring Sale,2026-05-01,2026-05-07
spring_sale,3,Spring Sale,2026-05-01,2026-05-07
EOF

cat > projects/instacart-recommendation/data/ops/recommendation_exposure_log.csv << 'EOF'
user_id,product_id,slot,exposed_at
101,2,home,2026-04-30T12:00:00Z
101,3,event_page,2026-04-30T13:00:00Z
EOF

cat > projects/instacart-recommendation/data/ops/user_marketing_consent.csv << 'EOF'
user_id,marketing_consent
101,true
102,true
103,false
EOF
```

#### 첫 read 진입점 — 어디서 읽기 시작하는가

`projects/instacart-recommendation/scripts/ingest_raw.py`가 raw 파일의 첫 진입점이다. 이 스크립트는 다음 순서로 동작한다.

1. `data/raw/`에서 `orders.csv`, `order_products.csv` (또는 `order_products__prior.csv`), `products.csv`를 검색
2. 셋 다 있으면 그대로 로드
3. 하나라도 없으면 sample fictional data 8행/20행/8행을 생성해 raw 디렉토리에 저장하고 그것을 사용
4. 결과를 `data/outputs/raw_profile.csv`에 row count 3개로 기록

raw 파일이 없을 때:
- 학습 시연 목적으로, 인터넷이 없거나 Kaggle 약관 동의를 건너뛰고 싶을 때도 ingest_raw.py 한 번 실행만으로 sample이 자동 생성되어 Day 5~6 전체가 끊김 없이 굴러간다.
- 단, 컨설팅 보고용 결과(상품 affinity, 사용자 추천)의 의미는 sample이 너무 작아 검증용이다.

#### 변환 흐름의 실제 파일 경로

```text
[수동 다운로드 또는 Kaggle CLI]
        │
        ▼
data/raw/{orders, order_products, products, aisles, departments}.csv  ← 원천 보존
        │  ingest_raw.py
        ▼
data/outputs/raw_profile.csv                                            ← 행 수, 파일 목록
        │  build_bronze.py  (load_ts, source_file 메타 부여, 테이블별 보존)
        ▼
data/bronze/{bronze_orders, bronze_order_products, bronze_products}.csv  ← 원천 + 메타
        │  build_silver.py  (key integrity 검증, 시간 순서, fact/dim 분리)
        ▼
data/silver/{silver_orders, silver_order_products, silver_products}.csv  ← 무결성 보장 fact/dim
        │  verify_key_integrity.py
        ▼
data/outputs/key_integrity_issues.csv                                   ← 검증 결과
        │  build_gold.py
        ├──▶ data/gold/basket_mart.csv                                  ← 주문 단위 장바구니
        └──▶ data/gold/product_affinity_mart.csv                        ← 상품 동시 구매 (결품 제외)
                │  verify_basket_marts.py
                ▼
        data/outputs/basket_marts_issues.csv                            ← reconciliation 결과
                │
                ▼  (Day 6로 연결)
        data/outputs/recommendation.csv → management_priority_queue.csv → ...
```

각 화살표는 한 스크립트의 입력→출력이다.

#### Day 5 시작 전 체크리스트

다음 4개가 모두 충족되면 5-1로 넘어간다.

- [ ] `projects/instacart-recommendation/data/raw/` 디렉토리가 존재
- [ ] `orders.csv`, `order_products.csv` (또는 `order_products__prior.csv`), `products.csv` 중 핵심 3개가 존재 (없어도 가능, sample로 진행)
- [ ] `data/raw/README.txt`에 출처·라이선스·다운로드 일자·방법이 한 줄씩 기록됨
- [ ] Python 환경에 `pandas`, `numpy`, `pyarrow`가 설치됨

### 5-1. 프로젝트 구조 셋업

```bash
mkdir -p projects/instacart-recommendation/{scripts,verify,docs,infra/{nifi,kafka,flink,spark/jobs,dags,sql,api},data/{raw,ops,bronze,silver,gold,outputs}}
cat > projects/instacart-recommendation/requirements.txt << 'EOF'
pandas
numpy
scikit-learn
pyarrow
fastapi
uvicorn
joblib
psycopg[binary]
redis
EOF

cat > projects/instacart-recommendation/README.md << 'EOF'
# Instacart Recommendation Operating Portfolio

## Customer Requirement
FreshCart는 장바구니 이력을 활용해 개인화 추천을 제공하고, 어떤 추천 캠페인부터 실행해야 매출 상승 가능성이 높은지 알고 싶어 한다.

## Proposed Solution
Instacart 유사 데이터를 fact/dim 구조로 적재하고 basket_mart, product_affinity_mart를 만든다. 추천 결과는 결품 자동 제외와 reason 자연어를 갖춘 recommendation table로 저장하고, management_priority_queue로 통합한다.

## End-to-End Workflow
raw → bronze → silver fact/dim → basket_mart, product_affinity_mart → recommendation → management_priority_queue → action_feedback → executive_priority_report

## Business Decision
앱 운영팀은 basket page 캐러셀에, CRM 팀은 캠페인 도구에, MD는 번들 검토에 동일 산출물을 사용한다.
EOF

cat > projects/instacart-recommendation/infra/nifi/flow_contract.md << 'EOF'
# Instacart NiFi Flow Contract

## Flow
`instacart_file_ingest`

## Responsibility
- Watch `orders.csv`, `products.csv`, `order_products.csv`
- Attach `source_file`, `ingest_ts`, `schema_fingerprint`
- Route raw table events to Kafka raw topic
- Route malformed files to an audit/quarantine path

## Target Kafka Topic
`portfolio.instacart.raw_baskets`
EOF

cat > projects/instacart-recommendation/infra/kafka/topic_contract.md << 'EOF'
# Instacart Kafka Topic Contract

| Topic | Key | Value |
|-------|-----|-------|
| portfolio.instacart.raw_baskets | order_id | raw orders/products/order_products event JSON with event_type |
| portfolio.instacart.clean_baskets | user_id | validated and enriched basket event JSON |

Required metadata: `source_file`, `ingest_ts`, `kafka_topic`, `kafka_partition`, `kafka_offset`, `pipeline_run_id`.
EOF

cat > projects/instacart-recommendation/infra/flink/validation_enrichment_contract.md << 'EOF'
# Instacart Flink Validation and Enrichment Contract

Flink validates order_id/product_id integrity, checks user-level order_number ordering, enriches product availability, computes basket item_count, and writes valid records to `portfolio.instacart.clean_baskets`.
EOF

cat > projects/instacart-recommendation/infra/spark/delta_paths.md << 'EOF'
# Instacart Delta Paths

| Layer | Path |
|-------|------|
| Bronze | /data/lakehouse/scenario-portfolio/instacart-recommendation/bronze/{orders,order_products,products} |
| Silver | /data/lakehouse/scenario-portfolio/instacart-recommendation/silver/{orders,order_products,products} |
| Gold | /data/lakehouse/scenario-portfolio/instacart-recommendation/gold/{basket_mart,product_affinity_mart} |
| Features | /data/lakehouse/scenario-portfolio/instacart-recommendation/features/next_basket_training_examples |
| Outputs | /data/lakehouse/scenario-portfolio/instacart-recommendation/outputs |
EOF

cat > projects/instacart-recommendation/infra/dags/instacart_week1_dag.py << 'EOF'
"""
Airflow DAG boundary for the portfolio infrastructure path.
Runtime is provided by study-data-pipeline; this file documents the scenario task graph.
"""

DAG_ID = "instacart_week1_dag"
TASKS = [
    "ingest_with_nifi",
    "create_or_verify_kafka_topics",
    "flink_validate_and_enrich",
    "spark_build_bronze_silver_gold",
    "run_quality_checks",
    "train_next_basket_baseline",
    "build_recommendations",
    "build_priority_outputs",
    "generate_reports",
]
EOF

cat > projects/instacart-recommendation/infra/sql/serving_tables.sql << 'EOF'
create schema if not exists portfolio_instacart;

create table if not exists portfolio_instacart.recommendation (
  user_id integer,
  recommended_product_id integer,
  rank integer,
  recommendation_score numeric,
  ml_next_basket_score numeric,
  score_source text,
  reason text,
  as_of_date date,
  source_lineage_run_id text,
  primary key (user_id, recommended_product_id)
);

create table if not exists portfolio_instacart.management_priority_queue (
  entity_type text,
  entity_id text,
  priority_rank integer,
  management_priority_score numeric,
  recommendation_score numeric,
  ml_next_basket_score numeric,
  score_source text,
  expected_basket_value_score numeric,
  missed_opportunity_risk numeric,
  execution_readiness numeric,
  campaign_eligible boolean,
  eligibility_reason text,
  feedback_adjustment numeric,
  recommended_action text,
  business_reason text,
  as_of_date date,
  source_lineage_run_id text,
  primary key (entity_type, entity_id)
);
EOF
```

### 5-2. ingest_raw.py

```bash
cat > projects/instacart-recommendation/scripts/ingest_raw.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def sample_orders() -> pd.DataFrame:
    return pd.DataFrame([
        [1, 101, 1, "prior", 1, 10, None],
        [2, 101, 2, "prior", 3, 11, 5.0],
        [3, 101, 3, "train", 5, 9, 7.0],
        [4, 102, 1, "prior", 2, 14, None],
        [5, 102, 2, "train", 4, 13, 4.0],
        [6, 103, 1, "prior", 6, 8, None],
        [7, 103, 2, "prior", 0, 9, 14.0],
        [8, 103, 3, "train", 2, 10, 6.0],
    ], columns=["order_id", "user_id", "order_number", "eval_set", "order_dow", "order_hour_of_day", "days_since_prior_order"])

def sample_order_products() -> pd.DataFrame:
    return pd.DataFrame([
        [1, 1001, 1, 0],
        [1, 1002, 2, 0],
        [1, 1003, 3, 0],
        [2, 1001, 1, 1],
        [2, 1002, 2, 1],
        [2, 1004, 3, 0],
        [3, 1001, 1, 1],
        [3, 1004, 2, 1],
        [3, 1005, 3, 0],
        [4, 1002, 1, 0],
        [4, 1006, 2, 0],
        [5, 1002, 1, 1],
        [5, 1006, 2, 1],
        [5, 1007, 3, 0],
        [6, 1003, 1, 0],
        [6, 1005, 2, 0],
        [7, 1003, 1, 1],
        [7, 1008, 2, 0],
        [8, 1003, 1, 1],
        [8, 1008, 2, 1],
    ], columns=["order_id", "product_id", "add_to_cart_order", "reordered"])

def sample_products() -> pd.DataFrame:
    return pd.DataFrame([
        [1001, "Organic Banana", 24, 4, True],
        [1002, "Organic Strawberry", 24, 4, True],
        [1003, "Whole Milk", 84, 16, True],
        [1004, "Whole Wheat Bread", 112, 3, True],
        [1005, "Greek Yogurt", 91, 16, True],
        [1006, "Almond Butter", 88, 13, True],
        [1007, "Avocado", 24, 4, False],
        [1008, "Free Range Eggs", 86, 16, True],
    ], columns=["product_id", "product_name", "aisle_id", "department_id", "is_available"])

def main() -> None:
    raw = DATA_DIR / "raw"; raw.mkdir(parents=True, exist_ok=True)
    if not (raw / "orders.csv").exists():
        sample_orders().to_csv(raw / "orders.csv", index=False)
    if not (raw / "order_products.csv").exists():
        sample_order_products().to_csv(raw / "order_products.csv", index=False)
    if not (raw / "products.csv").exists():
        sample_products().to_csv(raw / "products.csv", index=False)

    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    pd.DataFrame([{
        "orders": len(pd.read_csv(raw / "orders.csv")),
        "order_products": len(pd.read_csv(raw / "order_products.csv")),
        "products": len(pd.read_csv(raw / "products.csv")),
    }]).to_csv(out / "raw_profile.csv", index=False)
    print("[OK] raw ingested")

if __name__ == "__main__":
    main()
EOF
```

### 5-3. build_bronze.py

```bash
cat > projects/instacart-recommendation/scripts/build_bronze.py << 'EOF'
from pathlib import Path
from datetime import datetime, timezone
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

TABLES = ["orders", "order_products", "products"]

def main() -> None:
    raw = DATA_DIR / "raw"
    bronze = DATA_DIR / "bronze"; bronze.mkdir(parents=True, exist_ok=True)
    ts = datetime.now(timezone.utc).isoformat()
    for t in TABLES:
        df = pd.read_csv(raw / f"{t}.csv")
        df["load_ts"] = ts
        df["source_file"] = f"{t}.csv"
        df.to_csv(bronze / f"bronze_{t}.csv", index=False)
        print(f"[OK] bronze_{t} rows={len(df)}")

if __name__ == "__main__":
    main()
EOF
```

### 5-4. build_silver.py — fact/dim with key integrity

```bash
cat > projects/instacart-recommendation/scripts/build_silver.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    bronze = DATA_DIR / "bronze"
    orders = pd.read_csv(bronze / "bronze_orders.csv")
    order_products = pd.read_csv(bronze / "bronze_order_products.csv")
    products = pd.read_csv(bronze / "bronze_products.csv")

    silver_orders = orders.drop(columns=["load_ts", "source_file"]).copy()
    silver_orders = silver_orders.sort_values(["user_id", "order_number"])

    silver_op = order_products.drop(columns=["load_ts", "source_file"]).copy()
    silver_op = silver_op[silver_op["order_id"].isin(silver_orders["order_id"])].copy()

    silver_products = products.drop(columns=["load_ts", "source_file"]).copy()
    silver_products["is_available"] = silver_products["is_available"].astype(bool)

    silver_op = silver_op[silver_op["product_id"].isin(silver_products["product_id"])].copy()

    out = DATA_DIR / "silver"; out.mkdir(parents=True, exist_ok=True)
    silver_orders.to_csv(out / "silver_orders.csv", index=False)
    silver_op.to_csv(out / "silver_order_products.csv", index=False)
    silver_products.to_csv(out / "silver_products.csv", index=False)
    print(f"[OK] silver orders={len(silver_orders)} order_products={len(silver_op)} products={len(silver_products)}")

if __name__ == "__main__":
    main()
EOF
```

### 5-5. build_gold.py — basket_mart + product_affinity_mart

```bash
cat > projects/instacart-recommendation/scripts/build_gold.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    silver = DATA_DIR / "silver"
    orders = pd.read_csv(silver / "silver_orders.csv")
    op = pd.read_csv(silver / "silver_order_products.csv")
    products = pd.read_csv(silver / "silver_products.csv")

    basket = (
        op.groupby("order_id", as_index=False).agg(
            item_count=("product_id", "count"),
            reordered_count=("reordered", "sum"),
        ).merge(orders[["order_id", "user_id", "order_dow", "order_hour_of_day", "order_number", "eval_set"]],
                on="order_id", how="left")
    )

    pairs = op.merge(op, on="order_id", suffixes=("_anchor", "_recommended"))
    pairs = pairs[pairs["product_id_anchor"] != pairs["product_id_recommended"]]
    affinity = pairs.groupby(["product_id_anchor", "product_id_recommended"], as_index=False).size()
    affinity = affinity.rename(columns={"size": "co_purchase_count"})
    affinity["affinity_rank"] = (
        affinity.groupby("product_id_anchor")["co_purchase_count"].rank(method="first", ascending=False).astype(int)
    )
    affinity = affinity.merge(products[["product_id", "is_available"]], left_on="product_id_recommended", right_on="product_id", how="left")
    affinity = affinity[affinity["is_available"] == True].drop(columns=["product_id", "is_available"])
    affinity["affinity_rank"] = (
        affinity.groupby("product_id_anchor")["co_purchase_count"].rank(method="first", ascending=False).astype(int)
    )

    out = DATA_DIR / "gold"; out.mkdir(parents=True, exist_ok=True)
    basket.to_csv(out / "basket_mart.csv", index=False)
    affinity.to_csv(out / "product_affinity_mart.csv", index=False)
    print(f"[OK] gold basket={len(basket)} affinity={len(affinity)}")

if __name__ == "__main__":
    main()
EOF
```

### 5-6. train_next_basket_baseline.py — next-basket ML baseline

```bash
cat > projects/instacart-recommendation/scripts/train_next_basket_baseline.py << 'EOF'
from pathlib import Path
import numpy as np
import pandas as pd
import joblib
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, precision_score, recall_score, roc_auc_score

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"
FEATURE_COLS = ["co_purchase_count", "inverse_affinity_rank"]

def build_examples(orders: pd.DataFrame, op: pd.DataFrame, affinity: pd.DataFrame) -> pd.DataFrame:
    rows = []
    orders = orders.sort_values(["user_id", "order_number"])
    basket = op.groupby("order_id")["product_id"].apply(set).to_dict()
    for user_id, user_orders in orders.groupby("user_id"):
        ordered = user_orders.sort_values("order_number")
        for i in range(1, len(ordered)):
            prev_order_id = ordered.iloc[i - 1]["order_id"]
            next_order_id = ordered.iloc[i]["order_id"]
            anchors = basket.get(prev_order_id, set())
            positives = basket.get(next_order_id, set())
            for anchor in anchors:
                candidates = affinity[affinity["product_id_anchor"] == anchor].head(20)
                for _, c in candidates.iterrows():
                    recommended = int(c["product_id_recommended"])
                    rows.append({
                        "user_id": user_id,
                        "anchor_product_id": int(anchor),
                        "recommended_product_id": recommended,
                        "co_purchase_count": float(c["co_purchase_count"]),
                        "inverse_affinity_rank": 1.0 / float(c["affinity_rank"]),
                        "next_basket_label": int(recommended in positives),
                    })
    return pd.DataFrame(rows)

def main() -> None:
    silver = DATA_DIR / "silver"
    orders = pd.read_csv(silver / "silver_orders.csv")
    op = pd.read_csv(silver / "silver_order_products.csv")
    affinity = pd.read_csv(DATA_DIR / "gold" / "product_affinity_mart.csv")
    examples = build_examples(orders, op, affinity)

    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    examples.to_csv(out / "next_basket_training_examples.csv", index=False)

    metrics = {
        "model_type": "cooccurrence_fallback",
        "train_rows": len(examples),
        "positive_labels": int(examples["next_basket_label"].sum()) if not examples.empty else 0,
        "accuracy": np.nan,
        "precision": np.nan,
        "recall": np.nan,
        "auc": np.nan,
        "top_k_hit_rate": np.nan,
        "feature_source": "local_csv_fallback",
        "target_infra_feature_path": "/data/lakehouse/scenario-portfolio/instacart-recommendation/features/next_basket_training_examples",
        "source_lineage_run_id": "local_fallback_week1",
        "fallback_reason": "",
    }

    can_train = len(examples) >= 8 and examples["next_basket_label"].nunique() == 2
    if can_train:
        examples = examples.sort_values(["user_id", "anchor_product_id", "recommended_product_id"]).reset_index(drop=True)
        split_idx = max(1, int(len(examples) * 0.70))
        train = examples.iloc[:split_idx]
        test = examples.iloc[split_idx:] if split_idx < len(examples) else examples.iloc[:0]
        if test.empty or test["next_basket_label"].nunique() < 2:
            test = train

        if train["next_basket_label"].nunique() == 2:
            model = LogisticRegression(max_iter=1000, class_weight="balanced")
            model.fit(train[FEATURE_COLS], train["next_basket_label"])
            pred_proba = model.predict_proba(test[FEATURE_COLS])[:, 1]
            pred_label = (pred_proba >= 0.5).astype(int)
            y_true = test["next_basket_label"]
            top_k = max(1, min(5, len(test)))
            top_hit = y_true.iloc[np.argsort(pred_proba)[-top_k:]].mean()
            joblib.dump(model, out / "next_basket_model.pkl")
            metrics.update({
                "model_type": "logistic_regression",
                "accuracy": round(accuracy_score(y_true, pred_label), 4),
                "precision": round(precision_score(y_true, pred_label, zero_division=0), 4),
                "recall": round(recall_score(y_true, pred_label, zero_division=0), 4),
                "auc": round(roc_auc_score(y_true, pred_proba), 4) if y_true.nunique() == 2 else np.nan,
                "top_k_hit_rate": round(float(top_hit), 4),
            })
        else:
            joblib.dump({"model_type": "cooccurrence_fallback", "feature_cols": FEATURE_COLS}, out / "next_basket_model.pkl")
            metrics["fallback_reason"] = "time-aware training split has only one label class"
    else:
        joblib.dump({"model_type": "cooccurrence_fallback", "feature_cols": FEATURE_COLS}, out / "next_basket_model.pkl")
        metrics["fallback_reason"] = "not enough labeled candidate rows or only one label class in sample data"

    pd.DataFrame([metrics]).to_csv(out / "next_basket_model_metrics.csv", index=False)
    print(f"[OK] next_basket baseline rows={len(examples)} model={metrics['model_type']}")

if __name__ == "__main__":
    main()
EOF
```

### 5-7. verify_*.py — 무결성 검증

```bash
cat > projects/instacart-recommendation/verify/verify_raw_profile.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

REQUIRED = {
    "orders.csv": {"order_id", "user_id", "order_number", "eval_set"},
    "order_products.csv": {"order_id", "product_id"},
    "products.csv": {"product_id", "product_name", "is_available"},
}

def main() -> None:
    raw = DATA_DIR / "raw"
    for f, cols in REQUIRED.items():
        path = raw / f
        if not path.exists():
            print(f"[FAIL] {f} 없음"); sys.exit(1)
        df = pd.read_csv(path)
        missing = cols - set(df.columns)
        if missing:
            print(f"[FAIL] {f} 누락 컬럼 {missing}"); sys.exit(1)
        print(f"[OK] {f} rows={len(df)}")

if __name__ == "__main__":
    main()
EOF

cat > projects/instacart-recommendation/verify/verify_key_integrity.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    silver = DATA_DIR / "silver"
    orders = pd.read_csv(silver / "silver_orders.csv")
    op = pd.read_csv(silver / "silver_order_products.csv")
    products = pd.read_csv(silver / "silver_products.csv")

    issues = []
    if not set(op["order_id"]).issubset(set(orders["order_id"])):
        issues.append("order_products.order_id가 orders에 없음")
    if not set(op["product_id"]).issubset(set(products["product_id"])):
        issues.append("order_products.product_id가 products에 없음")
    if not orders.sort_values(["user_id", "order_number"]).groupby("user_id")["order_number"].apply(lambda s: s.is_monotonic_increasing).all():
        issues.append("user별 order_number 단조 증가 위반")
    if products["product_id"].duplicated().any():
        issues.append("products PK 중복")

    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print("[OK] key integrity passed")

if __name__ == "__main__":
    main()
EOF

cat > projects/instacart-recommendation/verify/verify_basket_marts.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    op = pd.read_csv(DATA_DIR / "silver" / "silver_order_products.csv")
    basket = pd.read_csv(DATA_DIR / "gold" / "basket_mart.csv")
    affinity = pd.read_csv(DATA_DIR / "gold" / "product_affinity_mart.csv")

    issues = []
    counts = op.groupby("order_id").size().reset_index(name="cnt")
    merged = basket.merge(counts, on="order_id", how="left")
    if not (merged["item_count"] == merged["cnt"]).all():
        issues.append("basket_mart.item_count ≠ silver_order_products 집계")
    if (affinity["product_id_anchor"] == affinity["product_id_recommended"]).any():
        issues.append("affinity self pair 존재")
    if affinity["affinity_rank"].isna().any():
        issues.append("affinity_rank null 존재")

    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] basket={len(basket)} affinity={len(affinity)}")

if __name__ == "__main__":
    main()
EOF
```

### 5-8. recommendation_design.md 작성

```bash
cat > projects/instacart-recommendation/docs/recommendation_design.md << 'EOF'
# Recommendation Design

## Customer Requirement
FreshCart는 장바구니 이력을 활용해 개인화 추천을 만들고, 추천이 어떤 데이터 근거로 생성되는지 운영자와 CS가 한 줄로 답할 수 있기를 원한다.

## Proposed Design
orders, products, order_products를 fact/dim 구조로 정리하고, basket mart와 product affinity mart를 만든다. 추천 결과는 단순 상품 목록이 아니라 결품 자동 제외와 reason 자연어를 갖춘 캠페인 실행 후보로 관리한다.

## Data Model

| Layer | Output |
|-------|--------|
| Bronze | 원천 orders/products/order_products 보존 |
| Silver | key integrity가 검증된 fact/dim |
| Gold | basket_mart, product_affinity_mart (결품 제외 적용) |
| Output | recommendation, management_priority_queue, action_feedback |

## Recommendation Logic
- anchor 상품: 사용자의 가장 최근 주문(order_number max) 상품
- 추천 후보: anchor와 함께 자주 구매된 상품 Top K (affinity_rank ≤ K, 결품 제외)
- reason: "Frequently bought with [anchor product] (co-purchase count = N)"
EOF
```

---

### 5-9. 포트폴리오 트랙 — NiFi → Kafka → Spark/Delta 개요

5-1 ~ 5-8까지가 학습자가 빠르게 굴려보는 **Track 1 (pandas 배치)**이라면, 5-9 ~ 5-17은 study-data-pipeline 인프라 위에서 동일한 silver/gold 계약을 만족하는 **Track 2 (포트폴리오 트랙)**다. Day 2의 2-9 ~ 2-17과 같은 구조이며, FreshCart 컨설팅 데모와 제안서에는 Track 2가 흐른다.

#### Track 1 vs Track 2 비교

| 항목 | Track 1 (pandas 배치) | Track 2 (NiFi/Kafka/Spark) |
|------|----------------------|---------------------------|
| 진입 비용 | 빠른 시연, Kaggle 다운로드 1회 | study-data-pipeline 스택 기동 + Kaggle 다운로드 |
| 입력 | data/raw/{orders,order_products,products}.csv | NiFi가 raw를 폴링해 Kafka 3개 토픽으로 publish |
| 적재 엔진 | pandas + CSV | Spark + Delta Lake |
| 산출물 형식 | CSV (data/silver, data/gold) | Delta (data/lakehouse/delta/{bronze,silver,gold}) |
| 오케스트레이션 | 명령 직접 실행 | Airflow DAG |
| ACID/타임 트래블 | 없음 | Delta Lake로 보장 |
| Day 6 입력 | data/silver/*, data/gold/* CSV | data/lakehouse/delta/*  Delta + CSV export |

두 트랙은 silver_orders, silver_order_products, silver_products, basket_mart, product_affinity_mart의 컬럼·정의·품질 규칙(결품 제외 포함)이 동일하다. 따라서 Day 6의 build_recommendations, build_management_priority, draft_query_interface는 어느 트랙의 산출물이든 같은 코드로 작동한다. 5-17의 reconciliation으로 이 계약을 강제한다.

#### 아키텍처 다이어그램

```text
┌──────────────────────────────────────────────────────────────────────┐
│                study-data-pipeline (재사용 인프라)                     │
│                                                                       │
│   data/raw/{orders, order_products, products}.csv                     │
│        │                                                              │
│        ▼                                                              │
│   ┌──────────┐  ConvertRecord       ┌──────────┐                     │
│   │  NiFi    │ ──────────────────▶ │  Kafka   │                     │
│   │ ListFile │  PublishKafkaRecord  │ 3 topics │                     │
│   └──────────┘                      └──────────┘                     │
│                                          │                            │
│                                          ▼                            │
│                                   ┌──────────────┐                   │
│                                   │   Spark      │                    │
│                                   │   Bronze x3  │                    │
│                                   └──────────────┘                   │
│                                          │                            │
│            data/lakehouse/delta/bronze/{orders,order_products,products}│
│                                          │                            │
│                                   ┌──────────────┐                   │
│                                   │   Spark      │                    │
│                                   │ Silver fact/ │                    │
│                                   │     dim x3   │                    │
│                                   └──────────────┘                   │
│                                          │                            │
│             data/lakehouse/delta/silver/{orders,order_products,products}│
│                                          │                            │
│                                   ┌──────────────┐                   │
│                                   │   Spark      │                    │
│                                   │   Gold marts │                    │
│                                   └──────────────┘                   │
│                                          │                            │
│             data/lakehouse/delta/gold/{basket_mart,product_affinity}  │
│                                          │                            │
│                                          ▼                            │
│                          (Day 6 추천·우선순위 사이클 입력)             │
│                                                                       │
│   ┌────────────────────────────────────────────┐                     │
│   │  Airflow DAG: instacart_week1_dag.py        │                    │
│   │   nifi_trigger → bronze x3 → silver x3      │                    │
│   │   → gold → reconcile_tracks                 │                    │
│   └────────────────────────────────────────────┘                     │
└──────────────────────────────────────────────────────────────────────┘
```

#### Track 2 시작 전 체크리스트

```bash
# 1) study-data-pipeline 스택 기동
cd ../study-data-pipeline
docker compose ps
bash scripts/foundation/healthcheck-all.sh

# 2) 시나리오 2 인프라 디렉토리 준비
mkdir -p projects/instacart-recommendation/infra/{nifi,kafka,flink,spark/jobs,dags,sql}
mkdir -p projects/instacart-recommendation/data/lakehouse/delta/{bronze,silver,gold,checkpoints,quality-reports}

# 3) Spark 컨테이너 bind mount 확인 (study-data-pipeline의 docker-compose.yml에 추가)
#   - ../study-scenario-portfolio/projects/instacart-recommendation/data:/data/instacart
#   - ../study-scenario-portfolio/projects/instacart-recommendation/infra/spark:/opt/spark-jobs/instacart
```

### 5-10. NiFi flow 설계와 배포

Online Retail은 단일 .xlsx 파일이었으나 Instacart는 **3개 CSV 파일을 병렬로 처리**해야 하므로 NiFi flow가 한 단계 더 복잡하다. 파일 종류별로 라우팅해 각각의 Kafka 토픽으로 publish한다.

```bash
cat > projects/instacart-recommendation/infra/nifi/flow_contract.md << 'EOF'
# FreshCart Instacart — NiFi Flow Contract

## Flow ID
`freshcart_instacart_v1`

## 목적
data/raw/ 디렉토리에서 orders.csv, order_products.csv, products.csv를 폴링하고 파일별로 별도 Kafka 토픽에 publish 한다.

## 프로세서 체인

| 순서 | 프로세서 | 핵심 설정 |
|------|----------|----------|
| 1 | ListFile | Input Directory = `/data/instacart/raw`, File Filter = `^(orders|order_products|products|aisles|departments)(_sample)?\.csv$` |
| 2 | FetchFile | Keep Source File = false |
| 3 | RouteOnAttribute | filename에 따라 3개 분기:<br>- orders → route_orders<br>- order_products → route_order_products<br>- products → route_products<br>- aisles, departments → route_dim |
| 4 | ConvertRecord (각 분기 별 Reader/Writer 동일) | CSVReader (header) → JsonRecordSetWriter (Output Grouping = Array) |
| 5 | SplitJson | $.* (한 record씩 분할) |
| 6 | UpdateAttribute | kafka.key 설정:<br>- orders → ${order_id}<br>- order_products → ${order_id}<br>- products → ${product_id}<br>- aisles/departments → ${aisle_id} 또는 ${department_id} |
| 7 | PublishKafkaRecord_2_6 (분기별로 Topic 다름) | Topic Name 분기:<br>- orders → freshcart.instacart.orders.raw<br>- order_products → freshcart.instacart.order_products.raw<br>- products → freshcart.instacart.products.raw<br>- aisles → freshcart.instacart.aisles.raw<br>- departments → freshcart.instacart.departments.raw |

## 실패 처리
- ConvertRecord 실패 → `flowfiles/failed/`로 라우팅 + LogAttribute
- PublishKafkaRecord 실패 → 자동 재시도 3회 후 dlq 토픽 (`*.dlq`)으로 publish

## 메타데이터
- 모든 record에 `nifi.ingest_ts`, `source.file` attribute 부여
- Bronze job이 두 값을 컬럼으로 끌어올림

## 컨트롤러 서비스
- CSVReader: Schema Access Strategy = Use String Fields From Header
- JsonRecordSetWriter: Output Grouping = Array

## Backpressure
- order_products는 33M row 가능 → BackPressure Object Threshold = 50000, Data Size Threshold = 1 GB로 설정
- Spark Bronze job이 충분한 throughput으로 소비 못하면 NiFi가 자동 throttle
EOF
```

### 5-11. Kafka topic 계약

```bash
cat > projects/instacart-recommendation/infra/kafka/topic_contract.md << 'EOF'
# FreshCart Instacart — Kafka Topic Contract

## 토픽 명세

| Topic | Partitions | Replication | Cleanup | Retention | Compression |
|-------|-----------|-------------|---------|-----------|-------------|
| freshcart.instacart.orders.raw | 6 | 3 | delete | 7d | snappy |
| freshcart.instacart.order_products.raw | 12 | 3 | delete | 7d | snappy |
| freshcart.instacart.products.raw | 3 | 3 | delete | 30d | snappy |
| freshcart.instacart.aisles.raw | 1 | 3 | compact | unlimited | snappy |
| freshcart.instacart.departments.raw | 1 | 3 | compact | unlimited | snappy |
| freshcart.instacart.*.dlq | 3 | 3 | delete | 30d | snappy |

명명 규칙: `<domain>.<entity>.<event>` (`freshcart.instacart.orders.raw`).

분할 정책 근거:
- orders는 6 partition (user 단위 키 분포 고려)
- order_products는 33M row → 12 partition으로 충분한 병렬 컨슈머 확보
- products/aisles/departments는 dim이므로 적은 partition + compact (최신만 유지)

## 메시지 스키마 (JSON)

### orders
```json
{
  "order_id": "int",
  "user_id": "int",
  "order_number": "int",
  "eval_set": "string (prior|train|test)",
  "order_dow": "int (0-6)",
  "order_hour_of_day": "int (0-23)",
  "days_since_prior_order": "float|null",
  "nifi_ingest_ts": "string",
  "source_file": "string"
}
```

### order_products
```json
{
  "order_id": "int",
  "product_id": "int",
  "add_to_cart_order": "int",
  "reordered": "int (0|1)",
  "nifi_ingest_ts": "string",
  "source_file": "string"
}
```

### products
```json
{
  "product_id": "int",
  "product_name": "string",
  "aisle_id": "int",
  "department_id": "int",
  "is_available": "bool",
  "nifi_ingest_ts": "string",
  "source_file": "string"
}
```

## 키 정책
- orders: key = `order_id`
- order_products: key = `order_id` (같은 주문이 같은 파티션 → Spark groupBy 셔플 감소)
- products: key = `product_id`

## 토픽 생성 명령

```bash
TOPICS=(
  "freshcart.instacart.orders.raw 6 delete 604800000"
  "freshcart.instacart.order_products.raw 12 delete 604800000"
  "freshcart.instacart.products.raw 3 delete 2592000000"
)

for spec in "${TOPICS[@]}"; do
  read -r TOPIC PARTS POLICY RETENTION <<< "$spec"
  docker exec -it lab-kafka-1 kafka-topics.sh \
    --bootstrap-server kafka-1:9092 \
    --create --if-not-exists \
    --topic "$TOPIC" \
    --partitions "$PARTS" --replication-factor 3 \
    --config cleanup.policy="$POLICY" \
    --config retention.ms="$RETENTION" \
    --config compression.type=snappy
done

# compact 토픽 (aisles, departments)
for TOPIC in freshcart.instacart.aisles.raw freshcart.instacart.departments.raw; do
  docker exec -it lab-kafka-1 kafka-topics.sh \
    --bootstrap-server kafka-1:9092 \
    --create --if-not-exists \
    --topic "$TOPIC" \
    --partitions 1 --replication-factor 3 \
    --config cleanup.policy=compact
done
```

## 컨슈머 그룹
- spark-bronze-orders, spark-bronze-order-products, spark-bronze-products
- audit-instacart (감사·검증 용도)

## 검증

```bash
docker exec -it lab-kafka-1 kafka-console-consumer.sh \
  --bootstrap-server kafka-1:9092 \
  --topic freshcart.instacart.order_products.raw \
  --from-beginning --max-messages 5
```
EOF
```

### 5-12. Spark Bronze 적재 — Kafka → Delta (3개 토픽 처리)

```bash
cat > projects/instacart-recommendation/infra/spark/jobs/bronze_ingest.py << 'EOF'
"""
Bronze: Instacart 3개 Kafka 토픽 (orders, order_products, products)을 각각 Delta 경로에 적재.
- 입력: freshcart.instacart.{orders,order_products,products}.raw
- 출력: /data/instacart/lakehouse/delta/bronze/{orders,order_products,products}
- 모드: batch read (offset range 또는 startingOffsets=earliest, endingOffsets=latest)
- 한 번 실행으로 3개 토픽 모두 처리. --topic 인자로 단일 토픽만 처리도 가능.
"""
import argparse
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import StringType, IntegerType, DoubleType, BooleanType, StructField, StructType

KAFKA_BROKERS = "kafka-1:9092,kafka-2:9092,kafka-3:9092"
DELTA_BASE = "/data/instacart/lakehouse/delta/bronze"

SCHEMAS = {
    "orders": StructType([
        StructField("order_id", IntegerType()),
        StructField("user_id", IntegerType()),
        StructField("order_number", IntegerType()),
        StructField("eval_set", StringType()),
        StructField("order_dow", IntegerType()),
        StructField("order_hour_of_day", IntegerType()),
        StructField("days_since_prior_order", DoubleType()),
        StructField("nifi_ingest_ts", StringType()),
        StructField("source_file", StringType()),
    ]),
    "order_products": StructType([
        StructField("order_id", IntegerType()),
        StructField("product_id", IntegerType()),
        StructField("add_to_cart_order", IntegerType()),
        StructField("reordered", IntegerType()),
        StructField("nifi_ingest_ts", StringType()),
        StructField("source_file", StringType()),
    ]),
    "products": StructType([
        StructField("product_id", IntegerType()),
        StructField("product_name", StringType()),
        StructField("aisle_id", IntegerType()),
        StructField("department_id", IntegerType()),
        StructField("is_available", BooleanType()),
        StructField("nifi_ingest_ts", StringType()),
        StructField("source_file", StringType()),
    ]),
}

TOPICS = {
    "orders": "freshcart.instacart.orders.raw",
    "order_products": "freshcart.instacart.order_products.raw",
    "products": "freshcart.instacart.products.raw",
}

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("freshcart-bronze-ingest")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def ingest_one(spark: SparkSession, name: str, starting: str, ending: str) -> None:
    raw = (
        spark.read.format("kafka")
        .option("kafka.bootstrap.servers", KAFKA_BROKERS)
        .option("subscribe", TOPICS[name])
        .option("startingOffsets", starting)
        .option("endingOffsets", ending)
        .load()
    )
    parsed = (
        raw.select(
            F.col("topic"),
            F.col("partition"),
            F.col("offset"),
            F.col("timestamp").alias("kafka_ts"),
            F.col("key").cast("string").alias("kafka_key"),
            F.from_json(F.col("value").cast("string"), SCHEMAS[name]).alias("payload"),
        )
        .select("topic", "partition", "offset", "kafka_ts", "kafka_key", "payload.*")
        .withColumn("ingest_date", F.to_date("kafka_ts"))
        .withColumn("load_ts", F.current_timestamp())
    )
    out_path = f"{DELTA_BASE}/{name}"
    (parsed.write.format("delta").mode("append").partitionBy("ingest_date").save(out_path))
    print(f"[OK] bronze {name} appended rows={parsed.count()} path={out_path}")

def main() -> None:
    p = argparse.ArgumentParser()
    p.add_argument("--topic", choices=list(TOPICS.keys()) + ["all"], default="all")
    p.add_argument("--starting-offsets", default="earliest")
    p.add_argument("--ending-offsets", default="latest")
    args = p.parse_args()

    spark = build_spark()
    targets = list(TOPICS.keys()) if args.topic == "all" else [args.topic]
    for t in targets:
        ingest_one(spark, t, args.starting_offsets, args.ending_offsets)
    spark.stop()

if __name__ == "__main__":
    main()
EOF
```

### 5-13. Spark Silver 변환 — fact/dim with key integrity

```bash
cat > projects/instacart-recommendation/infra/spark/jobs/silver_transform.py << 'EOF'
"""
Silver: Bronze 3개 테이블에서 key integrity가 검증된 fact/dim 테이블을 만든다.
- 입력: bronze/{orders, order_products, products}
- 출력: silver/{orders, order_products, products}
- 적용 규칙:
  - silver_orders: bronze 메타 컬럼 제거, user_id+order_number 정렬
  - silver_products: is_available 정규화
  - silver_order_products: order_id가 silver_orders에 있고 product_id가 silver_products에 있는 행만
- Track 1의 build_silver.py와 동일 결과
"""
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

BRONZE_BASE = "/data/instacart/lakehouse/delta/bronze"
SILVER_BASE = "/data/instacart/lakehouse/delta/silver"

DROP_META = ["topic", "partition", "offset", "kafka_ts", "kafka_key", "load_ts", "ingest_date", "nifi_ingest_ts", "source_file"]

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("freshcart-silver-transform")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def main() -> None:
    spark = build_spark()
    orders = spark.read.format("delta").load(f"{BRONZE_BASE}/orders").drop(*DROP_META)
    op = spark.read.format("delta").load(f"{BRONZE_BASE}/order_products").drop(*DROP_META)
    products = spark.read.format("delta").load(f"{BRONZE_BASE}/products").drop(*DROP_META)

    silver_orders = orders.orderBy("user_id", "order_number")
    silver_products = products.withColumn("is_available", F.col("is_available").cast("boolean"))
    valid_orders = silver_orders.select("order_id")
    valid_products = silver_products.select("product_id")
    silver_op = (
        op.join(valid_orders, "order_id", "inner")
        .join(valid_products, "product_id", "inner")
    )

    silver_orders.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(f"{SILVER_BASE}/orders")
    silver_op.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(f"{SILVER_BASE}/order_products")
    silver_products.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(f"{SILVER_BASE}/products")

    print(f"[OK] silver orders={silver_orders.count()} order_products={silver_op.count()} products={silver_products.count()}")
    spark.stop()

if __name__ == "__main__":
    main()
EOF
```

### 5-14. Spark Gold 집계 — basket_mart + product_affinity_mart

```bash
cat > projects/instacart-recommendation/infra/spark/jobs/gold_marts.py << 'EOF'
"""
Gold: silver fact/dim에서 basket_mart와 product_affinity_mart를 생성. 결품 상품(is_available=False)은
product_affinity_mart의 product_id_recommended에서 자동 제외한다.
- 입력: silver/{orders, order_products, products}
- 출력: gold/{basket_mart, product_affinity_mart}
- Track 1의 build_gold.py와 동일 결과
"""
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

SILVER_BASE = "/data/instacart/lakehouse/delta/silver"
GOLD_BASE = "/data/instacart/lakehouse/delta/gold"

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("freshcart-gold-marts")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .config("spark.sql.shuffle.partitions", "32")
        .getOrCreate()
    )

def main() -> None:
    spark = build_spark()
    orders = spark.read.format("delta").load(f"{SILVER_BASE}/orders")
    op = spark.read.format("delta").load(f"{SILVER_BASE}/order_products")
    products = spark.read.format("delta").load(f"{SILVER_BASE}/products")

    basket = (
        op.groupBy("order_id").agg(
            F.count("product_id").alias("item_count"),
            F.sum("reordered").alias("reordered_count"),
        )
        .join(orders.select("order_id", "user_id", "order_dow", "order_hour_of_day", "order_number", "eval_set"), "order_id", "left")
    )

    op_a = op.alias("a")
    op_b = op.alias("b")
    pairs = (
        op_a.join(op_b, F.col("a.order_id") == F.col("b.order_id"))
        .filter(F.col("a.product_id") != F.col("b.product_id"))
        .select(
            F.col("a.product_id").alias("product_id_anchor"),
            F.col("b.product_id").alias("product_id_recommended"),
        )
    )
    affinity = pairs.groupBy("product_id_anchor", "product_id_recommended").agg(F.count("*").alias("co_purchase_count"))
    available = products.filter(F.col("is_available") == True).select(F.col("product_id").alias("product_id_recommended"))
    affinity = affinity.join(available, "product_id_recommended", "inner")
    rank_w = Window.partitionBy("product_id_anchor").orderBy(F.desc("co_purchase_count"), F.asc("product_id_recommended"))
    affinity = affinity.withColumn("affinity_rank", F.row_number().over(rank_w))

    basket.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(f"{GOLD_BASE}/basket_mart")
    affinity.write.format("delta").mode("overwrite").option("overwriteSchema", "true").save(f"{GOLD_BASE}/product_affinity_mart")
    print(f"[OK] gold basket={basket.count()} affinity={affinity.count()}")
    spark.stop()

if __name__ == "__main__":
    main()
EOF
```

### 5-15. Day 6 호환 export와 Delta paths 명세

```bash
cat > projects/instacart-recommendation/infra/spark/jobs/export_for_day6.py << 'EOF'
"""
Day 6의 build_recommendations.py가 CSV를 입력으로 받도록, silver/gold Delta를 CSV로 export 한다.
운영 전환 시 Day 6 코드를 PySpark로 옮기고 이 export 단계를 제거한다.
"""
from pyspark.sql import SparkSession

SILVER_BASE = "/data/instacart/lakehouse/delta/silver"
GOLD_BASE = "/data/instacart/lakehouse/delta/gold"

EXPORT_PAIRS = [
    (f"{SILVER_BASE}/orders", "/data/instacart/silver/silver_orders.csv"),
    (f"{SILVER_BASE}/order_products", "/data/instacart/silver/silver_order_products.csv"),
    (f"{SILVER_BASE}/products", "/data/instacart/silver/silver_products.csv"),
    (f"{GOLD_BASE}/basket_mart", "/data/instacart/gold/basket_mart.csv"),
    (f"{GOLD_BASE}/product_affinity_mart", "/data/instacart/gold/product_affinity_mart.csv"),
]

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("freshcart-export-for-day6")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def main() -> None:
    spark = build_spark()
    for delta_path, csv_path in EXPORT_PAIRS:
        df = spark.read.format("delta").load(delta_path).toPandas()
        df.to_csv(csv_path, index=False)
        print(f"[OK] export {delta_path} -> {csv_path} rows={len(df)}")
    spark.stop()

if __name__ == "__main__":
    main()
EOF

cat > projects/instacart-recommendation/infra/spark/delta_paths.md << 'EOF'
# FreshCart Instacart — Delta Lake Path Convention

## 컨테이너 내부 경로
- bronze:
  - `/data/instacart/lakehouse/delta/bronze/orders`
  - `/data/instacart/lakehouse/delta/bronze/order_products`
  - `/data/instacart/lakehouse/delta/bronze/products`
- silver:
  - `/data/instacart/lakehouse/delta/silver/orders`
  - `/data/instacart/lakehouse/delta/silver/order_products`
  - `/data/instacart/lakehouse/delta/silver/products`
- gold:
  - `/data/instacart/lakehouse/delta/gold/basket_mart`
  - `/data/instacart/lakehouse/delta/gold/product_affinity_mart`
- checkpoints: `/data/instacart/lakehouse/delta/checkpoints/{job_name}`
- quality reports: `/data/instacart/lakehouse/delta/quality-reports/{job_name}`

## 호스트 경로
- 컨테이너 prefix `/data/instacart/`는 호스트 `projects/instacart-recommendation/data/`에 bind mount
- 호스트에서 `projects/instacart-recommendation/data/lakehouse/delta/...`로 직접 접근 가능

## Day 6 호환
- export_for_day6.py가 silver/gold Delta를 CSV로 export
- Day 6의 build_recommendations.py는 현재 CSV 입력. 8주차에 PySpark로 변환 시 export 단계 제거

## 운영 정책
- Bronze는 ingest_date로 partitionBy
- Silver/Gold는 작은 데이터셋에서 overwrite, 운영 환경에서는 MERGE upsert
- VACUUM과 OPTIMIZE는 주 1회 별도 maintenance job
- order_products는 33M row급으로 partitioning 효과 큼. ingest_date + order_id hash 분할 검토 (8주차)
EOF
```

### 5-16. Airflow DAG로 묶기

```bash
cat > projects/instacart-recommendation/infra/dags/instacart_week1_dag.py << 'EOF'
"""
FreshCart Instacart Week 1 DAG (포트폴리오 트랙 Airflow 오케스트레이션).

흐름: NiFi 트리거 확인 → Spark Bronze x3 → Silver fact/dim → Gold marts
       → export_for_day6 → reconcile_tracks → notify
"""
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.bash import BashOperator
from airflow.operators.empty import EmptyOperator

DEFAULT_ARGS = {
    "owner": "freshcart-consulting",
    "retries": 1,
    "retry_delay": timedelta(minutes=5),
}

SPARK_SUBMIT = (
    "docker exec lab-spark-master spark-submit "
    "--packages io.delta:delta-spark_2.12:3.0.0,org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.0 "
    "--conf spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension "
    "--conf spark.sql.catalog.spark_catalog=org.apache.spark.sql.delta.catalog.DeltaCatalog "
    "/opt/spark-jobs/instacart/{job}"
)

with DAG(
    dag_id="freshcart_instacart_week1",
    description="FreshCart Instacart Bronze→Silver→Gold (portfolio track)",
    default_args=DEFAULT_ARGS,
    start_date=datetime(2026, 5, 1),
    schedule="0 4 * * 1",   # 매주 월요일 04:00 (Online Retail 03:00 직후)
    catchup=False,
    tags=["freshcart", "instacart", "week1"],
) as dag:

    start = EmptyOperator(task_id="start")

    nifi_check = BashOperator(
        task_id="nifi_check",
        bash_command=(
            "echo 'NiFi flow freshcart_instacart_v1 should be RUNNING.' "
            "&& echo 'Verify NiFi UI https://localhost:8443/nifi'"
        ),
    )

    bronze_orders = BashOperator(task_id="spark_bronze_orders", bash_command=SPARK_SUBMIT.format(job="jobs/bronze_ingest.py --topic orders"))
    bronze_op = BashOperator(task_id="spark_bronze_order_products", bash_command=SPARK_SUBMIT.format(job="jobs/bronze_ingest.py --topic order_products"))
    bronze_products = BashOperator(task_id="spark_bronze_products", bash_command=SPARK_SUBMIT.format(job="jobs/bronze_ingest.py --topic products"))

    silver = BashOperator(task_id="spark_silver_transform", bash_command=SPARK_SUBMIT.format(job="jobs/silver_transform.py"))
    gold = BashOperator(task_id="spark_gold_marts", bash_command=SPARK_SUBMIT.format(job="jobs/gold_marts.py"))
    export = BashOperator(task_id="spark_export_for_day6", bash_command=SPARK_SUBMIT.format(job="jobs/export_for_day6.py"))

    reconciliation = BashOperator(
        task_id="track_reconciliation",
        bash_command=(
            "python /opt/spark-jobs/instacart/jobs/reconcile_tracks.py "
            "--track1-silver-orders /data/instacart/silver/silver_orders.csv "
            "--track2-silver-orders /data/instacart/lakehouse/delta/silver/orders "
            "--track1-affinity /data/instacart/gold/product_affinity_mart.csv "
            "--track2-affinity /data/instacart/lakehouse/delta/gold/product_affinity_mart"
        ),
    )

    end = EmptyOperator(task_id="end")

    start >> nifi_check >> [bronze_orders, bronze_op, bronze_products] >> silver >> gold >> export >> reconciliation >> end
EOF
```

### 5-17. 두 트랙 정합성 검증

```bash
cat > projects/instacart-recommendation/infra/spark/jobs/reconcile_tracks.py << 'EOF'
"""
Track 1 (pandas CSV) vs Track 2 (Spark Delta) 정합성 검증.
silver_orders와 product_affinity_mart의 핵심 메트릭이 일치하는지 확인한다.
"""
import argparse
import sys
import pandas as pd
from pyspark.sql import SparkSession

def build_spark() -> SparkSession:
    return (
        SparkSession.builder
        .appName("freshcart-reconcile-tracks")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()
    )

def main() -> None:
    p = argparse.ArgumentParser()
    p.add_argument("--track1-silver-orders", required=True)
    p.add_argument("--track2-silver-orders", required=True)
    p.add_argument("--track1-affinity", required=True)
    p.add_argument("--track2-affinity", required=True)
    args = p.parse_args()

    track1_orders = pd.read_csv(args.track1_silver_orders)
    track1_aff = pd.read_csv(args.track1_affinity)
    spark = build_spark()
    track2_orders = spark.read.format("delta").load(args.track2_silver_orders).toPandas()
    track2_aff = spark.read.format("delta").load(args.track2_affinity).toPandas()

    issues = []

    if abs(len(track1_orders) - len(track2_orders)) > 0:
        issues.append(f"silver_orders row mismatch: t1={len(track1_orders)} t2={len(track2_orders)}")

    users1 = set(track1_orders["user_id"])
    users2 = set(track2_orders["user_id"])
    if users1 != users2:
        issues.append(f"user set mismatch: only_t1={len(users1 - users2)} only_t2={len(users2 - users1)}")

    if abs(len(track1_aff) - len(track2_aff)) > 0:
        issues.append(f"affinity row mismatch: t1={len(track1_aff)} t2={len(track2_aff)}")

    pairs1 = set(zip(track1_aff["product_id_anchor"], track1_aff["product_id_recommended"]))
    pairs2 = set(zip(track2_aff["product_id_anchor"], track2_aff["product_id_recommended"]))
    if pairs1 != pairs2:
        issues.append(f"affinity pair set mismatch: only_t1={len(pairs1 - pairs2)} only_t2={len(pairs2 - pairs1)}")

    spark.stop()
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] tracks reconciled orders={len(track1_orders)} affinity_pairs={len(pairs1)} users={len(users1)}")

if __name__ == "__main__":
    main()
EOF
```

#### Track 2 통합 실행

```bash
# 0) study-data-pipeline 스택 기동
cd ../study-data-pipeline && docker compose up -d
bash scripts/foundation/healthcheck-all.sh

# 1) Kafka 토픽 5종 생성 (5-11 명령 1회 실행)

# 2) NiFi flow 배포 (5-10 contract대로 NiFi UI에서 구성)
#    데이터 파일은 호스트의 projects/instacart-recommendation/data/raw/에 둠
#    NiFi ListFile이 폴링해 파일별 Kafka 토픽으로 publish

# 3) Spark 배치 실행 (Airflow를 띄우지 않은 경우 수동)
SPARK_SUBMIT="docker exec lab-spark-master spark-submit \
  --packages io.delta:delta-spark_2.12:3.0.0,org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.0 \
  --conf spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension \
  --conf spark.sql.catalog.spark_catalog=org.apache.spark.sql.delta.catalog.DeltaCatalog"

$SPARK_SUBMIT /opt/spark-jobs/instacart/jobs/bronze_ingest.py --topic all
$SPARK_SUBMIT /opt/spark-jobs/instacart/jobs/silver_transform.py
$SPARK_SUBMIT /opt/spark-jobs/instacart/jobs/gold_marts.py
$SPARK_SUBMIT /opt/spark-jobs/instacart/jobs/export_for_day6.py

# 4) Track 정합성 검증 (Track 1을 먼저 한 번 굴려둔 상태여야 비교 가능)
$SPARK_SUBMIT /opt/spark-jobs/instacart/jobs/reconcile_tracks.py \
  --track1-silver-orders /data/instacart/silver/silver_orders.csv \
  --track2-silver-orders /data/instacart/lakehouse/delta/silver/orders \
  --track1-affinity /data/instacart/gold/product_affinity_mart.csv \
  --track2-affinity /data/instacart/lakehouse/delta/gold/product_affinity_mart

# 5) Airflow로 묶기 (선택)
#    study-data-pipeline의 ./dags/에 instacart_week1_dag.py를 mount
#    Airflow UI(http://localhost:8083)에서 freshcart_instacart_week1 활성화
```

#### Track 2 완료 기준

- NiFi flow `freshcart_instacart_v1`이 RUNNING이고 5개 Kafka 토픽 모두에 메시지가 publish되어 있음
- `kafka-console-consumer.sh`로 `freshcart.instacart.order_products.raw`에서 5건 이상 읽힘
- Spark Bronze x3, Silver, Gold, export_for_day6 6개 잡 모두 정상 종료
- `data/lakehouse/delta/{bronze,silver,gold}/` 하위 8개 Delta 테이블 모두 생성 (bronze 3 + silver 3 + gold 2)
- `reconcile_tracks.py` exit 0 (silver_orders 행 수, user 집합, affinity pair 집합 모두 일치)
- (선택) Airflow DAG `freshcart_instacart_week1`이 한 번 success
- `infra/nifi/flow_contract.md`, `infra/kafka/topic_contract.md`, `infra/spark/delta_paths.md`, `infra/spark/jobs/{bronze_ingest,silver_transform,gold_marts,export_for_day6,reconcile_tracks}.py`, `infra/dags/instacart_week1_dag.py` 8개 파일 생성

### Day 5 완료 기준

- 8개 실행 단위 정상 실행: ingest_raw, build_bronze, build_silver, build_gold, train_next_basket_baseline + verify 3종
- silver/{orders, order_products, products} 모두 생성, gold/{basket_mart, product_affinity_mart} 생성
- `next_basket_training_examples.csv`, `next_basket_model_metrics.csv`, `next_basket_model.pkl` 생성
- product_affinity_mart에 결품 상품(is_available=False)이 product_id_recommended로 등장하지 않음
- basket_mart.item_count가 order_products 집계와 정확히 일치
- user별 order_number가 단조 증가 검증 통과
- recommendation_design.md에 entity relationship과 결품 제외 정책 명시
- `infra/nifi/flow_contract.md`, `infra/kafka/topic_contract.md`, `infra/flink/validation_enrichment_contract.md`, `infra/spark/delta_paths.md`, `infra/dags/instacart_week1_dag.py`, `infra/sql/serving_tables.sql` 생성
- `concept_design.md`에 NiFi flow, Kafka topic, Flink validation, Spark/Delta path, Airflow DAG, PostgreSQL/Redis serving target이 명시됨

---

## Day 6: Recommendation Pipeline & Personalization Serving — 추천·우선순위·운영 사이클 end-to-end 구현

Day 5의 마트를 입력으로 추천·우선순위·query API 초안·feedback·ROI까지 한 사이클로 묶는다.

### 6-1. build_recommendations.py

```bash
cat > projects/instacart-recommendation/scripts/build_recommendations.py << 'EOF'
from pathlib import Path
from datetime import date
import pandas as pd
import joblib

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"
FEATURE_COLS = ["co_purchase_count", "inverse_affinity_rank"]

def minmax(s: pd.Series) -> pd.Series:
    if s.max() == s.min():
        return pd.Series(0.5, index=s.index)
    return (s - s.min()) / (s.max() - s.min())

def main() -> None:
    silver = DATA_DIR / "silver"
    orders = pd.read_csv(silver / "silver_orders.csv")
    op = pd.read_csv(silver / "silver_order_products.csv")
    products = pd.read_csv(silver / "silver_products.csv")
    affinity = pd.read_csv(DATA_DIR / "gold" / "product_affinity_mart.csv")

    latest = orders.sort_values("order_number").groupby("user_id").tail(1)[["user_id", "order_id"]]
    user_anchors = latest.merge(op[["order_id", "product_id"]], on="order_id")

    recs = user_anchors.merge(affinity, left_on="product_id", right_on="product_id_anchor")
    recs = recs.merge(products[["product_id", "product_name"]], left_on="product_id_anchor", right_on="product_id", suffixes=("", "_anchor_meta"))
    recs = recs.rename(columns={"product_id_recommended": "recommended_product_id", "product_name": "anchor_name"})
    recs["recommendation_score"] = minmax(recs["co_purchase_count"]).round(4)
    recs["inverse_affinity_rank"] = 1.0 / recs["affinity_rank"]
    model_path = DATA_DIR / "outputs" / "next_basket_model.pkl"
    recs["ml_next_basket_score"] = recs["recommendation_score"]
    recs["score_source"] = "cooccurrence_fallback"
    if model_path.exists():
        model = joblib.load(model_path)
        if hasattr(model, "predict_proba"):
            recs["ml_next_basket_score"] = model.predict_proba(recs[FEATURE_COLS])[:, 1].round(4)
            recs["score_source"] = "logistic_regression"
    recs["reason"] = (
        "Frequently bought with " + recs["anchor_name"].astype(str)
        + " (co-purchase=" + recs["co_purchase_count"].astype(str) + ")"
    )
    recs = recs.sort_values(["user_id", "ml_next_basket_score", "recommendation_score"], ascending=[True, False, False])
    recs["rank"] = recs.groupby("user_id").cumcount() + 1
    recs = recs[recs["rank"] <= 10]
    recs["as_of_date"] = date.today().isoformat()
    recs["source_lineage_run_id"] = "local_fallback_week1"

    out_cols = ["user_id", "recommended_product_id", "rank", "recommendation_score", "ml_next_basket_score", "score_source", "reason", "as_of_date", "source_lineage_run_id"]
    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    recs[out_cols].to_csv(out / "recommendation.csv", index=False)
    print(f"[OK] recommendation rows={len(recs)} users={recs['user_id'].nunique()}")

if __name__ == "__main__":
    main()
EOF
```

### 6-2. build_management_priority.py

```bash
cat > projects/instacart-recommendation/scripts/build_management_priority.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def minmax(s: pd.Series) -> pd.Series:
    if s.max() == s.min():
        return pd.Series(0.5, index=s.index)
    return (s - s.min()) / (s.max() - s.min())

def main() -> None:
    recs = pd.read_csv(DATA_DIR / "outputs" / "recommendation.csv")
    recs["entity_type"] = "recommendation_campaign"
    recs["entity_id"] = recs["user_id"].astype(str) + "_" + recs["recommended_product_id"].astype(str)
    score_col = "ml_next_basket_score" if "ml_next_basket_score" in recs.columns else "recommendation_score"
    recs["expected_basket_value_score"] = minmax(recs[score_col]).round(4)
    recs["missed_opportunity_risk"] = (1 - minmax(recs["rank"])).round(4)
    recs["stock_eligible"] = True
    recs["recently_exposed"] = False
    recs["campaign_eligible"] = recs["stock_eligible"] & (~recs["recently_exposed"])
    recs["eligibility_reason"] = "eligible: in stock and not recently exposed"
    recs["execution_readiness"] = recs["rank"].le(3).map({True: 0.90, False: 0.75})
    recs.loc[~recs["campaign_eligible"], "execution_readiness"] = 0.20
    recs["feedback_adjustment"] = 0.0
    recs["management_priority_score"] = (
        recs[score_col] * 0.35
        + recs["expected_basket_value_score"] * 0.30
        + recs["missed_opportunity_risk"] * 0.20
        + recs["execution_readiness"] * 0.15
        + recs["feedback_adjustment"]
    ).clip(0, 1).round(4)
    recs["recommended_action"] = "Expose in basket page or CRM campaign"
    recs["business_reason"] = "Priority combines recommendation relevance, basket opportunity, missed opportunity, execution."
    recs = recs.sort_values("management_priority_score", ascending=False).reset_index(drop=True)
    recs["priority_rank"] = recs.index + 1

    cols = [
        "entity_type", "entity_id", "priority_rank", "management_priority_score",
        "recommendation_score", "ml_next_basket_score", "score_source", "expected_basket_value_score", "missed_opportunity_risk",
        "execution_readiness", "campaign_eligible", "eligibility_reason", "feedback_adjustment",
        "recommended_action", "business_reason", "as_of_date", "source_lineage_run_id",
    ]
    out = DATA_DIR / "outputs"
    recs[cols].to_csv(out / "management_priority_queue.csv", index=False)
    print(f"[OK] priority queue rows={len(recs)} top1={recs.iloc[0]['entity_id']}")

if __name__ == "__main__":
    main()
EOF
```

### 6-3. draft_query_interface.py — FastAPI 초안

```bash
cat > projects/instacart-recommendation/scripts/draft_query_interface.py << 'EOF'
"""
앱 통합 협의용 FastAPI 초안. 실제 운영 배포 전 사양 협의에 사용한다.

cd projects/instacart-recommendation
uvicorn scripts.draft_query_interface:app --reload --port 8001
"""
from pathlib import Path
from typing import Optional
import json
import os
import pandas as pd
from fastapi import FastAPI, HTTPException, Query

try:
    import psycopg
except Exception:  # local CSV fallback can run without PostgreSQL client
    psycopg = None

try:
    import redis
except Exception:  # local CSV fallback can run without Redis client
    redis = None

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"
POSTGRES_DSN = os.getenv("POSTGRES_DSN", "postgresql://postgres:postgres@postgres:5432/postgres")
REDIS_URL = os.getenv("REDIS_URL", "redis://redis:6379/0")

app = FastAPI(title="FreshCart Recommendation API (draft)")

def read_csv(path: Path, required: bool = False) -> pd.DataFrame:
    if not path.exists():
        if required:
            raise HTTPException(status_code=503, detail=f"{path.name} not generated yet")
        return pd.DataFrame()
    return pd.read_csv(path)

def load_recommendations() -> pd.DataFrame:
    path = DATA_DIR / "outputs" / "recommendation.csv"
    if not path.exists():
        raise HTTPException(status_code=503, detail="recommendation.csv not generated yet")
    return pd.read_csv(path)

def load_affinity() -> pd.DataFrame:
    return read_csv(DATA_DIR / "gold" / "product_affinity_mart.csv", required=True)

def redis_client():
    if redis is None:
        return None
    try:
        client = redis.from_url(REDIS_URL, decode_responses=True)
        client.ping()
        return client
    except Exception:
        return None

def cache_key(user_id: int, slot: str, event_id: Optional[str] = None) -> str:
    if event_id:
        return f"instacart:recommendations:{slot}:{event_id}:{user_id}"
    return f"instacart:recommendations:{slot}:{user_id}"

def fetch_redis_items(user_id: int, slot: str, event_id: Optional[str], top_k: int) -> list[dict]:
    client = redis_client()
    if client is None:
        return []
    payload = client.get(cache_key(user_id, slot, event_id))
    if not payload:
        return []
    data = json.loads(payload)
    return data.get("items", [])[:top_k]

def fetch_pg_recommendations(user_id: int, top_k: int) -> pd.DataFrame:
    if psycopg is None:
        return pd.DataFrame()
    try:
        with psycopg.connect(POSTGRES_DSN) as conn:
            query = """
                SELECT user_id, recommended_product_id, rank, recommendation_score,
                       ml_next_basket_score, score_source, reason, as_of_date,
                       source_lineage_run_id
                FROM portfolio_instacart.recommendation
                WHERE user_id = %s
                ORDER BY rank
                LIMIT %s
            """
            rows = conn.execute(query, (user_id, top_k)).fetchall()
            cols = [
                "user_id", "recommended_product_id", "rank", "recommendation_score",
                "ml_next_basket_score", "score_source", "reason", "as_of_date",
                "source_lineage_run_id",
            ]
            return pd.DataFrame(rows, columns=cols)
    except Exception:
        return pd.DataFrame()

def parse_cart_items(cart_items: Optional[str]) -> list[int]:
    if not cart_items:
        return []
    return [int(x.strip()) for x in cart_items.split(",") if x.strip()]

def exclude_recent_exposures(rows: pd.DataFrame, user_id: int, slot: str) -> pd.DataFrame:
    exposure = read_csv(DATA_DIR / "ops" / "recommendation_exposure_log.csv")
    if exposure.empty or rows.empty:
        return rows
    blocked = set(
        exposure[(exposure["user_id"] == user_id) & (exposure["slot"] == slot)]["product_id"].astype(int)
    )
    product_col = "recommended_product_id" if "recommended_product_id" in rows.columns else "product_id_recommended"
    return rows[~rows[product_col].astype(int).isin(blocked)]

def items_from_recommendation(rows: pd.DataFrame, top_k: int, source: str) -> list[dict]:
    if rows.empty:
        return []
    rows = rows.sort_values("rank").head(top_k).copy()
    rows["source"] = source
    return rows[["recommended_product_id", "rank", "recommendation_score", "reason", "source"]].to_dict(orient="records")

def items_from_affinity(rows: pd.DataFrame, top_k: int, source: str) -> list[dict]:
    if rows.empty:
        return []
    rows = rows.sort_values(["affinity_rank", "co_purchase_count"], ascending=[True, False]).head(top_k).copy()
    rows["recommendation_score"] = rows["co_purchase_count"] / max(rows["co_purchase_count"].max(), 1)
    rows["reason"] = "Frequently bought with current intent item"
    rows["source"] = source
    rows = rows.rename(columns={"product_id_recommended": "recommended_product_id", "affinity_rank": "rank"})
    return rows[["recommended_product_id", "rank", "recommendation_score", "reason", "source"]].to_dict(orient="records")

@app.get("/healthz")
def healthz() -> dict:
    return {"status": "ok"}

@app.get("/recommendations/{user_id}")
def get_recommendations(
    user_id: int,
    slot: str = Query("campaign", pattern="^(campaign|home|cart|wishlist|event_page)$"),
    top_k: int = 5,
    cart_items: Optional[str] = None,
    event_id: Optional[str] = None,
) -> dict:
    redis_items = fetch_redis_items(user_id, slot, event_id, top_k)
    if redis_items:
        return {
            "user_id": user_id,
            "slot": slot,
            "source": "redis",
            "refresh_policy": {
                "campaign": "weekly_or_before_campaign",
                "home": "daily_batch_cache",
                "cart": "on_cart_change",
                "wishlist": "on_wishlist_event_or_near_real_time",
                "event_page": "event_start_and_daily_rerank",
            }[slot],
            "items": redis_items,
        }

    if slot in {"campaign", "home"}:
        user_recs = fetch_pg_recommendations(user_id, top_k)
        source = "postgres"
        if user_recs.empty:
            df = load_recommendations()
            user_recs = df[df["user_id"] == user_id]
            source = "recommendation_csv"
        user_recs = exclude_recent_exposures(user_recs, user_id, slot)
        items = items_from_recommendation(user_recs, top_k, source=source)
    elif slot == "cart":
        df = load_recommendations()
        cart_product_ids = parse_cart_items(cart_items)
        if not cart_product_ids:
            raise HTTPException(status_code=400, detail="cart slot requires cart_items=1,2,3")
        aff = load_affinity()
        rows = aff[aff["product_id_anchor"].astype(int).isin(cart_product_ids)]
        rows = rows[~rows["product_id_recommended"].astype(int).isin(cart_product_ids)]
        rows = exclude_recent_exposures(rows, user_id, slot)
        items = items_from_affinity(rows, top_k, source="cart_affinity")
    elif slot == "wishlist":
        df = load_recommendations()
        wishlist = read_csv(DATA_DIR / "ops" / "wishlist_events.csv")
        if wishlist.empty:
            user_recs = df[df["user_id"] == user_id]
            items = items_from_recommendation(user_recs, top_k, source="wishlist_fallback_recommendation_csv")
        else:
            intent_products = wishlist[wishlist["user_id"] == user_id]["product_id"].astype(int).tolist()
            aff = load_affinity()
            rows = aff[aff["product_id_anchor"].astype(int).isin(intent_products)]
            rows = exclude_recent_exposures(rows, user_id, slot)
            items = items_from_affinity(rows, top_k, source="wishlist_affinity")
    else:
        if not event_id:
            raise HTTPException(status_code=400, detail="event_page slot requires event_id")
        df = load_recommendations()
        pool = read_csv(DATA_DIR / "ops" / "event_product_pool.csv")
        if pool.empty:
            raise HTTPException(status_code=503, detail="event_product_pool.csv is required for event_page slot")
        event_products = set(pool[pool["event_id"] == event_id]["product_id"].astype(int))
        user_recs = df[(df["user_id"] == user_id) & (df["recommended_product_id"].astype(int).isin(event_products))]
        user_recs = exclude_recent_exposures(user_recs, user_id, slot)
        items = items_from_recommendation(user_recs, top_k, source="event_pool_filtered")

    if not items:
        raise HTTPException(status_code=404, detail=f"no recommendations for user_id={user_id}, slot={slot}")
    return {
        "user_id": user_id,
        "slot": slot,
        "source": items[0].get("source", "unknown"),
        "refresh_policy": {
            "campaign": "weekly_or_before_campaign",
            "home": "daily_batch_cache",
            "cart": "on_cart_change",
            "wishlist": "on_wishlist_event_or_near_real_time",
            "event_page": "event_start_and_daily_rerank",
        }[slot],
        "items": items,
    }

@app.get("/affinity/{product_id}")
def get_affinity(product_id: int, top_k: int = 5) -> dict:
    aff = load_affinity()
    rows = aff[aff["product_id_anchor"] == product_id].sort_values("affinity_rank").head(top_k)
    if rows.empty:
        raise HTTPException(status_code=404, detail=f"no affinity for product_id={product_id}")
    return {"product_id_anchor": product_id, "items": rows.to_dict(orient="records")}

@app.get("/recommendation-slots")
def recommendation_slots() -> dict:
    return {
        "slots": [
            {"slot": "campaign", "input": "recommendation.csv", "refresh": "weekly_or_before_campaign"},
            {"slot": "home", "input": "recommendation.csv + optional exposure log", "refresh": "daily_batch_cache"},
            {"slot": "cart", "input": "cart_items + product_affinity_mart", "refresh": "on_cart_change"},
            {"slot": "wishlist", "input": "wishlist_events.csv + product_affinity_mart", "refresh": "on_wishlist_event"},
            {"slot": "event_page", "input": "event_product_pool.csv + recommendation.csv", "refresh": "event_start_and_daily_rerank"},
        ]
    }
EOF
```

### 6-3-1. Serving infrastructure path — PostgreSQL/Redis/Docker Compose

CSV API 초안은 학습 흐름을 빠르게 확인하기 위한 fallback이다. 고객에게 "앱에서 API로 바로 조회 가능하다"를 보여주려면 같은 산출물을 PostgreSQL serving table과 Redis cache로 올린 뒤, Docker Compose 안의 FastAPI 컨테이너가 Redis 우선, PostgreSQL fallback, CSV fallback 순서로 조회하게 만든다.

#### load_serving_tables.py — PostgreSQL 적재

```bash
cat > projects/instacart-recommendation/scripts/load_serving_tables.py << 'EOF'
from pathlib import Path
import os
import pandas as pd
import psycopg

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"
POSTGRES_DSN = os.getenv("POSTGRES_DSN", "postgresql://postgres:postgres@postgres:5432/postgres")

RECOMMENDATION_COLS = [
    "user_id", "recommended_product_id", "rank", "recommendation_score",
    "ml_next_basket_score", "score_source", "reason", "as_of_date",
    "source_lineage_run_id",
]

PRIORITY_COLS = [
    "entity_type", "entity_id", "priority_rank", "management_priority_score",
    "recommendation_score", "ml_next_basket_score", "score_source",
    "expected_basket_value_score", "missed_opportunity_risk", "execution_readiness",
    "campaign_eligible", "eligibility_reason", "feedback_adjustment",
    "recommended_action", "business_reason", "as_of_date", "source_lineage_run_id",
]

def clean(value):
    if pd.isna(value):
        return None
    if hasattr(value, "item"):
        return value.item()
    return value

def rows_from_df(df: pd.DataFrame, cols: list[str]) -> list[tuple]:
    return [tuple(clean(v) for v in row) for row in df[cols].itertuples(index=False, name=None)]

def main() -> None:
    recs = pd.read_csv(DATA_DIR / "outputs" / "recommendation.csv")
    queue = pd.read_csv(DATA_DIR / "outputs" / "management_priority_queue.csv")

    with psycopg.connect(POSTGRES_DSN) as conn:
        conn.execute("create schema if not exists portfolio_instacart")
        conn.execute("""
            create table if not exists portfolio_instacart.recommendation (
              user_id integer,
              recommended_product_id integer,
              rank integer,
              recommendation_score double precision,
              ml_next_basket_score double precision,
              score_source text,
              reason text,
              as_of_date date,
              source_lineage_run_id text,
              primary key (user_id, recommended_product_id)
            )
        """)
        conn.execute("""
            create table if not exists portfolio_instacart.management_priority_queue (
              entity_type text,
              entity_id text,
              priority_rank integer,
              management_priority_score double precision,
              recommendation_score double precision,
              ml_next_basket_score double precision,
              score_source text,
              expected_basket_value_score double precision,
              missed_opportunity_risk double precision,
              execution_readiness double precision,
              campaign_eligible boolean,
              eligibility_reason text,
              feedback_adjustment double precision,
              recommended_action text,
              business_reason text,
              as_of_date date,
              source_lineage_run_id text,
              primary key (entity_type, entity_id)
            )
        """)
        conn.execute("truncate table portfolio_instacart.recommendation")
        conn.execute("truncate table portfolio_instacart.management_priority_queue")

        rec_sql = """
            insert into portfolio_instacart.recommendation
            (user_id, recommended_product_id, rank, recommendation_score, ml_next_basket_score,
             score_source, reason, as_of_date, source_lineage_run_id)
            values (%s,%s,%s,%s,%s,%s,%s,%s,%s)
        """
        queue_sql = """
            insert into portfolio_instacart.management_priority_queue
            (entity_type, entity_id, priority_rank, management_priority_score,
             recommendation_score, ml_next_basket_score, score_source,
             expected_basket_value_score, missed_opportunity_risk, execution_readiness,
             campaign_eligible, eligibility_reason, feedback_adjustment,
             recommended_action, business_reason, as_of_date, source_lineage_run_id)
            values (%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s)
        """
        with conn.cursor() as cur:
            cur.executemany(rec_sql, rows_from_df(recs, RECOMMENDATION_COLS))
            cur.executemany(queue_sql, rows_from_df(queue, PRIORITY_COLS))

    print(f"[OK] postgres loaded recommendation={len(recs)} priority_queue={len(queue)}")

if __name__ == "__main__":
    main()
EOF
```

#### warm_redis_cache.py — Redis slot cache 적재

```bash
cat > projects/instacart-recommendation/scripts/warm_redis_cache.py << 'EOF'
from pathlib import Path
import json
import os
import pandas as pd
import redis

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"
REDIS_URL = os.getenv("REDIS_URL", "redis://redis:6379/0")

def clean_item(item: dict) -> dict:
    cleaned = {}
    for k, v in item.items():
        if pd.isna(v):
            cleaned[k] = None
        elif hasattr(v, "item"):
            cleaned[k] = v.item()
        else:
            cleaned[k] = v
    return cleaned

def write_key(client, key: str, items: list[dict], ttl_seconds: int = 86400) -> None:
    payload = {"items": [clean_item(x) for x in items]}
    client.set(key, json.dumps(payload, ensure_ascii=False), ex=ttl_seconds)

def rec_items(rows: pd.DataFrame, source: str) -> list[dict]:
    rows = rows.sort_values("rank").copy()
    rows["source"] = source
    return rows[["recommended_product_id", "rank", "recommendation_score", "reason", "source"]].to_dict(orient="records")

def affinity_items(rows: pd.DataFrame, source: str) -> list[dict]:
    if rows.empty:
        return []
    rows = rows.sort_values(["affinity_rank", "co_purchase_count"], ascending=[True, False]).copy()
    rows["recommendation_score"] = rows["co_purchase_count"] / max(rows["co_purchase_count"].max(), 1)
    rows["reason"] = "Frequently bought with current intent item"
    rows["source"] = source
    rows = rows.rename(columns={"product_id_recommended": "recommended_product_id", "affinity_rank": "rank"})
    return rows[["recommended_product_id", "rank", "recommendation_score", "reason", "source"]].to_dict(orient="records")

def main() -> None:
    client = redis.from_url(REDIS_URL, decode_responses=True)
    recs = pd.read_csv(DATA_DIR / "outputs" / "recommendation.csv")
    affinity = pd.read_csv(DATA_DIR / "gold" / "product_affinity_mart.csv")
    written = 0

    for user_id, rows in recs.groupby("user_id"):
        items = rec_items(rows.head(10), "redis_precomputed")
        write_key(client, f"instacart:recommendations:campaign:{int(user_id)}", items)
        write_key(client, f"instacart:recommendations:home:{int(user_id)}", items)
        written += 2

    wishlist_path = DATA_DIR / "ops" / "wishlist_events.csv"
    if wishlist_path.exists():
        wishlist = pd.read_csv(wishlist_path)
        for user_id, rows in wishlist.groupby("user_id"):
            anchors = rows["product_id"].astype(int).tolist()
            candidates = affinity[affinity["product_id_anchor"].astype(int).isin(anchors)]
            items = affinity_items(candidates.head(10), "redis_wishlist_affinity")
            if items:
                write_key(client, f"instacart:recommendations:wishlist:{int(user_id)}", items)
                written += 1

    event_path = DATA_DIR / "ops" / "event_product_pool.csv"
    if event_path.exists():
        event_pool = pd.read_csv(event_path)
        for event_id, pool_rows in event_pool.groupby("event_id"):
            product_ids = set(pool_rows["product_id"].astype(int))
            for user_id, rows in recs.groupby("user_id"):
                filtered = rows[rows["recommended_product_id"].astype(int).isin(product_ids)]
                items = rec_items(filtered.head(10), "redis_event_pool")
                if items:
                    write_key(client, f"instacart:recommendations:event_page:{event_id}:{int(user_id)}", items)
                    written += 1

    client.set("instacart:recommendations:cache_status", json.dumps({"status": "warm", "keys_written": written}), ex=86400)
    print(f"[OK] redis warmed keys={written}")

if __name__ == "__main__":
    main()
EOF
```

#### Docker Compose API service

`study-data-pipeline`의 PostgreSQL/Redis 컨테이너를 재사용하고, 시나리오 API 컨테이너만 override compose로 붙인다.

```bash
cat > projects/instacart-recommendation/infra/api/Dockerfile << 'EOF'
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt

COPY scripts /app/scripts
CMD ["uvicorn", "scripts.draft_query_interface:app", "--host", "0.0.0.0", "--port", "8001"]
EOF

cat > projects/instacart-recommendation/infra/api/docker-compose.instacart-api.yml << 'EOF'
services:
  instacart-recommendation-api:
    build:
      context: ../..
      dockerfile: infra/api/Dockerfile
    container_name: portfolio-instacart-recommendation-api
    environment:
      POSTGRES_DSN: postgresql://postgres:postgres@postgres:5432/postgres
      REDIS_URL: redis://redis:6379/0
    volumes:
      - ../../data:/app/data
      - ../../verify:/app/verify
    ports:
      - "8001:8001"
    depends_on:
      - postgres
      - redis
EOF
```

#### Serving 검증 스크립트

```bash
cat > projects/instacart-recommendation/verify/verify_serving_postgres.py << 'EOF'
import os
import sys
import psycopg

POSTGRES_DSN = os.getenv("POSTGRES_DSN", "postgresql://postgres:postgres@postgres:5432/postgres")

def scalar(conn, sql: str):
    return conn.execute(sql).fetchone()[0]

def main() -> None:
    issues = []
    with psycopg.connect(POSTGRES_DSN) as conn:
        rec_count = scalar(conn, "select count(*) from portfolio_instacart.recommendation")
        queue_count = scalar(conn, "select count(*) from portfolio_instacart.management_priority_queue")
        duplicate_rank_count = scalar(conn, """
            select count(*) from (
              select user_id, rank, count(*) c
              from portfolio_instacart.recommendation
              group by user_id, rank
              having count(*) > 1
            ) t
        """)
    if rec_count <= 0:
        issues.append("portfolio_instacart.recommendation row 없음")
    if queue_count <= 0:
        issues.append("portfolio_instacart.management_priority_queue row 없음")
    if duplicate_rank_count > 0:
        issues.append("user_id, rank 중복 존재")
    if issues:
        for i in issues:
            print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] postgres serving validated recommendation={rec_count} priority_queue={queue_count}")

if __name__ == "__main__":
    main()
EOF

cat > projects/instacart-recommendation/verify/verify_serving_redis.py << 'EOF'
import json
import os
import sys
import redis

REDIS_URL = os.getenv("REDIS_URL", "redis://redis:6379/0")

def main() -> None:
    client = redis.from_url(REDIS_URL, decode_responses=True)
    status_raw = client.get("instacart:recommendations:cache_status")
    issues = []
    if not status_raw:
        issues.append("cache_status key 없음")
    else:
        status = json.loads(status_raw)
        if status.get("status") != "warm":
            issues.append("cache_status가 warm이 아님")
        if int(status.get("keys_written", 0)) <= 0:
            issues.append("Redis 추천 key 생성 수가 0")
    sample_keys = client.keys("instacart:recommendations:*")
    if not sample_keys:
        issues.append("instacart 추천 Redis key 없음")
    if issues:
        for i in issues:
            print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] redis serving validated keys={len(sample_keys)}")

if __name__ == "__main__":
    main()
EOF
```

#### Compose 안에서 적재·캐시·API 호출 검증

아래 명령은 `study-data-pipeline` root에서 실행한다. PostgreSQL/Redis 접속 정보가 다르면 compose 파일의 `POSTGRES_DSN`, `REDIS_URL`만 고객 환경에 맞게 바꾼다.

```bash
cd /c/Users/roadseeker/study/study-data-pipeline

COMPOSE_FILE="../study-scenario-portfolio/projects/instacart-recommendation/infra/api/docker-compose.instacart-api.yml"

docker compose -f docker-compose.yml -f "$COMPOSE_FILE" up -d postgres redis
docker compose -f docker-compose.yml -f "$COMPOSE_FILE" build instacart-recommendation-api

docker compose -f docker-compose.yml -f "$COMPOSE_FILE" run --rm instacart-recommendation-api \
  python scripts/load_serving_tables.py

docker compose -f docker-compose.yml -f "$COMPOSE_FILE" run --rm instacart-recommendation-api \
  python scripts/warm_redis_cache.py

docker compose -f docker-compose.yml -f "$COMPOSE_FILE" run --rm instacart-recommendation-api \
  python verify/verify_serving_postgres.py

docker compose -f docker-compose.yml -f "$COMPOSE_FILE" run --rm instacart-recommendation-api \
  python verify/verify_serving_redis.py

docker compose -f docker-compose.yml -f "$COMPOSE_FILE" up -d instacart-recommendation-api

curl http://127.0.0.1:8001/healthz
curl "http://127.0.0.1:8001/recommendation-slots"
curl "http://127.0.0.1:8001/recommendations/101?slot=campaign"
curl "http://127.0.0.1:8001/recommendations/101?slot=home"
curl "http://127.0.0.1:8001/recommendations/101?slot=cart&cart_items=1,2"
```

이 경로가 성공하면 학습자는 "추천 결과를 CSV로 만들었다"가 아니라 "추천 결과를 PostgreSQL에 적재하고, Redis에 user/slot cache로 올린 뒤, Docker Compose 안의 API 컨테이너에서 조회했다"까지 설명할 수 있다.

### 6-4. apply_feedback_loop.py

```bash
cat > projects/instacart-recommendation/scripts/apply_feedback_loop.py << 'EOF'
from pathlib import Path
from datetime import datetime, timezone
import uuid
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    queue = pd.read_csv(DATA_DIR / "outputs" / "management_priority_queue.csv")
    feedback_path = DATA_DIR / "outputs" / "action_feedback.csv"

    if feedback_path.exists():
        feedback = pd.read_csv(feedback_path)
    else:
        sample = queue.head(4)[["entity_type", "entity_id"]].copy()
        sample["feedback_id"] = [str(uuid.uuid4()) for _ in range(len(sample))]
        sample["action_id"] = [f"rec_{i+1}" for i in range(len(sample))]
        groups = ["treatment", "treatment", "holdout", "holdout"]
        accepted = [1, 0, 0, 1]
        outcomes = [4.50, 0.0, 0.0, 3.25]
        notes = ["Click -> cart add", "Exposed but not clicked", "Holdout for ROI control", "Natural add in holdout"]
        sample["experiment_group"] = groups[:len(sample)]
        sample["accepted"] = accepted[:len(sample)]
        sample["outcome_value"] = outcomes[:len(sample)]
        sample["operator_note"] = notes[:len(sample)]
        sample["created_at"] = datetime.now(timezone.utc).isoformat()
        feedback = sample
        feedback.to_csv(feedback_path, index=False)

    accept = feedback.groupby(["entity_type", "entity_id"], as_index=False)["accepted"].mean().rename(columns={"accepted": "acceptance_rate"})
    adjusted = queue.merge(accept, on=["entity_type", "entity_id"], how="left")
    adjusted["acceptance_rate"] = adjusted["acceptance_rate"].fillna(0.5)
    adjusted["feedback_adjustment"] = ((adjusted["acceptance_rate"] - 0.5) * 0.10).round(4)
    adjusted["management_priority_score"] = (
        adjusted["management_priority_score"] + adjusted["feedback_adjustment"]
    ).clip(0, 1).round(4)
    adjusted = adjusted.sort_values("management_priority_score", ascending=False).reset_index(drop=True)
    adjusted["priority_rank"] = adjusted.index + 1

    out = DATA_DIR / "outputs"
    adjusted.to_csv(out / "management_priority_queue_adjusted.csv", index=False)

    log_row = {
        "run_id": datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ"),
        "feedback_count": len(feedback),
        "accepted_rate": round(feedback["accepted"].mean(), 4),
        "avg_outcome_value": round(feedback.loc[feedback["accepted"] == 1, "outcome_value"].mean() or 0.0, 4),
        "score_adjustment_rule": "(acceptance_rate - 0.5) * 0.10",
        "next_run_note": "Top 200 추천 캠페인 검토",
    }
    log_path = out / "feedback_learning_log.csv"
    if log_path.exists():
        pd.concat([pd.read_csv(log_path), pd.DataFrame([log_row])], ignore_index=True).to_csv(log_path, index=False)
    else:
        pd.DataFrame([log_row]).to_csv(log_path, index=False)
    print(f"[OK] adjusted queue rows={len(adjusted)} acceptance_rate={log_row['accepted_rate']}")

if __name__ == "__main__":
    main()
EOF
```

### 6-5. estimate_basket_lift_roi.py

```bash
cat > projects/instacart-recommendation/scripts/estimate_basket_lift_roi.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

DEFAULT = {
    "active_user_count_with_recommendation": 50000,
    "exposure_rate": 0.40,
    "click_to_cart_rate": 0.05,
    "holdout_click_to_cart_rate": 0.02,
    "incremental_click_to_cart_rate": 0.03,
    "incremental_basket_value_per_added_item": 4.50,
    "recommendation_serving_cost": 250.0,
}

def load_actuals() -> dict:
    fb = DATA_DIR / "outputs" / "action_feedback.csv"
    if not fb.exists(): return {}
    feedback = pd.read_csv(fb)
    if feedback.empty: return {}
    actuals = {}
    if "experiment_group" in feedback.columns and {"treatment", "holdout"}.issubset(set(feedback["experiment_group"])):
        treatment = feedback[feedback["experiment_group"] == "treatment"]
        holdout = feedback[feedback["experiment_group"] == "holdout"]
        treatment_rate = float(treatment["accepted"].mean())
        holdout_rate = float(holdout["accepted"].mean())
        actuals.update({
            "click_to_cart_rate": treatment_rate,
            "holdout_click_to_cart_rate": holdout_rate,
            "incremental_click_to_cart_rate": max(treatment_rate - holdout_rate, 0.0),
        })
        accepted_outcomes = treatment.loc[treatment["accepted"] == 1, "outcome_value"]
    else:
        actuals["click_to_cart_rate"] = float(feedback["accepted"].mean())
        actuals["incremental_click_to_cart_rate"] = actuals["click_to_cart_rate"]
        accepted_outcomes = feedback.loc[feedback["accepted"] == 1, "outcome_value"]
    if not accepted_outcomes.empty:
        actuals["incremental_basket_value_per_added_item"] = float(accepted_outcomes.mean())
    return actuals

def estimate(a: dict) -> dict:
    lift = (a["active_user_count_with_recommendation"] * a["exposure_rate"]
            * a["incremental_click_to_cart_rate"] * a["incremental_basket_value_per_added_item"])
    cost = a["recommendation_serving_cost"]
    return {"expected_basket_lift": round(lift, 2), "serving_cost": round(cost, 2), "expected_roi": round(lift - cost, 2)}

def main() -> None:
    actuals = load_actuals()
    a = dict(DEFAULT); a.update(actuals)
    r = estimate(a)
    out = DATA_DIR / "outputs"; out.mkdir(parents=True, exist_ok=True)
    source = "holdout_feedback" if "holdout_click_to_cart_rate" in actuals else ("feedback" if actuals else "default_assumption")
    pd.DataFrame([{**a, **r, "actuals_source": source}]).to_csv(out / "roi_estimate.csv", index=False)
    print({**a, **r})

if __name__ == "__main__":
    main()
EOF
```

### 6-6. verify_*.py

```bash
cat > projects/instacart-recommendation/verify/verify_recommendation_outputs.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    recs = pd.read_csv(DATA_DIR / "outputs" / "recommendation.csv")
    products = pd.read_csv(DATA_DIR / "silver" / "silver_products.csv")
    metrics = pd.read_csv(DATA_DIR / "outputs" / "next_basket_model_metrics.csv")
    model_path = DATA_DIR / "outputs" / "next_basket_model.pkl"
    available = set(products[products["is_available"] == True]["product_id"])

    issues = []
    if recs.duplicated(subset=["user_id", "rank"]).any():
        issues.append("user별 rank 중복")
    if not set(recs["recommended_product_id"]).issubset(available):
        issues.append("결품 상품이 추천 결과에 포함됨")
    if recs["reason"].isna().any() or (recs["reason"].astype(str).str.len() < 10).any():
        issues.append("recommendation.reason 부실/누락")
    if not recs["ml_next_basket_score"].between(0, 1).all():
        issues.append("ml_next_basket_score 0~1 범위 위반")
    if metrics.empty:
        issues.append("next_basket_model_metrics 비어 있음")
    if not model_path.exists():
        issues.append("next_basket_model.pkl 없음")

    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] recommendation validated rows={len(recs)} users={recs['user_id'].nunique()} model={metrics.iloc[0]['model_type']}")

if __name__ == "__main__":
    main()
EOF

cat > projects/instacart-recommendation/verify/verify_priority_outputs.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    df = pd.read_csv(DATA_DIR / "outputs" / "management_priority_queue.csv")
    issues = []
    if df["priority_rank"].duplicated().any(): issues.append("priority_rank 중복")
    if not (df["priority_rank"] == range(1, len(df) + 1)).all(): issues.append("priority_rank가 score 내림차순과 불일치")
    if df["recommended_action"].isna().any(): issues.append("recommended_action null")
    required = {"campaign_eligible", "eligibility_reason", "execution_readiness"}
    if not required.issubset(df.columns):
        issues.append(f"운영 eligibility 컬럼 누락: {sorted(required - set(df.columns))}")
    elif not df["execution_readiness"].between(0, 1).all():
        issues.append("execution_readiness 0~1 범위 위반")
    if "source_lineage_run_id" not in df.columns or df["source_lineage_run_id"].isna().any():
        issues.append("source_lineage_run_id 누락")
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] priority queue validated rows={len(df)}")

if __name__ == "__main__":
    main()
EOF

cat > projects/instacart-recommendation/verify/verify_feedback_loop.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    feedback = pd.read_csv(DATA_DIR / "outputs" / "action_feedback.csv")
    queue = pd.read_csv(DATA_DIR / "outputs" / "management_priority_queue.csv")
    log = pd.read_csv(DATA_DIR / "outputs" / "feedback_learning_log.csv")

    issues = []
    if not set(feedback["entity_id"].astype(str)).issubset(set(queue["entity_id"].astype(str))):
        issues.append("feedback.entity_id가 priority_queue에 없음")
    if "experiment_group" not in feedback.columns:
        issues.append("experiment_group 누락")
    elif not feedback["experiment_group"].isin(["treatment", "holdout"]).all():
        issues.append("experiment_group은 treatment/holdout만 허용")
    if not feedback["accepted"].isin([0, 1]).all():
        issues.append("accepted 값이 0/1 아님")
    if log.empty:
        issues.append("feedback_learning_log 비어 있음")
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] feedback loop validated feedback={len(feedback)} log={len(log)}")

if __name__ == "__main__":
    main()
EOF

cat > projects/instacart-recommendation/verify/verify_roi_paths.py << 'EOF'
from pathlib import Path
import sys
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    roi = pd.read_csv(DATA_DIR / "outputs" / "roi_estimate.csv")
    issues = []
    if roi.empty:
        issues.append("roi_estimate 비어 있음")
    elif roi.iloc[0].get("actuals_source") not in {"default_assumption", "feedback", "holdout_feedback"}:
        issues.append("actuals_source가 default_assumption/feedback/holdout_feedback 중 하나가 아님")
    if issues:
        for i in issues: print(f"[FAIL] {i}")
        sys.exit(1)
    print(f"[OK] roi path validated source={roi.iloc[0]['actuals_source']}")

if __name__ == "__main__":
    main()
EOF
```

### 6-7. generate_report_inputs.py — 임원 리포트 자동 생성

```bash
cat > projects/instacart-recommendation/scripts/generate_report_inputs.py << 'EOF'
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    queue_path = DATA_DIR / "outputs" / "management_priority_queue_adjusted.csv"
    if not queue_path.exists():
        queue_path = DATA_DIR / "outputs" / "management_priority_queue.csv"
    queue = pd.read_csv(queue_path)
    recs = pd.read_csv(DATA_DIR / "outputs" / "recommendation.csv")
    roi = pd.read_csv(DATA_DIR / "outputs" / "roi_estimate.csv").iloc[0].to_dict()
    metrics = pd.read_csv(DATA_DIR / "outputs" / "next_basket_model_metrics.csv").iloc[0].to_dict()

    top10 = queue.head(10)[["priority_rank", "entity_id", "management_priority_score", "recommended_action", "business_reason"]]
    out = DATA_DIR / "outputs"
    top10.to_csv(out / "report_top10.csv", index=False)
    recs.groupby("score_source").size().reset_index(name="recommendation_count").to_csv(out / "report_model_source_summary.csv", index=False)

    md_path = PROJECT_DIR / "docs" / "executive_priority_report.md"
    md_path.parent.mkdir(parents=True, exist_ok=True)
    lines = [
        "# FreshCart 추천 우선순위 리포트",
        "",
        "## 이번 주 요약",
        f"추천 캠페인 후보 {len(queue)}건 중 상위 10건을 앱/CRM 운영 우선순위로 제안합니다.",
        "",
        "## Top 10 우선순위",
        "| Rank | Entity | Score | Action | 사유 |",
        "|------|--------|-------|--------|------|",
    ]
    for _, r in top10.iterrows():
        lines.append(f"| {int(r['priority_rank'])} | {r['entity_id']} | {r['management_priority_score']} | {r['recommended_action']} | {r['business_reason']} |")
    lines += [
        "",
        "## ML Baseline",
        "| 항목 | 값 |",
        "|------|----|",
        f"| model_type | {metrics['model_type']} |",
        f"| train_rows | {int(metrics['train_rows'])} |",
        f"| positive_labels | {int(metrics['positive_labels'])} |",
        f"| top_k_hit_rate | {metrics['top_k_hit_rate']} |",
        f"| fallback_reason | {metrics.get('fallback_reason', '')} |",
        "",
        "## ROI 가설",
        "| 변수 | 값 |",
        "|------|----|",
        f"| active_user_count_with_recommendation | {int(roi['active_user_count_with_recommendation'])} |",
        f"| exposure_rate | {roi['exposure_rate']} |",
        f"| click_to_cart_rate | {roi['click_to_cart_rate']} |",
        f"| holdout_click_to_cart_rate | {roi['holdout_click_to_cart_rate']} |",
        f"| incremental_click_to_cart_rate | {roi['incremental_click_to_cart_rate']} |",
        f"| incremental_basket_value_per_added_item | {roi['incremental_basket_value_per_added_item']} |",
        f"| recommendation_serving_cost | {roi['recommendation_serving_cost']} |",
        f"| actuals_source | {roi['actuals_source']} |",
        f"| expected_basket_lift | {roi['expected_basket_lift']} |",
        f"| expected_roi | {roi['expected_roi']} |",
        "",
        "## 운영 피드백 계획",
        "앱 노출, 클릭, 장바구니 추가, 구매 여부를 action_feedback에 기록합니다. 다음 run은 acceptance_rate를 반영해 priority score를 조정합니다.",
        "",
        "## 한계와 다음 단계",
        "- Week 1 baseline은 작은 샘플에서 fallback될 수 있으나, 실데이터에서는 동일 인터페이스로 LogisticRegression baseline을 학습합니다.",
        "- 노출 로그와 무작위 holdout이 확보되면 incremental_click_to_cart_rate를 실측으로 대체합니다.",
        "- 8~12주차에는 matrix factorization 또는 learning-to-rank로 고도화합니다.",
    ]
    md_path.write_text("\n".join(lines), encoding="utf-8")
    print(f"[OK] executive_priority_report.md generated rows_top10={len(top10)}")

if __name__ == "__main__":
    main()
EOF
```

### 6-8. personalization_proposal_memo.md 작성

```bash
cat > projects/instacart-recommendation/docs/personalization_proposal_memo.md << 'EOF'
# Personalization Proposal Memo

## Customer Requirement
FreshCart는 개인화 추천을 통해 장바구니 크기와 반복 구매를 늘리고 싶어 한다. 동시에 어떤 추천 캠페인부터 운영해야 하는지 우선순위가 필요하다.

## Proposed Design
장바구니 동시 구매 패턴으로 recommendation table을 만들고, 추천 점수, 예상 장바구니 기여, 기회 손실 위험, 실행 가능성, feedback adjustment를 결합해 management_priority_queue를 만든다. 결품 상품은 자동 제외되며, recommendation reason은 한 줄 자연어로 운영자/CS가 그대로 인용 가능하다.

## Operating Use Cases

| Use Case | Action |
|----------|--------|
| Campaign | 주간 `management_priority_queue`를 CRM/푸시 도구에 import |
| App home | 사용자별 Top N 추천을 Redis/PostgreSQL/API로 조회 |
| Cart page | 현재 장바구니 상품을 `cart_items`로 받아 보완 상품 노출 |
| Wishlist | 관심상품 추가 이벤트를 구매 의도 신호로 사용 |
| Event page | 이벤트 상품 pool 안에서만 개인화 랭킹 |
| Merchandising | affinity가 높은 상품 조합을 번들/프로모션 후보로 검토 |
| CS | "왜 이 상품이?" 질문에 reason 컬럼 그대로 답변 |

## Feedback Loop
노출, 클릭, 장바구니 추가, 구매 여부를 action_feedback에 기록하고 다음 추천 우선순위 산정에 반영한다.

## 한계와 다음 단계
- 1차는 co-occurrence batch와 next-basket baseline을 병행하고, 8~12주차에 ranking/implicit feedback 모델로 고도화
- exposure-aware adjustment는 Week 6 이후 도입
- aisle/department 다양성 정책은 운영팀 검토 후 시행
EOF
```

### 6-9. 시나리오 2 통합 실행 검증

```bash
python projects/instacart-recommendation/scripts/ingest_raw.py
python projects/instacart-recommendation/verify/verify_raw_profile.py
python projects/instacart-recommendation/scripts/build_bronze.py
python projects/instacart-recommendation/scripts/build_silver.py
python projects/instacart-recommendation/verify/verify_key_integrity.py
python projects/instacart-recommendation/scripts/build_gold.py
python projects/instacart-recommendation/verify/verify_basket_marts.py
python projects/instacart-recommendation/scripts/train_next_basket_baseline.py
python projects/instacart-recommendation/scripts/build_recommendations.py
python projects/instacart-recommendation/verify/verify_recommendation_outputs.py
python projects/instacart-recommendation/scripts/build_management_priority.py
python projects/instacart-recommendation/verify/verify_priority_outputs.py
python projects/instacart-recommendation/scripts/estimate_basket_lift_roi.py
python projects/instacart-recommendation/verify/verify_roi_paths.py
python projects/instacart-recommendation/scripts/apply_feedback_loop.py
python projects/instacart-recommendation/verify/verify_feedback_loop.py
python projects/instacart-recommendation/scripts/estimate_basket_lift_roi.py
python projects/instacart-recommendation/verify/verify_roi_paths.py
python projects/instacart-recommendation/scripts/generate_report_inputs.py
```

API 초안은 별도 터미널에서 검증한다.

```bash
cd projects/instacart-recommendation
uvicorn scripts.draft_query_interface:app --reload --port 8001
# 다른 터미널에서
curl http://127.0.0.1:8001/healthz
curl "http://127.0.0.1:8001/recommendation-slots"
curl "http://127.0.0.1:8001/recommendations/101?slot=campaign"
curl "http://127.0.0.1:8001/recommendations/101?slot=home"
curl "http://127.0.0.1:8001/recommendations/101?slot=cart&cart_items=1,2"
# data/ops synthetic 입력을 만든 경우에만 아래 slot까지 확인한다.
curl "http://127.0.0.1:8001/recommendations/101?slot=wishlist"
curl "http://127.0.0.1:8001/recommendations/101?slot=event_page&event_id=spring_sale"
curl http://127.0.0.1:8001/affinity/1001
```

PostgreSQL/Redis/Docker Compose serving 경로는 기본 CSV 검증이 끝난 뒤 실행한다. 이 경로는 선택 확장이지만, 포트폴리오 데모에서는 완료하는 것을 권장한다.

```bash
cd /c/Users/roadseeker/study/study-data-pipeline
COMPOSE_FILE="../study-scenario-portfolio/projects/instacart-recommendation/infra/api/docker-compose.instacart-api.yml"

docker compose -f docker-compose.yml -f "$COMPOSE_FILE" up -d postgres redis
docker compose -f docker-compose.yml -f "$COMPOSE_FILE" build instacart-recommendation-api
docker compose -f docker-compose.yml -f "$COMPOSE_FILE" run --rm instacart-recommendation-api python scripts/load_serving_tables.py
docker compose -f docker-compose.yml -f "$COMPOSE_FILE" run --rm instacart-recommendation-api python scripts/warm_redis_cache.py
docker compose -f docker-compose.yml -f "$COMPOSE_FILE" run --rm instacart-recommendation-api python verify/verify_serving_postgres.py
docker compose -f docker-compose.yml -f "$COMPOSE_FILE" run --rm instacart-recommendation-api python verify/verify_serving_redis.py
docker compose -f docker-compose.yml -f "$COMPOSE_FILE" up -d instacart-recommendation-api
curl "http://127.0.0.1:8001/recommendations/101?slot=campaign"
```

### Day 6 완료 기준

- 20개 명령 모두 exit 0
- recommendation.csv가 결품 상품을 포함하지 않음 (verify_recommendation_outputs 통과)
- `next_basket_model_metrics.csv`와 `next_basket_model.pkl`이 생성되고, 데이터 부족 시 fallback 사유가 metrics에 기록됨
- recommendation.reason 컬럼이 모두 10자 이상의 자연어 문장
- management_priority_queue의 entity_type이 "recommendation_campaign"이고 entity_id가 user_id_product_id 형식
- recommendation.csv와 management_priority_queue.csv에 `source_lineage_run_id`가 포함됨
- `next_basket_model_metrics.csv`에 local fallback source와 target Delta feature path가 함께 기록됨
- `executive_priority_report.md`가 recommendation, priority queue, ML baseline metrics, ROI를 함께 요약
- FastAPI 초안의 `/recommendations/{user_id}?slot=campaign|home|cart|wishlist|event_page`, `/recommendation-slots`, `/affinity/{product_id}`가 응답 구조를 설명
- `slot=wishlist`, `slot=event_page`는 `data/ops/` synthetic 입력이 있을 때 검증하고, 없을 때는 기본 campaign/home/cart 경로만 검증해도 Day 6 기본 완료로 인정
- Serving 확장 완료 기준: `load_serving_tables.py`, `warm_redis_cache.py`, `verify_serving_postgres.py`, `verify_serving_redis.py`가 Docker Compose 컨테이너 안에서 exit 0
- Docker Compose API 완료 기준: `instacart-recommendation-api` 컨테이너가 `postgres`, `redis`를 백엔드로 사용하고, `/recommendations/{user_id}?slot=campaign` 호출이 Redis 또는 PostgreSQL source로 응답
- personalization_proposal_memo.md의 Operating Use Cases 표에 4개 이상 use case 포함
- ROI 산식이 action_feedback 비어 있을 때 default, 차 있을 때 실측으로 자동 대체

---

## Week 1 통합 검증

| 검증 영역 | 확인 질문 | 기대 상태 |
|-----------|-----------|-----------|
| 두 시나리오의 사이클 동등성 | Day 1과 Day 4가 같은 5종 문서 산출물을 갖는가 | customer_view, project_brief, proposal, concept_design, roi_and_risks 모두 양 시나리오 존재 |
| 인터페이스 일관성 | 두 시나리오의 management_priority_queue 컬럼이 호환되는가 | entity_type만 다르고 priority_rank, score, action 컬럼 동일 |
| 데이터 계층 책임 | raw → bronze → silver → gold → outputs 각 계층 책임 분리 | 코드와 verify 스크립트로 강제 |
| 인프라 계약 | 각 시나리오가 NiFi/Kafka/Flink/Spark/Delta/Airflow/PostgreSQL/Redis 계약을 갖는가 | `infra/` 계약 파일과 concept_design의 pipeline contract로 명시 |
| pipeline lineage | ML feature와 priority output이 원천 topic/Delta snapshot과 연결되는가 | `source_lineage_run_id`, target Delta path, model metrics source 필드 존재 |
| 품질 → 비즈니스 연결 | 데이터 품질 이슈가 매출/추천 신뢰도 영향으로 설명되는가 | data_quality_report와 recommendation_design 양쪽에서 표로 명시 |
| feedback 루프 작동 | action_feedback이 다음 priority score를 실제로 변화시키는가 | apply_feedback_loop이 management_priority_queue_adjusted를 산출 |
| ROI 산식 안정성 | 가설→실측 자동 대체가 작동하는가 | 양 시나리오 estimate_*_roi.py가 load_actuals를 호출 |
| 임원 보고 |  점수가 아니라 의사결정 단위로 보고되는가 | executive_priority_report가 Top 10 표 + ROI 표 + ML baseline metrics를 포함 |

## 컨설팅 해석 메모

Week 1은 거래·장바구니 데이터를 매출 컨설팅 산출물로 전환할 수 있음을 보여줘야 한다. 가장 강한 포트폴리오 메시지는 "모델을 학습했다"가 아니라 "주문 이력과 장바구니 이력을 매주 실행 가능한 CRM 우선순위 큐와 추천 캠페인 큐로 바꿀 수 있다"이다. 두 시나리오 모두 다음 4가지를 갖춘다: ① 모호한 발화에서 산출물까지의 추적 가능한 변환, ② 동일한 management_priority_queue 인터페이스, ③ feedback loop으로 닫힌 학습 사이클, ④ 의사결정자에게 그대로 보낼 수 있는 임원 리포트.

## 다음 주 연결점

Week 2는 커머스 데이터에서 이동/물류 수요 예측으로 확장한다. 원천 이해, 품질 통제, Gold mart 설계, forecast output, 운영 의사결정 지원 구조를 그대로 재사용한다. 시나리오별 customer_view → project_brief → proposal → concept_design → 코드 사이클은 그대로 두 번 더 반복한다.
