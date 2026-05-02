# Week 2: Operations Forecasting AI — 수요 예측과 리소스 계획

Week 2는 Week 1에서 만든 커머스 데이터 파이프라인과 AI/ML 운영 산출물 패턴을 수요 예측과 물류 운영 문제로 확장한다. 핵심은 forecast 숫자를 만드는 것이 아니라, 그 숫자를 **인력, 차량, 물류 거점, SLA, 피크 대응 의사결정**으로 바꾸는 것이다.

Week 2의 두 시나리오는 서로 독립적으로 완결되어야 한다.

| 구분 | 시나리오 | 데이터셋 | 최종 의사결정 산출물 |
|------|----------|----------|----------------------|
| 시나리오 1 | Demand Forecasting & Resource Planning | NYC TLC Trip Record Data | zone-hour 수요 예측, dispatch resource queue, 운영 인력 배치 리포트 |
| 시나리오 2 | Logistics Forecasting & Capacity Planning | 우정사업본부 전국 우편번호별 택배물량 | 지역-월 물량 예측, capacity plan queue, 물류 리소스 계획 메모 |

NYC TLC 데이터는 NYC Taxi and Limousine Commission의 공식 Trip Record Data 페이지를 기준으로 한다. TLC는 Trip Record Data와 데이터 사전을 공식 페이지에서 제공한다. Korea Post 데이터는 공공데이터포털의 `과학기술정보통신부 우정사업본부_전국 우편번호(배달지 기준)별 택배물량` 공개 파일을 기준으로 하되, API 키나 파일 접근이 막혀 학습이 중단되지 않도록 신데틱 fallback을 함께 구현한다.

## 일자별 수행 내용

Week 2는 2개의 완결 시나리오를 각각 3일 단위로 수행한다.

| 일차 | 시나리오 | 학습 초점 | 핵심 산출물 |
|------|----------|-----------|-------------|
| Day 1 | Demand Forecasting & Resource Planning | 고객 발화, 제안, 개념설계, 원천 입수 | `project_brief.md`, `concept_design.md`, raw profile |
| Day 2 | Demand Forecasting & Resource Planning | Bronze/Silver/Gold, zone-hour mart, features | `zone_hour_demand.csv`, `zone_hour_features.csv` |
| Day 3 | Demand Forecasting & Resource Planning | MLflow forecast, resource queue, API serving, 리포트 | `demand_forecast.csv`, `resource_plan_queue.csv`, API |
| Day 4 | Logistics Forecasting & Capacity Planning | 고객 발화, 제안, 개념설계, 공개+신데틱 입력 | `project_brief.md`, `concept_design.md`, raw sample |
| Day 5 | Logistics Forecasting & Capacity Planning | Bronze/Silver/Gold, region-month mart, features | `regional_monthly_volume.csv`, `regional_forecast_features.csv` |
| Day 6 | Logistics Forecasting & Capacity Planning | MLflow forecast, capacity queue, API serving, 리포트 | `regional_delivery_forecast.csv`, `capacity_plan_queue.csv`, API |

이 구조를 따르면 학습자는 Week 2 종료 시점에 다음 질문에 답할 수 있어야 한다.

- 수요 예측을 왜 데이터 파이프라인 문제로 먼저 다뤄야 하는가?
- 시간/지역 grain을 어떻게 정해야 운영 의사결정으로 이어지는가?
- lag/rolling feature에서 미래 정보 누수를 어떻게 막는가?
- forecast metric을 임원과 운영자가 이해하는 언어로 어떻게 바꾸는가?
- MLflow, PostgreSQL, Redis, FastAPI, Airflow가 각각 어떤 운영 책임을 갖는가?

## 시나리오 1: Demand Forecasting & Resource Planning (Day 1 ~ Day 3)

예제 데이터셋: NYC TLC Trip Record Data

### 학습 목표

- 대용량 공개 데이터셋을 sample-first로 다루고 portfolio infrastructure로 확장하는 방법을 익힌다.
- raw, Bronze, Silver, Gold, Features, Forecast, Serving 계층을 분리한다.
- 시간 기반 분할과 leakage control을 forecast 모델에 적용한다.
- MLflow로 forecast experiment, metric, artifact, model lineage를 기록한다.
- PostgreSQL에는 조회 가능한 운영 테이블을 적재하고 Redis에는 빠른 조회용 캐시를 구성한다.
- FastAPI를 Docker Compose 안에서 실행해 운영자가 forecast와 resource plan을 조회하게 한다.
- Airflow DAG 초안으로 재처리, backfill, 정기 재학습 경계를 설명한다.
- 최종 리포트에서 forecast 수치를 인력, 차량, 거점, SLA 의사결정으로 해석한다.

### 산출물 목록

| 구분 | 산출물 | 폴더 위치 | 목적 |
|------|--------|-----------|------|
| 기본 파일 | `README.md` | `projects/nyc-tlc-demand/` | 시나리오 한 줄 설명 + 실행 명령 |
| 의존성 | `requirements.txt` | `projects/nyc-tlc-demand/` | 시나리오 단위 환경 재현 |
| 고객 뷰 | `customer_view.md` | `projects/nyc-tlc-demand/docs/` | 임원·운영자 발화 원문 |
| 실행 프레임 | `project_brief.md` | `projects/nyc-tlc-demand/docs/` | 모호한 요구를 범위와 성공 기준으로 변환 |
| 제안서 | `proposal.md` | `projects/nyc-tlc-demand/docs/` | AS-IS, TO-BE, 4주 도입 로드맵 |
| 개념설계 | `concept_design.md` | `projects/nyc-tlc-demand/docs/` | 아키텍처, 스키마, 품질, ML, serving 설계 |
| 품질/백필 | `backfill_and_quality_notes.md` | `projects/nyc-tlc-demand/docs/` | 지연 파일, 재처리, 품질 리스크 |
| Raw profile | `raw_profile.json` | `projects/nyc-tlc-demand/data/raw/` | 파일 기간, row count, 컬럼 진단 |
| Bronze | `bronze_trips.csv` | `projects/nyc-tlc-demand/data/bronze/` | 원천 보존과 load metadata |
| Silver | `silver_trips.csv` | `projects/nyc-tlc-demand/data/silver/` | timestamp, zone, fare, distance 정제 |
| Gold | `zone_hour_demand.csv` | `projects/nyc-tlc-demand/data/gold/` | zone-hour demand mart |
| Features | `zone_hour_features.csv` | `projects/nyc-tlc-demand/data/features/` | forecast 학습 입력 |
| Forecast | `demand_forecast.csv` | `projects/nyc-tlc-demand/data/outputs/` | zone-hour 예측 결과 |
| Resource queue | `resource_plan_queue.csv` | `projects/nyc-tlc-demand/data/outputs/` | 증차/인력 배치 우선순위 |
| Metrics | `demand_forecast_metrics.csv` | `projects/nyc-tlc-demand/data/outputs/` | MAE, RMSE, MAPE, peak under-forecast |
| Model | `forecast_model.pkl` | `projects/nyc-tlc-demand/data/outputs/` | sklearn baseline artifact |
| MLflow summary | `mlflow_run_summary.json` | `projects/nyc-tlc-demand/data/outputs/` | experiment, run, artifact lineage |
| Serving DDL | `serving_schema.sql` | `projects/nyc-tlc-demand/infra/postgres/` | PostgreSQL schema |
| API | `app.py` | `projects/nyc-tlc-demand/infra/api/` | Redis-first forecast 조회 |
| Docker Compose | `docker-compose.nyc-api.yml` | `projects/nyc-tlc-demand/infra/api/` | API/PostgreSQL/Redis 실행 |
| Airflow DAG | `nyc_tlc_week2_dag.py` | `projects/nyc-tlc-demand/infra/airflow/` | end-to-end orchestration 초안 |
| NiFi 계약 | `flow_contract.md` | `projects/nyc-tlc-demand/infra/nifi/` | TLC 파일 수집 flow 명세 |
| Kafka 계약 | `topic_contract.md` | `projects/nyc-tlc-demand/infra/kafka/` | raw/validated/dlq 토픽 명세 |
| Flink 계약 | `validation_enrichment_contract.md` | `projects/nyc-tlc-demand/infra/flink/` | streaming validation·enrichment 명세 |
| Spark 계약 | `delta_paths.md` | `projects/nyc-tlc-demand/infra/spark/` | Bronze/Silver/Gold/Features Delta path |
| ROI/리스크 | `roi_and_risks.md` | `projects/nyc-tlc-demand/docs/` | ROI 가정·계산식·리스크·완화 |
| Feedback loop | `apply_feedback_loop.py` | `projects/nyc-tlc-demand/scripts/` | actual 회수 → bias-corrected forecast/queue |
| Adjusted forecast | `demand_forecast_adjusted.csv` | `projects/nyc-tlc-demand/data/outputs/` | bias-corrected forecast |
| Adjusted queue | `resource_plan_queue_adjusted.csv` | `projects/nyc-tlc-demand/data/outputs/` | bias-corrected dispatch queue |
| Bias log | `forecast_bias_log.csv` | `projects/nyc-tlc-demand/data/outputs/` | feedback loop 학습 로그 |
| 운영 리포트 | `dispatch_resource_report.md` | `projects/nyc-tlc-demand/docs/` | 운영팀과 임원용 해석 |

### Week 2 진행 후 폴더 트리

```text
projects/
  nyc-tlc-demand/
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
      backfill_and_quality_notes.md
      dispatch_resource_report.md
    scripts/
      download_dataset.py
      ingest_raw.py
      build_bronze.py
      build_silver.py
      build_gold.py
      build_features.py
      train_forecast_baseline.py
      build_resource_plan_queue.py
      load_serving_tables.py
      warm_redis_cache.py
      generate_report_inputs.py
    verify/
      verify_raw_profile.py
      verify_silver_quality.py
      verify_zone_hour_mart.py
      verify_feature_leakage.py
      verify_mlflow_run.py
      verify_forecast_outputs.py
      verify_serving_postgres.py
      verify_serving_redis.py
    infra/
      nifi/
        flow_contract.md
      kafka/
        topic_contract.md
      flink/
        validation_enrichment_contract.md
      spark/
        delta_paths.md
      postgres/
        serving_schema.sql
      api/
        app.py
        Dockerfile
        docker-compose.nyc-api.yml
      airflow/
        nyc_tlc_week2_dag.py
```

### 환경 준비

Week 2는 Week 1과 같은 가상환경을 사용한다. Git Bash 기준으로는 아래 흐름이 가장 단순하다.

```bash
cd ~/study/study-scenario-portfolio
# Week 1을 거치지 않은 경우에도 동작하도록 .venv가 없으면 생성한다.
if [ ! -d ".venv" ]; then python -m venv .venv; fi
source .venv/Scripts/activate
python -m pip install --upgrade pip
python -m pip install \
  pandas pyarrow scikit-learn joblib "mlflow>=2.10,<3" \
  fastapi "uvicorn[standard]" sqlalchemy psycopg2-binary redis pydantic pyyaml \
  tabulate requests
```

PowerShell을 사용하는 경우 활성화 명령만 다르다.

```powershell
cd C:\Users\roadseeker\study\study-scenario-portfolio
# Week 1을 거치지 않은 경우에도 동작하도록 .venv가 없으면 생성한다.
if (-not (Test-Path .venv)) { python -m venv .venv }
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install `
  pandas pyarrow scikit-learn joblib "mlflow>=2.10,<3" `
  fastapi "uvicorn[standard]" sqlalchemy psycopg2-binary redis pydantic pyyaml `
  tabulate requests
```

### Portfolio Infrastructure Path

Week 2의 포트폴리오 인프라 경로는 `study-data-pipeline`을 기준으로 한다. 이 저장소에서 Compose 스택을 다시 만들지 않고 공유 런타임을 그대로 가져다 쓴다.

#### 1) 필요한 컨테이너만 골라서 띄운다

```bash
cd /c/Users/roadseeker/study/study-data-pipeline
docker compose up -d \
  postgres redis \
  kafka-1 kafka-2 kafka-3 \
  nifi flink-jobmanager flink-taskmanager \
  spark-master spark-worker \
  airflow-init airflow-webserver airflow-scheduler
bash scripts/foundation/healthcheck-all.sh
```

전체 스택을 통째로 띄울 필요는 없다. Day 2~Day 3은 Spark·PostgreSQL·Redis만으로도 진행 가능하고, NiFi/Kafka/Flink는 NiFi flow 구성과 streaming validation을 시연할 시점에 추가하면 된다.

#### 2) 포트와 책임 — 학습자 PC에서 충돌 없는 매핑

| 컴포넌트 | 컨테이너 | 호스트 포트 | 비고 |
|----------|----------|-------------|------|
| NiFi (HTTPS) | `lab-nifi` | `8443` | `study-data-pipeline/docker-compose.yml`의 기본 노출 — 브라우저는 `https://localhost:8443/nifi/` |
| NiFi (HTTP, 일부 빌드) | `lab-nifi` | `8080` | 빌드에 따라 HTTP가 열려 있으면 `http://localhost:8080/nifi/` |
| Kafka | `lab-kafka-1~3` | `30092~30094` | bootstrap은 컨테이너 내부에서 `kafka-1:9092` |
| Flink JobManager | `lab-flink-jm` | `8081` | streaming validation, late-data flag |
| Spark Master | `lab-spark-master` | `8082`, `7077` | Bronze/Silver/Gold/Feature batch |
| Airflow Webserver | `lab-airflow-web` | `8083` | DAG orchestration |
| PostgreSQL (공유) | `lab-postgres` | `5432` | Portfolio path에서 시나리오 schema(`portfolio_nyc_tlc`, `portfolio_korea_post`)를 같은 DB에 둔다 |
| Redis (공유) | `lab-redis` | `6379` | Portfolio path 캐시 |

`bash scripts/foundation/healthcheck-all.sh`이 OK가 아닌 항목은 그 컨테이너만 다시 `up -d`로 재기동하고 로그를 확인한다.

#### 3) PostgreSQL/Redis 포트 정책 — 어느 포트를 쓰는지 한 번에 정한다

| 시나리오 실행 모드 | DATABASE_URL | Redis host:port | 비고 |
|--------------------|--------------|------------------|------|
| Portfolio path (공유 인프라) | `postgresql+psycopg2://portfolio:portfolio@localhost:5432/portfolio` | `localhost:6379` | `study-data-pipeline`의 공용 PostgreSQL/Redis |
| NYC 단독 Compose | `postgresql+psycopg2://portfolio:portfolio@localhost:15432/portfolio` | `localhost:16379` | `docker-compose.nyc-api.yml` host port |
| Korea Post 단독 Compose | `postgresql+psycopg2://portfolio:portfolio@localhost:25432/portfolio` | `localhost:26379` | `docker-compose.parcel-api.yml` host port |

스크립트는 `DATABASE_URL`/`REDIS_HOST`/`REDIS_PORT` 환경변수가 있으면 그것을 쓰고, 없으면 단독 Compose default를 쓴다. Portfolio path를 쓸 때는 셸에서 다음을 먼저 둔다.

```bash
export DATABASE_URL="postgresql+psycopg2://portfolio:portfolio@localhost:5432/portfolio"
export REDIS_HOST="localhost"
export REDIS_PORT="6379"
```

#### 4) 시나리오 코드를 인프라에서 실행 — bind mount

`study-scenario-portfolio`를 인프라 컨테이너 안에서 보이게 한다. 한 번만 설정.

```text
Host:
  C:\Users\roadseeker\study\study-scenario-portfolio
Container (Spark/Airflow):
  /opt/scenario-portfolio
```

bind mount는 `study-data-pipeline`의 Compose override 파일(`docker-compose.override.yml`) 또는 mount 옵션을 가진 보조 스크립트로 추가한다. mount 후 다음 명령이 동작한다.

```bash
# Spark 컨테이너 안에서 시나리오 batch 실행 (Day 2 zone-hour mart 빌드 예시)
docker exec lab-spark-master spark-submit \
  --master spark://spark-master:7077 \
  /opt/scenario-portfolio/projects/nyc-tlc-demand/scripts/build_gold.py
```

#### 5) Kafka topic 생성 — Week 2 시나리오 전용

```bash
for topic in \
  portfolio.nyc_tlc.trip_raw portfolio.nyc_tlc.trip_validated portfolio.nyc_tlc.zone_hour_demand \
  portfolio.korea_post.parcel_raw portfolio.korea_post.parcel_validated portfolio.korea_post.regional_monthly_volume; do
  docker exec lab-kafka-1 /opt/kafka/bin/kafka-topics.sh \
    --bootstrap-server kafka-1:9092 \
    --create --if-not-exists --topic "$topic" \
    --partitions 3 --replication-factor 3
done
```

#### 6) Airflow DAG 배치

`study-data-pipeline/dags/`에 시나리오 DAG 파일을 복사하거나, Compose mount로 `/opt/scenario-portfolio/projects/{scenario}/infra/airflow/`를 Airflow `dags_folder`에 추가한다. DAG 안의 `BashOperator`는 `cwd=/opt/scenario-portfolio`로 실행되도록 설정해 `python projects/...` 상대 경로가 그대로 동작하게 한다.

#### 7) `study-ml-pipeline`에서 재사용할 패턴

| 패턴 | Week 2 적용 |
|------|-------------|
| time-aware split | forecast 기준 시점 이전 데이터만 학습 |
| leakage checklist | lag/rolling feature가 target 이후 값을 쓰지 않도록 검증 |
| MLflow tracking | experiment, params, metrics, artifact, model lineage 기록 |
| FastAPI serving | forecast/resource plan 조회 API |
| Airflow DAG draft | 정기 재학습과 backfill 경계 정의 |

### Local Fallback Path

NYC TLC 시나리오는 전체 원천 데이터가 없거나 Docker 인프라가 준비되기 전에도 끝까지 완주 가능해야 한다. raw 파일이 없으면 `ingest_raw.py`가 deterministic synthetic trip sample을 생성하고, PostgreSQL/Redis/MLflow 서버가 없어도 CSV 산출물과 local `mlruns/`로 끝까지 흘러간다.

```bash
python projects/nyc-tlc-demand/scripts/ingest_raw.py
python projects/nyc-tlc-demand/scripts/build_bronze.py
python projects/nyc-tlc-demand/scripts/build_silver.py
python projects/nyc-tlc-demand/scripts/build_gold.py
python projects/nyc-tlc-demand/scripts/build_features.py
python projects/nyc-tlc-demand/scripts/train_forecast_baseline.py
python projects/nyc-tlc-demand/scripts/build_resource_plan_queue.py
python projects/nyc-tlc-demand/scripts/load_serving_tables.py
python projects/nyc-tlc-demand/scripts/warm_redis_cache.py
python projects/nyc-tlc-demand/scripts/generate_report_inputs.py
```

#### Local fallback → Portfolio path 전환 시점

| 단계 | 신호 | 다음 행동 |
|------|------|-----------|
| 1 | local fallback로 end-to-end가 통과한다 | 산출물 CSV·MLflow run·리포트가 생긴 상태 |
| 2 | `study-data-pipeline` healthcheck가 OK | PostgreSQL/Redis 컨테이너가 떠 있다 |
| 3 | `DATABASE_URL`/`REDIS_HOST` export | `load_serving_tables.py`/`warm_redis_cache.py` 재실행으로 공유 인프라에 적재 |
| 4 | Kafka/Flink/NiFi 추가 | NiFi에서 raw file을 감지하고 Kafka topic으로 흘리는 구성 시연 |
| 5 | Spark 컨테이너로 batch 이동 | `docker exec lab-spark-master spark-submit ...`로 같은 산출물 재생성 |
| 6 | Airflow DAG 등록 | `nyc_tlc_week2_dag`를 `dags/`에 두고 backfill 1회 실행 |

consulting-grade 완료 기준은 5~6단계에서 같은 산출물이 인프라 위에서 재생성되고 lineage가 설명된다는 것이다. 1~4단계만으로는 demo 수준이고, 5~6단계가 실제 제안서 백업이 된다.

### 공통 구현 계약

| Layer | NYC TLC artifact | Responsibility |
|-------|------------------|----------------|
| Raw | trip parquet/csv, zone lookup | source file preservation |
| Bronze | `bronze_trips` | source columns + load metadata |
| Silver | `silver_trips` | timestamp, zone, fare, distance standardization |
| Gold | `zone_hour_demand` | zone-hour operating mart |
| Features | `zone_hour_features` | lag, rolling, calendar, zone trend |
| Forecast | `demand_forecast` | prediction, actual, error, model version |
| Queue | `resource_plan_queue` | dispatch priority |
| Tracking | MLflow experiment | lineage, metrics, artifacts |
| Serving | PostgreSQL + Redis + FastAPI | operations lookup |

| MLflow item | Value |
|-------------|-------|
| experiment | `week2_nyc_tlc_demand_forecast` |
| registered model | `portfolio_nyc_tlc_demand_forecast` |
| params | feature version, horizon, train/eval range, model type |
| metrics | MAE, RMSE, MAPE, weighted MAPE, peak under-forecast rate |
| artifacts | model, feature columns, metrics CSV, evaluation report, run summary JSON |

### 수행 시나리오 — 배경 설정

가상 고객사는 `MetroMove`다. 뉴욕과 유사한 대도시에서 택시와 모빌리티 운영을 관리하는 회사이며, 피크 시간대 수요 예측이 늦어 기사 배치와 고객 대기시간 관리가 흔들리고 있다.

### Day 1: Demand Forecasting & Resource Planning — 고객 발화를 수요예측 프로젝트로 전환

#### 1-1. 고객 뷰 — 모호하고 정제 안 된 현장 발화

컨설팅 첫 미팅에서 들리는 발화 그대로를 채집한다. 해석은 다음 단계에서 한다.

```markdown
# MetroMove Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 금요일 저녁마다 특정 구역에서 호출이 폭증하는데, 배차팀은 매번 당일 오후가 돼서야 감으로 대응한다.
> 수요 예측 모델이 있다고 해도 실제로 "어느 구역에 몇 대를 더 배치할지"가 나오지 않으면 운영에 쓸 수 없다.
> — COO

> 대시보드에는 총 운행 건수가 보이지만, 우리가 필요한 건 다음 24시간 동안 zone-hour별 부족 위험이다.
> forecast가 틀려도 어떤 구역이 과소예측 위험인지 알면 사전에 기사 인센티브를 조정할 수 있다.
> — Dispatch Manager

> 과거 trip data는 많지만 파일이 월별로 크고, 컬럼도 해마다 바뀐다.
> 샘플 분석은 했는데 재처리, backfill, 품질검증까지 연결한 운영 파이프라인은 아직 없다.
> — Data Engineering Lead

> 임원에게 MAE 12.4라고 말하면 의사결정이 안 된다.
> "내일 18시~21시 Midtown과 JFK 주변에 추가 배치가 필요하다"는 식으로 와야 한다.
> — Operations Director

## 메모

- 발화 톤이 그대로 보존되어야 한다. 정제하면 다음 단계의 변환 과정이 사라진다.
- 같은 발화에서 여러 의사결정 문제가 도출될 수 있다. project_brief.md에서 매핑한다.
- 고객은 모델 자체가 아니라 dispatch decision table을 원한다.
```

#### 1-2. 모호한 요구사항을 프로젝트 실행 관점으로 변환

발화 → 의사결정 문제 → 산출물 → 데이터 입력의 4단계 변환을 표 한 장에 정리한다. 이 표가 Day 2~3 코드의 사양서다.

| 고객 발화 | 의사결정 문제 | 산출물 | 데이터 입력 |
|-----------|----------------|--------|-------------|
| 특정 구역 피크 대응이 늦다 | zone-hour grain demand forecast | `zone_hour_demand.csv`, `demand_forecast.csv` | Silver trip data |
| 몇 대를 더 배치할지 필요하다 | forecast를 resource queue로 변환 | `resource_plan_queue.csv` | demand forecast, baseline capacity |
| 파일이 크고 재처리가 어렵다 | sample-first + partition/backfill 정책 | `backfill_and_quality_notes.md` | raw file metadata, partition key |
| MAE보다 운영 언어가 필요하다 | peak under-forecast, 부족 위험 구역 | `dispatch_resource_report.md` | metrics, resource queue |

프로젝트 범위는 다음으로 고정한다.

| 구분 | 내용 |
|------|------|
| In Scope | Yellow taxi 또는 sample trip data, zone lookup, zone-hour mart, 24시간 horizon forecast, resource queue, API 조회 |
| Out of Scope | 실시간 최적 배차 엔진, 요금 최적화, 개인 기사 추천, 강화학습 |
| 성공 기준 | zone-hour forecast와 resource queue가 PostgreSQL/Redis/API에서 조회되고 리포트가 운영 액션을 설명 |

#### 1-3. 컨설팅 제안 — AS-IS 진단 / TO-BE / 4주 로드맵

| 주차 | 활동 | 산출물 | 검수자 |
|------|------|--------|--------|
| Week 1 | 데이터 입수, 품질 진단, zone-hour mart | `data_quality_report.md`, `zone_hour_demand` | Data Engineering Lead |
| Week 2 | baseline forecast, resource queue, API | `demand_forecast`, `resource_plan_queue`, API | Dispatch Manager |
| Week 3 | pilot 운영, actual vs forecast feedback | `forecast_feedback`, `under_forecast_report` | Operations Director |
| Week 4 | backfill 자동화, MLflow registry, 임원 리포트 | `executive_dispatch_report.md` | COO |

제안서의 핵심 메시지는 다음이다.

> 이 과제는 forecast 모델 도입이 아니라, 과거 trip data를 운영 가능한 dispatch decision table로 바꾸는 프로젝트다. 첫 4주는 고급 알고리즘보다 zone-hour mart, forecast lineage, Redis/API 조회, 피크 과소예측 리스크 해석을 우선한다.

#### 1-4. 개념 설계 — 아키텍처 / 데이터 모델 / AI/ML 접근

#### 아키텍처 다이어그램

```text
┌──────────────────────────────────────────────────────────────────────┐
│ Demand Forecasting & Resource Planning                               │
│                                                                      │
│  NYC TLC Trip Files                                                  │
│        │                                                             │
│        ▼                                                             │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐          │
│  │ NiFi ingest  │ ──▶ │ Kafka topic  │ ──▶ │ Flink rules  │          │
│  └──────────────┘     └──────────────┘     └──────────────┘          │
│        │                         │                    │              │
│        ▼                         ▼                    ▼              │
│  ┌─────────────────────────────────────────────────────────┐          │
│  │ Spark/Delta Bronze -> Silver -> Gold zone-hour mart      │          │
│  └─────────────────────────────────────────────────────────┘          │
│        │                                                             │
│        ▼                                                             │
│  zone_hour_features                                                  │
│        │                                                             │
│        ▼                                                             │
│  MLflow baseline forecast                                            │
│        │                                                             │
│        ├── demand_forecast_metrics.csv + mlflow_run_summary.json      │
│        │                                                             │
│        ▼                                                             │
│  demand_forecast -> resource_plan_queue -> PostgreSQL serving tables  │
│        │                         │                    │              │
│        └────────────────────────▶ Redis cache ◀───────┘              │
│                                  │                                   │
│                                  ▼                                   │
│                    FastAPI endpoint -> dispatch_resource_report.md    │
└──────────────────────────────────────────────────────────────────────┘
```

```text
NYC TLC Trip Files
-> NiFi file ingest / local raw
-> Kafka topic: portfolio.nyc_tlc.trip_raw
-> Flink validation: timestamp, zone, fare, distance, late file flag
-> Spark/Delta Bronze: 원천 보존
-> Spark/Delta Silver: 정제 trip
-> Spark/Delta Gold: zone_hour_demand
-> Forecast features: lag/rolling/calendar/zone trend
-> MLflow baseline forecast
-> demand_forecast + resource_plan_queue
-> PostgreSQL serving table
-> Redis cache
-> FastAPI 조회
-> dispatch_resource_report.md
```

데이터 파이프라인 인프라 계약은 다음과 같이 문서화한다.

| 레이어 | 책임 |
|--------|------|
| NiFi | raw trip file 감지, 파일명에서 year/month 추출, 실패 파일 보관 |
| Kafka | `portfolio.nyc_tlc.trip_raw` raw replay topic |
| Flink | timestamp 유효성, zone id 범위, late-arriving flag, invalid event side output |
| Spark/Delta | Bronze/Silver/Gold/Features batch와 backfill |
| Airflow | ingest -> transform -> train -> score -> publish -> report 순서 orchestration |
| PostgreSQL | `portfolio_nyc_tlc` schema에 mart/forecast/queue 적재 |
| Redis | 최근 forecast와 resource queue 캐시 |
| FastAPI | 운영 조회 endpoint |
| MLflow | experiment, metric, artifact, model registry |

상세 스키마는 아래 grain을 기준으로 한다.

| 테이블 | Grain | 주요 컬럼 |
|--------|-------|-----------|
| `silver_trips` | trip | `trip_id`, `pickup_ts`, `dropoff_ts`, `pickup_zone_id`, `fare_amount`, `trip_distance` |
| `zone_hour_demand` | zone-hour | `zone_id`, `demand_date`, `pickup_hour`, `trip_count`, `avg_fare`, `avg_distance` |
| `zone_hour_features` | zone-hour target | `lag_1h`, `lag_24h`, `rolling_3h`, `rolling_24h`, `dow`, `is_weekend` |
| `demand_forecast` | zone-hour-horizon | `forecast_ts`, `zone_id`, `forecast_trip_count`, `actual_trip_count`, `error`, `model_version` |
| `resource_plan_queue` | zone-hour | `priority_rank`, `recommended_extra_drivers`, `risk_level`, `reason` |

#### Day 1 완료 기준

- `projects/nyc-tlc-demand/docs/`에 `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`가 생성되어 있다.
- VOC → 의사결정 문제 → 산출물 → 데이터 입력 4단계 변환 매트릭스에 발화 4개 이상이 매핑되어 있다.
- `concept_design.md`에 NiFi → Kafka → Flink → Spark/Delta → MLflow → PostgreSQL/Redis/FastAPI → 리포트 흐름이 명시되어 있다.
- `proposal.md`의 4주 도입 로드맵이 활동·산출물·검수자(역할명)를 함께 가지고 있다.
- In Scope / Out of Scope / Success Criteria가 명시되어 있다.

### Day 2: Demand Forecasting & Resource Planning — 데이터 파이프라인 end-to-end 구현

#### 2-1. 프로젝트 구조 셋업

```bash
mkdir -p projects/nyc-tlc-demand/{data/{raw,bronze,silver,gold,features,outputs},docs,scripts,verify,infra/{postgres,api,airflow}}
```

#### 2-2. 데이터 입수와 sample-first 전략

실제 데이터를 쓸 때는 공식 NYC TLC Trip Record Data와 taxi zone lookup을 raw 폴더에 둔다.

| 항목 | 값 |
|------|-----|
| 공식 페이지 | https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page |
| Parquet URL 템플릿 | `https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_YYYY-MM.parquet` |
| Zone lookup URL | `https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv` |
| 권장 시작 월 | `2024-01` (`NYC_TLC_YEAR_MONTH` 환경변수로 변경) |
| 라이선스 | NYC Open Data — 학습·포트폴리오 사용 가능, 출처 표기 권장 |

```text
projects/nyc-tlc-demand/data/raw/
  yellow_tripdata_YYYY-MM.parquet
  taxi_zone_lookup.csv
```

`scripts/download_dataset.py`는 위 URL을 자동 시도하고 실패하면 README와 매핑 안내를 남긴다. CDN/방화벽으로 다운로드가 막히면 학습자가 수동으로 같은 경로에 파일을 둔다. 둘 다 실패해도 `ingest_raw.py`가 synthetic sample을 만든다 — 단, 그때는 zone 다양성과 row 수가 작으므로 실제 dispatch 시연용은 아니라는 점을 리포트에 명시한다.

원본 parquet 컬럼은 가이드의 표준 컬럼과 다음과 같이 매핑된다 (`build_bronze.py`/`ingest_raw.py` 어댑터에서 처리).

| 원본 컬럼 (TLC parquet) | 표준 컬럼 |
|--------------------------|-----------|
| `tpep_pickup_datetime` | `pickup_ts` |
| `tpep_dropoff_datetime` | `dropoff_ts` |
| `PULocationID` | `pickup_zone_id` |
| `DOLocationID` | `dropoff_zone_id` |
| `fare_amount` | `fare_amount` |
| `trip_distance` | `trip_distance` |

파일이 없을 때 synthetic sample이 만드는 컬럼은 다음과 같다.

| 컬럼 | 예시 | 설명 |
|------|------|------|
| `trip_id` | `TRIP-000001` | 결정성 ID |
| `pickup_ts` | `2025-01-01 08:12:00` | pickup timestamp |
| `dropoff_ts` | `2025-01-01 08:31:00` | dropoff timestamp |
| `pickup_zone_id` | `161` | pickup zone |
| `dropoff_zone_id` | `138` | dropoff zone |
| `fare_amount` | `23.4` | fare |
| `trip_distance` | `4.8` | miles |

#### 2-3. Bronze/Silver/Gold 책임

| 스크립트 | 입력 | 출력 | 검증 |
|----------|------|------|------|
| `ingest_raw.py` | raw parquet/csv 또는 synthetic | raw profile | 파일/컬럼/row count |
| `build_bronze.py` | raw trip | `bronze_trips.csv` | raw row count 보존 |
| `build_silver.py` | bronze | `silver_trips.csv` | timestamp, duration, fare, distance, zone |
| `build_gold.py` | silver | `zone_hour_demand.csv` | zone-date-hour uniqueness |
| `build_features.py` | gold | `zone_hour_features.csv` | future leakage 방지 |

Silver 품질 규칙은 운영 영향과 함께 설명해야 한다.

| 규칙 | 조건 | 운영 영향 |
|------|------|-----------|
| timestamp 유효성 | pickup/dropoff 누락 또는 dropoff < pickup 제외 | 시간대 수요 왜곡 방지 |
| 운행 시간 | duration 1분 미만 또는 6시간 초과 제외 | 이상 운행 제거 |
| 거리 | distance <= 0 또는 비정상 장거리 제외 | demand와 revenue signal 보호 |
| 요금 | fare < 0 제외 | 평균 요금 지표 보호 |
| zone | pickup zone lookup 불일치 제외 또는 `UNKNOWN` 처리 | 지역별 배치 판단 보호 |

#### 2-4. Feature leakage control

Forecast feature는 `forecast_target_ts` 이전 정보만 사용한다.

| Feature | 허용 입력 |
|---------|-----------|
| `lag_1h` | target 1시간 전 trip_count |
| `lag_24h` | target 24시간 전 trip_count |
| `rolling_3h` | target 이전 3시간 평균 |
| `rolling_24h` | target 이전 24시간 평균 |
| `dow`, `hour`, `is_weekend` | target timestamp에서 알 수 있는 calendar 정보 |

검증은 `verify_feature_leakage.py`에서 다음을 확인한다.

- 각 feature row의 `feature_window_end < forecast_target_ts`
- `actual_trip_count`는 학습 target으로만 사용하고 feature payload에는 포함하지 않음
- evaluation 기간 actual만 metric 계산에 사용

#### 2-5. Portfolio infrastructure contract

Kafka topic은 다음 이름을 사용한다.

```text
portfolio.nyc_tlc.trip_raw
portfolio.nyc_tlc.trip_validated
portfolio.nyc_tlc.zone_hour_demand
```

Delta path는 다음 convention을 따른다.

```text
/data/nyc-tlc/delta/bronze/trips
/data/nyc-tlc/delta/silver/trips
/data/nyc-tlc/delta/gold/zone_hour_demand
/data/nyc-tlc/delta/features/zone_hour_features
```

Airflow DAG의 task boundary는 다음 순서를 따른다.

```text
ingest_raw
-> build_bronze
-> build_silver
-> build_gold
-> build_features
-> train_forecast_baseline
-> build_resource_plan_queue
-> load_serving_tables
-> warm_redis_cache
-> generate_report_inputs
```

#### Day 2 완료 기준

- `projects/nyc-tlc-demand/data/raw/raw_profile.json`이 row count·columns·source_file 정보를 담고 있다.
- `bronze_trips.csv`, `silver_trips.csv`, `zone_hour_demand.csv`, `zone_hour_features.csv`가 단계별로 생성되어 있다.
- `verify_silver_quality.py`가 OK로 통과해 timestamp·duration·fare·distance·zone 정합성이 확인된다.
- `verify_zone_hour_mart.py`가 zone-date-hour 유일성을 통과한다.
- `verify_feature_leakage.py`가 모든 feature row에서 `feature_window_end < forecast_target_ts`임을 확인한다.
- `concept_design.md`/Kafka topic 이름·Delta path convention·Airflow task boundary가 본문 표와 일치한다.

### Day 3: Demand Forecasting & Resource Planning — MLflow Forecast, Resource Queue, Serving 구현

#### 3-1. MLflow baseline forecast

`train_forecast_baseline.py`는 다음을 수행한다.

| 단계 | 내용 |
|------|------|
| split | 시간 순서 기준 train/eval 분리 |
| model | `RandomForestRegressor` 또는 `HistGradientBoostingRegressor` baseline |
| metrics | MAE, RMSE, MAPE, weighted MAPE, peak under-forecast rate |
| artifacts | `forecast_model.pkl`, feature columns, metrics CSV, report markdown |
| MLflow | experiment/run/params/metrics/artifacts/model registry 기록 |

MLflow summary JSON은 아래 필드를 포함한다.

```json
{
  "experiment_name": "week2_nyc_tlc_demand_forecast",
  "registered_model_name": "portfolio_nyc_tlc_demand_forecast",
  "run_id": "mlflow-run-id",
  "model_version": "20260501-120000",
  "feature_set": "zone_hour_features_v1",
  "forecast_horizon_hours": 24,
  "metrics": {
    "mae": 0.0,
    "rmse": 0.0,
    "mape": 0.0,
    "weighted_mape": 0.0,
    "peak_under_forecast_rate": 0.0
  }
}
```

#### 3-2. Resource plan queue

`build_resource_plan_queue.py`는 forecast를 운영 액션으로 바꾼다.

```text
resource_gap = max(forecast_trip_count - baseline_capacity, 0)
recommended_extra_drivers = ceil(resource_gap / trips_per_driver_per_hour)
priority_score = normalized_forecast * 0.40
               + normalized_gap * 0.35
               + peak_risk_score * 0.15
               + service_level_risk * 0.10
```

`resource_plan_queue.csv`에는 최소한 다음 컬럼이 있어야 한다.

| 컬럼 | 의미 |
|------|------|
| `priority_rank` | 운영자가 볼 우선순위 |
| `zone_id` | 배치 대상 zone |
| `forecast_date` | 대상 날짜 |
| `pickup_hour` | 대상 시간 |
| `forecast_trip_count` | 예측 수요 |
| `baseline_capacity` | 현재 수용 가능 trip 수 |
| `recommended_extra_drivers` | 추가 배치 권고 |
| `risk_level` | `HIGH`, `MEDIUM`, `LOW` |
| `reason` | 운영자 설명 |

#### 3-3. PostgreSQL, Redis, FastAPI serving

PostgreSQL schema는 다음을 기본으로 한다.

```sql
CREATE SCHEMA IF NOT EXISTS portfolio_nyc_tlc;

CREATE TABLE IF NOT EXISTS portfolio_nyc_tlc.zone_hour_demand (
    zone_id INTEGER NOT NULL,
    demand_date DATE NOT NULL,
    pickup_hour INTEGER NOT NULL,
    trip_count INTEGER NOT NULL,
    avg_fare NUMERIC(12, 2),
    avg_distance NUMERIC(12, 2),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (zone_id, demand_date, pickup_hour)
);

CREATE TABLE IF NOT EXISTS portfolio_nyc_tlc.demand_forecast (
    zone_id INTEGER NOT NULL,
    forecast_date DATE NOT NULL,
    pickup_hour INTEGER NOT NULL,
    forecast_trip_count NUMERIC(12, 2) NOT NULL,
    actual_trip_count NUMERIC(12, 2),
    error NUMERIC(12, 2),
    model_name VARCHAR(80) NOT NULL,
    model_version VARCHAR(80) NOT NULL,
    mlflow_run_id VARCHAR(80),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (zone_id, forecast_date, pickup_hour, model_name, model_version)
);

CREATE TABLE IF NOT EXISTS portfolio_nyc_tlc.resource_plan_queue (
    priority_rank INTEGER NOT NULL,
    zone_id INTEGER NOT NULL,
    forecast_date DATE NOT NULL,
    pickup_hour INTEGER NOT NULL,
    forecast_trip_count NUMERIC(12, 2),
    baseline_capacity NUMERIC(12, 2),
    recommended_extra_drivers INTEGER NOT NULL,
    risk_level VARCHAR(20) NOT NULL,
    reason TEXT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (zone_id, forecast_date, pickup_hour)
);
```

Redis key는 다음 규칙을 따른다.

```text
nyc:forecast:{zone_id}:{yyyy-mm-dd}:{hour}
nyc:resource_plan:{yyyy-mm-dd}
```

FastAPI endpoint는 다음을 제공한다.

| Endpoint | 사용 목적 |
|----------|-----------|
| `GET /health` | API, PostgreSQL, Redis 상태 확인 |
| `GET /nyc/forecast?zone_id=&date=&hour=` | 특정 zone-hour forecast 조회 |
| `GET /nyc/resource-plan?date=` | 날짜별 resource queue 조회 |

API 구현 원칙은 Redis-first, PostgreSQL fallback, CSV fallback이다.

```python
from __future__ import annotations

from fastapi import FastAPI

app = FastAPI(title="Week 2 NYC TLC Demand API", version="0.1.0")


@app.get("/health")
def health() -> dict[str, str]:
    return {"status": "ok", "service": "nyc-tlc-demand"}


@app.get("/nyc/forecast")
def get_forecast(zone_id: int, date: str, hour: int) -> dict[str, object]:
    cache_key = f"nyc:forecast:{zone_id}:{date}:{hour}"
    return {
        "source_order": ["redis", "postgres", "csv"],
        "cache_key": cache_key,
        "zone_id": zone_id,
        "date": date,
        "hour": hour,
    }


@app.get("/nyc/resource-plan")
def get_resource_plan(date: str) -> dict[str, object]:
    cache_key = f"nyc:resource_plan:{date}"
    return {"source_order": ["redis", "postgres", "csv"], "cache_key": cache_key, "date": date}
```

Docker Compose는 `study-data-pipeline`의 PostgreSQL/Redis를 외부로 붙이거나, 학습 단독 실행 시 컨테이너를 함께 띄우는 방식 중 하나를 선택한다. Week 2 문서에서는 단독 실행 가능성을 위해 Compose 파일을 포함한다.

```yaml
services:
  nyc-api:
    build: .
    container_name: week2-nyc-api
    ports:
      - "8101:8000"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: "5432"
      POSTGRES_DB: portfolio
      POSTGRES_USER: portfolio
      POSTGRES_PASSWORD: portfolio
      REDIS_HOST: redis
      REDIS_PORT: "6379"
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: portfolio
      POSTGRES_USER: portfolio
      POSTGRES_PASSWORD: portfolio
    ports:
      - "15432:5432"

  redis:
    image: redis:7
    ports:
      - "16379:6379"
```

#### Day 3 완료 기준

- `demand_forecast.csv`, `resource_plan_queue.csv`, `demand_forecast_metrics.csv`가 생성되어 있다.
- MLflow experiment `week2_nyc_tlc_demand_forecast`에 run, params, metrics, artifacts가 기록되어 있다.
- `mlflow_run_summary.json`이 output 폴더에 생성되어 있다.
- PostgreSQL `portfolio_nyc_tlc` schema에서 forecast와 queue를 조회할 수 있다.
- Redis key `nyc:forecast:*`, `nyc:resource_plan:*`이 생성되어 있다.
- Docker Compose API에서 `/health`, `/nyc/forecast`, `/nyc/resource-plan`이 응답한다.
- `dispatch_resource_report.md`가 forecast metric과 resource queue를 근거로 운영 액션을 설명한다.
- `demand_forecast_report.md`가 MLflow run_id, model_version, evaluation metric을 표로 기록하고 MLflow artifact로도 등록되어 있다.
- `infra/nifi/flow_contract.md`, `infra/kafka/topic_contract.md`, `infra/flink/validation_enrichment_contract.md`, `infra/spark/delta_paths.md` 4개 contract md가 작성되어 있다.
- `roi_and_risks.md`가 ROI 가정·산식·리스크 5항목·완화 방안을 가진다.
- `apply_feedback_loop.py`를 실행하면 `demand_forecast_adjusted.csv`, `resource_plan_queue_adjusted.csv`, `forecast_bias_log.csv`가 생성된다.

### 실행형 파일 구현 — Week 1과 같은 방식으로 생성

앞 절까지가 설계와 구현 계약이라면, 이 절은 학습자가 실제 파일을 만들기 위한 전체 내용이다. Week 2도 Week 1과 동일하게 `.md`, `.py`, `.sql`, `Dockerfile`, `docker-compose`, Airflow DAG, 검증 스크립트를 가이드 안에 포함한다.

아래 구현은 **local fallback을 기본값**으로 둔다. 실제 NYC TLC 파일이나 Korea Post 공개 파일이 없으면 synthetic sample을 생성하고, PostgreSQL/Redis/MLflow 서버가 없으면 CSV와 local `mlruns/`로 끝까지 완주한다.

### NYC TLC 파일 전체 내용

#### A-1. 문서 파일

```bash
cat > projects/nyc-tlc-demand/README.md << 'EOF'
# NYC TLC Demand Forecast Portfolio

## Customer Requirement

MetroMove wants to forecast zone-hour mobility demand and convert forecast output into a dispatch resource queue.

## Proposed Solution

Build a data-to-AI workflow:

raw trip data -> Bronze -> Silver -> zone-hour Gold mart -> forecast features -> MLflow baseline forecast -> resource queue -> PostgreSQL/Redis/FastAPI serving -> dispatch report

## Business Decision

The final decision unit is not a model score. It is a zone-hour action such as: "Add 5 drivers to zone 161 at 18:00 tomorrow because demand is expected to exceed baseline capacity."

## Run

```bash
python scripts/ingest_raw.py
python scripts/build_bronze.py
python scripts/build_silver.py
python scripts/build_gold.py
python scripts/build_features.py
python scripts/train_forecast_baseline.py
python scripts/build_resource_plan_queue.py
python scripts/load_serving_tables.py
python scripts/warm_redis_cache.py
python scripts/generate_report_inputs.py
```
EOF

cat > projects/nyc-tlc-demand/requirements.txt << 'EOF'
pandas
pyarrow
scikit-learn
joblib
mlflow>=2.10,<3
fastapi
uvicorn[standard]
sqlalchemy
psycopg2-binary
redis
pydantic
pyyaml
tabulate
requests
EOF

cat > projects/nyc-tlc-demand/docs/customer_view.md << 'EOF'
# MetroMove Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 금요일 저녁마다 특정 구역에서 호출이 폭증하는데, 배차팀은 매번 당일 오후가 돼서야 감으로 대응한다.
> 수요 예측 모델이 있다고 해도 실제로 "어느 구역에 몇 대를 더 배치할지"가 나오지 않으면 운영에 쓸 수 없다.
> — COO

> 대시보드에는 총 운행 건수가 보이지만, 우리가 필요한 건 다음 24시간 동안 zone-hour별 부족 위험이다.
> forecast가 틀려도 어떤 구역이 과소예측 위험인지 알면 사전에 기사 인센티브를 조정할 수 있다.
> — Dispatch Manager

> 과거 trip data는 많지만 파일이 월별로 크고, 컬럼도 해마다 바뀐다.
> 샘플 분석은 했는데 재처리, backfill, 품질검증까지 연결한 운영 파이프라인은 아직 없다.
> — Data Engineering Lead

> 임원에게 MAE 12.4라고 말하면 의사결정이 안 된다.
> "내일 18시~21시 Midtown과 JFK 주변에 추가 배치가 필요하다"는 식으로 와야 한다.
> — Operations Director

## 메모

- 발화 톤이 그대로 보존되어야 한다. 정제하면 다음 단계의 변환 과정이 사라진다.
- 같은 발화에서 여러 의사결정 문제가 도출될 수 있다. project_brief.md에서 매핑한다.
EOF

cat > projects/nyc-tlc-demand/docs/project_brief.md << 'EOF'
# MetroMove Project Brief — Customer View → Execution Frame

## 변환 매트릭스

| VOC 키워드 | 의사결정 문제 | 산출물 | 데이터 입력 |
|------------|---------------|--------|-------------|
| "특정 구역에서 호출이 폭증" | zone-hour 수요를 사전에 예측 | `zone_hour_demand.csv`, `demand_forecast.csv` | Silver trip data |
| "몇 대를 더 배치할지" | 예측값을 배차 리소스 권고로 변환 | `resource_plan_queue.csv` | forecast, baseline capacity |
| "파일이 월별로 크고 컬럼도 바뀜" | sample-first와 backfill 가능한 pipeline 필요 | `backfill_and_quality_notes.md` | raw profile, partition key |
| "MAE보다 운영 언어" | 모델 metric을 피크 과소예측과 추가 기사 수로 해석 | `dispatch_resource_report.md` | metrics, resource queue |

## In Scope

- NYC TLC 유사 trip 데이터의 Bronze/Silver/Gold 계층화
- zone-hour demand mart와 forecast feature dataset 생성
- MLflow 기반 baseline forecast 학습과 metric 기록
- forecast를 dispatch resource queue로 변환
- PostgreSQL/Redis/FastAPI serving 경로 검증

## Out of Scope

- 실시간 최적 배차 엔진
- 기사 개인별 matching
- 동적 요금 최적화
- 모바일 앱 push 또는 기사 인센티브 지급 시스템 직접 연동

## Success Criteria

- `demand_forecast.csv`와 `resource_plan_queue.csv`가 생성된다.
- MLflow run summary가 생성되고 metric과 artifact lineage가 설명 가능하다.
- PostgreSQL/Redis/FastAPI 조회 경로가 검증된다.
- 운영 리포트가 Top zone-hour 리소스 액션을 제시한다.
EOF

cat > projects/nyc-tlc-demand/docs/proposal.md << 'EOF'
# MetroMove 이동 수요 예측 — 컨설팅 제안서

## AS-IS 진단

### 운영 측면
- 피크 구역 대응이 당일 수동 판단에 의존한다.
- 총 운행 건수 대시보드는 있으나 zone-hour 리소스 부족 위험을 보여주지 못한다.
- forecast가 있어도 추가 기사 수, 우선 구역, 운영 이유로 변환되지 않는다.

### 데이터 측면
- Trip file은 월별로 크고, 기간별 schema drift 가능성이 있다.
- raw, 정제, mart, feature 계층이 분리되어 있지 않으면 backfill이 어렵다.
- zone lookup 누락과 timestamp 품질 문제가 수요 예측을 왜곡할 수 있다.

### 분석/AI 측면
- MAE/RMSE만으로는 dispatch 의사결정을 만들 수 없다.
- 피크 과소예측률과 capacity gap을 함께 계산해야 운영자가 신뢰한다.
- MLflow lineage 없이는 어느 기간의 어떤 feature로 만든 예측인지 설명하기 어렵다.

## TO-BE — 3가지 핵심 변화

| 변화 | 내용 | 산출물 |
|------|------|--------|
| 감 기반 배치에서 forecast 기반 배치로 | zone-hour demand forecast를 매일 생성 | `demand_forecast.csv` |
| 예측값에서 운영 queue로 | capacity gap을 추가 기사 수로 변환 | `resource_plan_queue.csv` |
| 일회성 분석에서 재현 가능한 운영 사이클로 | MLflow, Airflow, PostgreSQL/Redis/API로 운영화 | `mlflow_run_summary.json`, API |

## 4주 도입 로드맵

| Week | Activity | Deliverable |
|------|----------|-------------|
| Week 1 | 데이터 입수, 품질 진단, zone-hour mart | `zone_hour_demand` |
| Week 2 | baseline forecast, resource queue, API | `demand_forecast`, `resource_plan_queue` |
| Week 3 | 파일럿 운영과 actual feedback 회수 | forecast feedback |
| Week 4 | backfill 자동화, MLflow registry, 임원 리포트 | executive dispatch report |
EOF

cat > projects/nyc-tlc-demand/docs/concept_design.md << 'EOF'
# MetroMove 이동 수요 예측 — 개념 설계

## 솔루션 아키텍처

### 아키텍처 다이어그램

```text
NYC TLC files
  -> NiFi ingest
  -> Kafka raw topic
  -> Flink validation
  -> Spark/Delta Bronze/Silver/Gold
  -> zone_hour_features
  -> MLflow forecast
     -> demand_forecast_metrics.csv + mlflow_run_summary.json
     -> demand_forecast
  -> resource_plan_queue
  -> PostgreSQL/Redis/FastAPI
  -> dispatch_resource_report.md
```

```text
NYC TLC files
-> NiFi file ingest
-> Kafka raw topic
-> Flink validation
-> Spark/Delta Bronze/Silver/Gold
-> zone_hour_features
-> MLflow baseline forecast
   -> demand_forecast_metrics.csv + mlflow_run_summary.json
   -> demand_forecast
-> resource_plan_queue
-> PostgreSQL/Redis/FastAPI
-> dispatch_resource_report.md
```

## 데이터 모델

| 계층 | Grain | 주요 컬럼 |
|------|-------|-----------|
| Silver | trip | `trip_id`, `pickup_ts`, `pickup_zone_id`, `fare_amount`, `trip_distance` |
| Gold | zone-hour | `zone_id`, `demand_date`, `pickup_hour`, `trip_count` |
| Features | zone-hour target | `lag_1h`, `lag_24h`, `rolling_3h`, `rolling_24h` |
| Forecast | zone-hour | `forecast_trip_count`, `actual_trip_count`, `model_version` |
| Queue | zone-hour | `priority_rank`, `recommended_extra_drivers`, `risk_level` |

## AI/ML 접근

- baseline 모델은 `RandomForestRegressor`로 고정한다.
- time-aware split을 사용하고 forecast target 이후 정보는 feature에 넣지 않는다.
- metric은 MAE, RMSE, MAPE, weighted MAPE, peak under-forecast rate를 기록한다.
- MLflow는 experiment, params, metrics, artifacts를 남긴다.

## Serving Policy

FastAPI는 Redis를 먼저 조회하고, 없으면 PostgreSQL, 마지막으로 local CSV를 fallback으로 사용한다.
EOF

cat > projects/nyc-tlc-demand/docs/backfill_and_quality_notes.md << 'EOF'
# NYC TLC Backfill and Quality Notes

## Quality Rules

- pickup/dropoff timestamps must be valid.
- pickup zone must be present.
- fare and distance must be non-negative.
- zone-hour keys must be unique.

## Backfill Policy

When a late monthly file arrives, rerun Silver/Gold/Features/Forecast for the affected date range and upsert serving tables by natural key.
EOF
```

#### A-1b. 인프라 contract와 ROI/feedback 자료

Week 1과 같은 깊이로 NiFi/Kafka/Flink/Spark contract 4종, ROI/risks 메모, forecast feedback loop 스크립트를 만든다. 학습자가 가이드를 따라 파일을 만든 시점에 이미 컨설팅 deliverable 격이 갖춰진다.

```bash
cat > projects/nyc-tlc-demand/docs/roi_and_risks.md << 'EOF'
# NYC TLC Demand Forecast — ROI and Risks

## ROI 산식 — 컨설팅 가설

가정 (조정 가능):

| 가정 | 기준값 | 출처 |
|------|--------|------|
| 일 평균 trip 수 | 800,000 | 공식 TLC 공개 통계 평균 |
| 피크 시간대 share | 0.18 | AS-IS 진단 평균 |
| 피크 과소예측률 (현행) | 0.18 | dispatch 팀 인터뷰 |
| 피크 과소예측률 (목표, 4주 후) | 0.11 | 모델 도입 1차 목표 |
| 과소예측 1건당 손실 (승객 이탈/incentive) | 4.20 USD | dispatch 팀 인터뷰 |
| 추가 기사 1명당 시간당 비용 | 28 USD | 회사 평균 |
| 추가 기사 1명이 커버하는 trip/시간 | 3.0 | 운영 평균 |

핵심 산식:

```
daily_loss = trips_per_day * peak_window_share * underforecast_rate * loss_per_underforecast
```

| 시나리오 | underforecast_rate | 일 손실(USD) | 12주 누적(USD) |
|----------|--------------------|--------------|----------------|
| AS-IS | 0.18 | 800,000 * 0.18 * 0.18 * 4.20 = 108,864 | 9,144,576 |
| TO-BE (4주 후) | 0.11 | 800,000 * 0.18 * 0.11 * 4.20 = 66,528 | 5,588,352 |
| 개선분 | -0.07 | 42,336 | 3,556,224 |

추가 기사 비용은 별도로 잡는다. bias-corrected queue가 권고하는 기사 수는 평균 대비 +6% 가정. 12주 누적 비용 증가 +1.4M USD, 손실 회피 +3.55M USD → net +2.1M USD.

> 위 숫자는 모두 가정 기반 시뮬이다. 파일럿 4주차 종료 후 actual로 자동 대체한다 (`apply_feedback_loop.py`가 actual을 회수해 다음 주 ROI를 갱신).

## 리스크와 완화

| # | 리스크 | 영향 | 완화 |
|---|--------|------|------|
| 1 | TLC parquet schema 변경 (연 1~2회 발생) | Silver 적재 실패 | NiFi flow_contract의 Jolt 매핑을 schema-version 키로 분기, Bronze는 raw 보존 |
| 2 | peak season 외삽 오차 | 연말·우천 일자 과대/과소 예측 | calendar feature + 외부 우천 source 보강, conformal prediction interval 도입 |
| 3 | zone lookup 변경 | zone_id 매핑 깨짐 | NiFi flow에서 zone_lookup 30분 broadcast 갱신, Silver에 lookup_version 컬럼 |
| 4 | baseline_capacity 가정 | resource queue 권고 왜곡 | dispatch 팀 월 1회 capacity 실측 갱신, queue에 capacity_source 컬럼 |
| 5 | 기사 공급 가정 (기사 1인 = 3 trip/h) | 추가 기사 권고 신뢰성 | 시간대·요일별 historical productivity로 동적 계수 도입 (Week 4 backlog) |

## 다음 행동

- 파일럿 1주차: feedback loop 가동, zone bias 측정, ROI 가정 갱신
- 파일럿 2~3주차: bias-corrected forecast로 dispatch 운영, dispatch 팀 acceptance 회수
- 파일럿 4주차: 실측 ROI vs 가정 ROI 비교 후 임원 보고
EOF

cat > projects/nyc-tlc-demand/infra/nifi/flow_contract.md << 'EOF'
# NYC TLC Trip Raw — NiFi Flow Contract

## Flow ID
`nyc_tlc_trip_raw_v1`

## 목적
`data/raw/yellow_tripdata_*.parquet` (또는 `.csv`)을 폴링해 한 trip을 한 record로 정규화한 뒤 Kafka 토픽 `portfolio.nyc_tlc.trip_raw`에 publish한다. parquet 컬럼명은 본 contract 안에서 표준 컬럼으로 매핑한다.

## 프로세서 체인

| 순서 | 프로세서 | 핵심 설정 |
|------|----------|----------|
| 1 | ListFile | Input Directory = `/opt/scenario-portfolio/projects/nyc-tlc-demand/data/raw`, File Filter = `yellow_tripdata_.*\.(parquet|csv)`, Polling Interval = 30s |
| 2 | FetchFile | Keep Source File = false |
| 3 | RouteOnAttribute | parquet → ConvertParquetToJson, csv → ConvertRecord |
| 4 | ConvertRecord (csv 분기) | Record Reader = CSVReader (header line 사용), Record Writer = JsonRecordSetWriter |
| 5 | UpdateAttribute | mime.type = application/json, source.file = ${filename}, nifi.ingest_ts = ${now():toISO8601()} |
| 6 | JoltTransformJSON | parquet → 표준 컬럼 매핑 (tpep_pickup_datetime → pickup_ts 등) |
| 7 | SplitJson | JsonPath = `$.*` (한 record씩 분할) |
| 8 | UpdateAttribute | kafka.key = ${trip_id} (없으면 ${uuid()}) |
| 9 | PublishKafkaRecord_2_6 | Kafka Brokers = kafka-1:9092,kafka-2:9092,kafka-3:9092, Topic = portfolio.nyc_tlc.trip_raw, Use Transactions = true, Acks = all |

## Jolt 매핑 (parquet → 표준)

- `tpep_pickup_datetime` → `pickup_ts`
- `tpep_dropoff_datetime` → `dropoff_ts`
- `PULocationID` → `pickup_zone_id`
- `DOLocationID` → `dropoff_zone_id`
- `fare_amount`, `trip_distance` 그대로

## 실패 처리

- ConvertParquet/Record 실패 → `flowfiles/failed/`로 라우팅 + LogAttribute
- PublishKafkaRecord 실패 → 재시도 3회 후 `portfolio.nyc_tlc.dlq` 토픽으로 publish

## 메타데이터

- 모든 record에 `nifi.ingest_ts`, `source.file` 부여
- Bronze job이 두 값을 컬럼으로 끌어올린다

## 컨트롤러 서비스

- CSVReader: Schema Access Strategy = Use String Fields From Header
- JsonRecordSetWriter: Output Grouping = Array
EOF

cat > projects/nyc-tlc-demand/infra/kafka/topic_contract.md << 'EOF'
# NYC TLC Trip — Kafka Topic Contract

## 토픽 명세

| Topic | Partitions | Replication | Cleanup Policy | Retention | Compression |
|-------|-----------|-------------|----------------|-----------|-------------|
| portfolio.nyc_tlc.trip_raw | 6 | 3 | delete | 7d | snappy |
| portfolio.nyc_tlc.trip_validated | 6 | 3 | delete | 14d | snappy |
| portfolio.nyc_tlc.zone_hour_demand | 3 | 3 | delete | 30d | snappy |
| portfolio.nyc_tlc.dlq | 3 | 3 | delete | 30d | snappy |

명명 규칙은 study-data-pipeline의 `<domain>.<entity>.<event>` 패턴(`portfolio.nyc_tlc.trip_raw`)을 따른다.

## 메시지 스키마 (raw, JSON)

```json
{
  "trip_id": "string",
  "pickup_ts": "string (ISO 8601)",
  "dropoff_ts": "string (ISO 8601)",
  "pickup_zone_id": "int",
  "dropoff_zone_id": "int",
  "fare_amount": "float",
  "trip_distance": "float",
  "nifi_ingest_ts": "string (NiFi가 부여)",
  "source_file": "string"
}
```

## 키 정책

- key = `trip_id` (없으면 UUID). zone-hour 집계가 필요한 downstream job은 `pickup_zone_id`로 repartition.

## 토픽 생성 명령

```bash
# study-data-pipeline 스택이 떠 있는 상태에서 실행
for spec in "trip_raw:6:604800000" "trip_validated:6:1209600000" "zone_hour_demand:3:2592000000" "dlq:3:2592000000"; do
  IFS=":" read -r topic parts retention <<< "$spec"
  docker exec -it lab-kafka-1 kafka-topics.sh \
    --bootstrap-server kafka-1:9092 \
    --create --if-not-exists \
    --topic portfolio.nyc_tlc.$topic \
    --partitions $parts --replication-factor 3 \
    --config cleanup.policy=delete \
    --config retention.ms=$retention \
    --config compression.type=snappy
done
```

## 컨슈머 그룹

- flink-validate-nyc-tlc (Flink validation/enrichment job)
- spark-bronze-nyc-tlc (Bronze 적재 job)
- audit-nyc-tlc (감사·검증)

## 검증

```bash
docker exec -it lab-kafka-1 kafka-console-consumer.sh \
  --bootstrap-server kafka-1:9092 \
  --topic portfolio.nyc_tlc.trip_raw \
  --from-beginning --max-messages 5
```

NiFi flow가 정상이면 위 명령에서 5건의 JSON record가 출력된다.
EOF

cat > projects/nyc-tlc-demand/infra/flink/validation_enrichment_contract.md << 'EOF'
# NYC TLC Trip — Flink Validation/Enrichment Contract

## Job Name
`nyc_tlc_trip_validate_enrich_v1`

## 입력

- Source: Kafka topic `portfolio.nyc_tlc.trip_raw`
- Consumer Group: `flink-validate-nyc-tlc`
- Watermark: `pickup_ts` 기준 BoundedOutOfOrderness(30s)

## 검증 규칙

| 규칙 | 조건 | 처리 |
|------|------|------|
| timestamp 유효성 | pickup_ts/dropoff_ts 파싱 가능 | 실패 → DLQ |
| 시간 순서 | dropoff_ts ≥ pickup_ts | 위반 → DLQ |
| 운행 시간 | 1m ≤ duration ≤ 6h | 위반 → DLQ |
| zone 범위 | pickup_zone_id ∈ zone_lookup | 결측 → side output `unknown_zone` (pickup_zone_id = -1) |
| fare | ≥ 0 | 위반 → DLQ |
| distance | > 0 | 위반 → DLQ |
| late-arrival | event_time < watermark - 1h | side output `late_trip_alerts` |

## Enrichment

| 단계 | 내용 |
|------|------|
| zone lookup join | broadcast state로 `taxi_zone_lookup.csv` join → `pickup_zone_name`, `borough` 추가 |
| 시간 파생 | `pickup_hour`, `pickup_dow`, `is_weekend` 컬럼 추가 |
| late flag | `is_late_arrival` boolean 추가 |

## 출력

- 정상 record → Kafka topic `portfolio.nyc_tlc.trip_validated`
- 위반 record → `portfolio.nyc_tlc.dlq`
- 1시간 이상 늦게 도착 → side output `late_trip_alerts`, 별도 metric

## 메트릭

- 처리량 (events/sec)
- DLQ 비율
- 평균 처리 지연 (ingest_ts → validated_ts)
- late-arrival 비율 (시간대별)

## 운영 노트

- zone_lookup은 30분 주기로 broadcast state 갱신
- 5분간 DLQ 비율이 5%를 넘으면 알림
EOF

cat > projects/nyc-tlc-demand/infra/spark/delta_paths.md << 'EOF'
# NYC TLC Trip — Spark/Delta Path Convention

## Lakehouse Root
`/data/lakehouse/scenario-portfolio/nyc-tlc-demand`

## 계층별 경로

| 계층 | 경로 | Partition Keys | Compaction |
|------|------|----------------|------------|
| Bronze | `bronze/trips` | `year`, `month`, `pickup_date` | 일 1회 OPTIMIZE |
| Silver | `silver/trips` | `pickup_date` (z-order: `pickup_zone_id`) | 일 1회 OPTIMIZE + Z-ORDER |
| Gold | `gold/zone_hour_demand` | `demand_date` | 일 1회 OPTIMIZE |
| Features | `features/zone_hour_features` | `demand_date` | 일 1회 OPTIMIZE |
| Forecast | `outputs/demand_forecast` | `forecast_date` | 일 1회 OPTIMIZE |
| Queue | `outputs/resource_plan_queue` | `forecast_date` | 매 적재 시 OPTIMIZE (small files) |

## 적재 정책

- Bronze: append only (raw 보존)
- Silver: MERGE INTO using `(trip_id, pickup_ts)` as key (재처리 시 upsert)
- Gold: overwrite by `demand_date` partition (재계산 시 atomic 교체)
- Features: `demand_date` partition overwrite
- Forecast: append + `(forecast_date, zone_id, pickup_hour, model_name, model_version)`로 dedup
- Queue: 일 단위 overwrite

## VACUUM

- 7일 이전 파일 정리 (`VACUUM ... RETAIN 168 HOURS`)
- Bronze는 30일 (`RETAIN 720 HOURS`) — backfill 대비

## Z-ORDER

- Silver `(pickup_zone_id, pickup_hour)` — zone-hour aggregation 가속
- Gold `(zone_id, pickup_hour)`

## 학습자 노트

- local fallback에서는 위 경로 대신 `data/{bronze,silver,gold,features,outputs}/*.csv`를 사용한다.
- Portfolio path로 옮길 때 동일 파티션 키와 dedup 키를 유지하면 Bronze 재처리 영향이 격리된다.
EOF

cat > projects/nyc-tlc-demand/scripts/apply_feedback_loop.py << 'EOF'
"""NYC TLC Demand Forecast — Feedback Loop

actual_trip_count(없으면 forecast_trip_count + 합성 노이즈)을 회수해
zone-level bias를 계산하고 demand_forecast/resource_plan_queue를 보정한다.

산출물:
- demand_forecast_adjusted.csv
- resource_plan_queue_adjusted.csv
- forecast_bias_log.csv
"""
from __future__ import annotations

import math
import os
import random
from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"
SEED = int(os.environ.get("FEEDBACK_SEED", "13"))


def collect_actuals(forecast: pd.DataFrame) -> pd.DataFrame:
    actuals_path = OUT / "forecast_actuals.csv"
    if actuals_path.exists():
        return pd.read_csv(actuals_path)
    rng = random.Random(SEED)
    sample = forecast.copy()
    base = sample["actual_trip_count"].fillna(sample["forecast_trip_count"])
    sample["actual_trip_count"] = base.apply(
        lambda v: max(0.0, round(float(v) * (1 + rng.uniform(-0.10, 0.10)), 2))
    )
    sample = sample[["zone_id", "forecast_date", "pickup_hour", "actual_trip_count"]].copy()
    sample.to_csv(actuals_path, index=False)
    return sample


def main() -> None:
    forecast = pd.read_csv(OUT / "demand_forecast.csv")
    actuals = collect_actuals(forecast)

    merged = forecast.merge(
        actuals.rename(columns={"actual_trip_count": "actual_observed"}),
        on=["zone_id", "forecast_date", "pickup_hour"],
        how="left",
    )
    merged["actual_observed"] = merged["actual_observed"].fillna(merged["actual_trip_count"])
    merged["zone_bias"] = merged["actual_observed"] - merged["forecast_trip_count"]

    zone_bias = (
        merged.groupby("zone_id", as_index=False)["zone_bias"]
        .mean()
        .rename(columns={"zone_bias": "zone_bias_mean"})
    )
    adjusted = merged.merge(zone_bias, on="zone_id", how="left")
    adjusted["forecast_trip_count_adjusted"] = (
        adjusted["forecast_trip_count"] + adjusted["zone_bias_mean"]
    ).clip(lower=0).round(2)

    adjusted_out = adjusted[
        ["zone_id", "forecast_date", "pickup_hour",
         "forecast_trip_count", "forecast_trip_count_adjusted",
         "actual_observed", "zone_bias_mean", "model_name", "model_version", "mlflow_run_id"]
    ].copy()
    adjusted_out.to_csv(OUT / "demand_forecast_adjusted.csv", index=False)

    q = adjusted.copy()
    q["forecast_trip_count"] = q["forecast_trip_count_adjusted"]
    q["baseline_capacity"] = (q["forecast_trip_count"] * 0.82).round(2)
    q["resource_gap"] = (q["forecast_trip_count"] - q["baseline_capacity"]).clip(lower=0)
    q["recommended_extra_drivers"] = q["resource_gap"].apply(lambda x: int(math.ceil(float(x) / 3)))
    max_forecast = max(q["forecast_trip_count"].max(), 1)
    max_gap = max(q["resource_gap"].max(), 1)
    q["priority_score"] = (q["forecast_trip_count"] / max_forecast) * 0.45 + (q["resource_gap"] / max_gap) * 0.55
    q["risk_level"] = pd.cut(q["priority_score"], bins=[-1, 0.55, 0.75, 2], labels=["LOW", "MEDIUM", "HIGH"]).astype(str)
    q = q.sort_values("priority_score", ascending=False).reset_index(drop=True)
    q["priority_rank"] = q.index + 1
    q["reason"] = q.apply(
        lambda r: f"adjusted forecast {r.forecast_trip_count:.1f} (zone_bias {r.zone_bias_mean:+.2f}) vs capacity {r.baseline_capacity:.1f}",
        axis=1,
    )
    cols = ["priority_rank", "zone_id", "forecast_date", "pickup_hour",
            "forecast_trip_count", "baseline_capacity", "recommended_extra_drivers",
            "risk_level", "reason", "zone_bias_mean"]
    q[cols].to_csv(OUT / "resource_plan_queue_adjusted.csv", index=False)

    log_row = {
        "run_id": datetime.utcnow().strftime("%Y%m%dT%H%M%SZ"),
        "feedback_count": int(len(actuals)),
        "zone_count": int(zone_bias["zone_id"].nunique()),
        "mean_bias": round(float(zone_bias["zone_bias_mean"].mean()), 4),
        "abs_mean_bias": round(float(zone_bias["zone_bias_mean"].abs().mean()), 4),
        "max_bias_zone": int(zone_bias.loc[zone_bias["zone_bias_mean"].abs().idxmax(), "zone_id"]),
        "next_run_note": "Top 20 priority_rank를 다음 dispatch 회의에 노출",
    }
    log_path = OUT / "forecast_bias_log.csv"
    if log_path.exists():
        pd.concat([pd.read_csv(log_path), pd.DataFrame([log_row])], ignore_index=True).to_csv(log_path, index=False)
    else:
        pd.DataFrame([log_row]).to_csv(log_path, index=False)
    print(f"feedback loop run_id={log_row['run_id']} mean_bias={log_row['mean_bias']} zones={log_row['zone_count']}")


if __name__ == "__main__":
    main()
EOF
```

#### A-2. 데이터 파이프라인과 MLflow 스크립트

```bash
cat > projects/nyc-tlc-demand/scripts/download_dataset.py << 'EOF'
from __future__ import annotations

import os
import urllib.request
from pathlib import Path
from urllib.error import URLError, HTTPError

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw"
RAW.mkdir(parents=True, exist_ok=True)

# 학습자가 NYC_TLC_YEAR_MONTH 환경변수로 다른 월을 지정할 수 있다.
DEFAULT_YEAR_MONTH = "2024-01"
TLC_URL_TEMPLATE = "https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_{ym}.parquet"
ZONE_LOOKUP_URL = "https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv"


def main() -> None:
    ym = os.environ.get("NYC_TLC_YEAR_MONTH", DEFAULT_YEAR_MONTH)
    parquet_path = RAW / f"yellow_tripdata_{ym}.parquet"
    zone_path = RAW / "taxi_zone_lookup.csv"

    attempts = []
    for url, dst in [(TLC_URL_TEMPLATE.format(ym=ym), parquet_path), (ZONE_LOOKUP_URL, zone_path)]:
        if dst.exists():
            attempts.append(f"skip (exists): {dst.name}")
            continue
        try:
            urllib.request.urlretrieve(url, dst)
            attempts.append(f"downloaded: {dst.name}")
        except (URLError, HTTPError, TimeoutError) as exc:
            attempts.append(f"failed: {dst.name} ({exc})")

    note = """# NYC TLC Dataset Placement

Official source: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
Parquet template: https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_YYYY-MM.parquet
Zone lookup    : https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv

Recommended starter month: 2024-01 (override via NYC_TLC_YEAR_MONTH env var).

Recommended local placement:

- projects/nyc-tlc-demand/data/raw/yellow_tripdata_YYYY-MM.parquet
- projects/nyc-tlc-demand/data/raw/taxi_zone_lookup.csv

Required column mapping (handled in build_bronze.py / ingest_raw.py):

- tpep_pickup_datetime  -> pickup_ts
- tpep_dropoff_datetime -> dropoff_ts
- PULocationID          -> pickup_zone_id
- DOLocationID          -> dropoff_zone_id
- fare_amount           -> fare_amount
- trip_distance         -> trip_distance

If automatic download is blocked (CDN/firewall), place the files manually under data/raw/
and rerun ingest_raw.py. If both files are missing, ingest_raw.py creates a deterministic
synthetic sample so the learning flow can continue.
"""
    (RAW / "README.txt").write_text(note, encoding="utf-8")
    for line in attempts:
        print(line)
    print("dataset placement note written. Run ingest_raw.py next.")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/scripts/ingest_raw.py << 'EOF'
from __future__ import annotations

import json
import random
from datetime import datetime, timedelta
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw"
RAW.mkdir(parents=True, exist_ok=True)


def synthetic_trips(path: Path) -> pd.DataFrame:
    random.seed(42)
    rows = []
    zones = [161, 162, 230, 138, 236, 237]
    start = datetime(2025, 1, 1)
    trip_id = 1
    for day in range(21):
        for hour in range(24):
            for zone in zones:
                base = 5 + (hour in [8, 9, 17, 18, 19]) * 10 + (zone in [161, 230]) * 4
                demand = base + random.randint(0, 6)
                for _ in range(demand):
                    pickup = start + timedelta(days=day, hours=hour, minutes=random.randint(0, 59))
                    duration = random.randint(6, 45)
                    rows.append(
                        {
                            "trip_id": f"TRIP-{trip_id:07d}",
                            "pickup_ts": pickup.isoformat(sep=" "),
                            "dropoff_ts": (pickup + timedelta(minutes=duration)).isoformat(sep=" "),
                            "pickup_zone_id": zone,
                            "dropoff_zone_id": random.choice(zones),
                            "fare_amount": round(random.uniform(9, 55), 2),
                            "trip_distance": round(random.uniform(0.8, 12.0), 2),
                        }
                    )
                    trip_id += 1
    df = pd.DataFrame(rows)
    df.to_csv(path, index=False)
    return df


def main() -> None:
    candidates = sorted(RAW.glob("yellow_tripdata_*.parquet")) + sorted(RAW.glob("yellow_tripdata_*.csv"))
    if candidates:
        path = candidates[0]
        df = pd.read_parquet(path) if path.suffix == ".parquet" else pd.read_csv(path)
        source = path.name
    else:
        path = RAW / "trips_sample.csv"
        df = synthetic_trips(path)
        source = path.name

    profile = {
        "source_file": source,
        "row_count": int(len(df)),
        "columns": list(df.columns),
        "generated_at": datetime.utcnow().isoformat() + "Z",
    }
    (RAW / "raw_profile.json").write_text(json.dumps(profile, indent=2), encoding="utf-8")
    print(f"raw ready: {source} rows={len(df):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/scripts/build_bronze.py << 'EOF'
from __future__ import annotations

from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw"
BRONZE = BASE / "data" / "bronze"
BRONZE.mkdir(parents=True, exist_ok=True)


def main() -> None:
    path = RAW / "trips_sample.csv"
    if not path.exists():
        raise SystemExit("raw trips not found. run ingest_raw.py first")
    df = pd.read_csv(path)
    df["load_id"] = datetime.utcnow().strftime("%Y%m%d%H%M%S")
    df["loaded_at"] = datetime.utcnow().isoformat() + "Z"
    df["source_file"] = path.name
    out = BRONZE / "bronze_trips.csv"
    df.to_csv(out, index=False)
    print(f"bronze written: {out} rows={len(df):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/scripts/build_silver.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
BRONZE = BASE / "data" / "bronze" / "bronze_trips.csv"
SILVER = BASE / "data" / "silver"
SILVER.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(BRONZE)
    df["pickup_ts"] = pd.to_datetime(df["pickup_ts"], errors="coerce")
    df["dropoff_ts"] = pd.to_datetime(df["dropoff_ts"], errors="coerce")
    df["duration_min"] = (df["dropoff_ts"] - df["pickup_ts"]).dt.total_seconds() / 60
    df["pickup_zone_id"] = pd.to_numeric(df["pickup_zone_id"], errors="coerce")
    df["fare_amount"] = pd.to_numeric(df["fare_amount"], errors="coerce")
    df["trip_distance"] = pd.to_numeric(df["trip_distance"], errors="coerce")
    clean = df[
        df["pickup_ts"].notna()
        & df["dropoff_ts"].notna()
        & (df["dropoff_ts"] >= df["pickup_ts"])
        & df["pickup_zone_id"].notna()
        & df["duration_min"].between(1, 360)
        & (df["fare_amount"] >= 0)
        & (df["trip_distance"] > 0)
    ].copy()
    clean["pickup_zone_id"] = clean["pickup_zone_id"].astype(int)
    out = SILVER / "silver_trips.csv"
    clean.to_csv(out, index=False)
    print(f"silver written: {out} rows={len(clean):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/scripts/build_gold.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
SILVER = BASE / "data" / "silver" / "silver_trips.csv"
GOLD = BASE / "data" / "gold"
GOLD.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(SILVER, parse_dates=["pickup_ts"])
    df["demand_date"] = df["pickup_ts"].dt.date
    df["pickup_hour"] = df["pickup_ts"].dt.hour
    mart = (
        df.groupby(["pickup_zone_id", "demand_date", "pickup_hour"], as_index=False)
        .agg(trip_count=("trip_id", "count"), avg_fare=("fare_amount", "mean"), avg_distance=("trip_distance", "mean"))
        .rename(columns={"pickup_zone_id": "zone_id"})
    )
    mart["avg_fare"] = mart["avg_fare"].round(2)
    mart["avg_distance"] = mart["avg_distance"].round(2)
    out = GOLD / "zone_hour_demand.csv"
    mart.to_csv(out, index=False)
    print(f"gold written: {out} rows={len(mart):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/scripts/build_features.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
GOLD = BASE / "data" / "gold" / "zone_hour_demand.csv"
FEATURES = BASE / "data" / "features"
FEATURES.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(GOLD)
    df["forecast_target_ts"] = pd.to_datetime(df["demand_date"]) + pd.to_timedelta(df["pickup_hour"], unit="h")
    frames = []
    for zone_id, group in df.sort_values("forecast_target_ts").groupby("zone_id"):
        g = group.copy()
        full_idx = pd.date_range(g["forecast_target_ts"].min(), g["forecast_target_ts"].max(), freq="h")
        g = g.set_index("forecast_target_ts").reindex(full_idx)
        g.index.name = "forecast_target_ts"
        g["zone_id"] = zone_id
        g["trip_count"] = g["trip_count"].fillna(0)
        g["avg_fare"] = g["avg_fare"].ffill().fillna(0)
        g["avg_distance"] = g["avg_distance"].ffill().fillna(0)
        g["lag_1h"] = g["trip_count"].shift(1)
        g["lag_24h"] = g["trip_count"].shift(24)
        g["rolling_3h"] = g["trip_count"].shift(1).rolling(3).mean()
        g["rolling_24h"] = g["trip_count"].shift(1).rolling(24).mean()
        g["hour"] = g.index.hour
        g["dow"] = g.index.dayofweek
        g["is_weekend"] = g["dow"].isin([5, 6]).astype(int)
        g["actual_trip_count"] = g["trip_count"]
        g["feature_window_end"] = g.index - pd.Timedelta(hours=1)
        frames.append(g.reset_index())
    features = pd.concat(frames, ignore_index=True).dropna(subset=["lag_1h", "lag_24h", "rolling_3h", "rolling_24h"])
    out = FEATURES / "zone_hour_features.csv"
    features.to_csv(out, index=False)
    print(f"features written: {out} rows={len(features):,}")


if __name__ == "__main__":
    main()
EOF
```

```bash
cat > projects/nyc-tlc-demand/scripts/train_forecast_baseline.py << 'EOF'
from __future__ import annotations

import json
import math
import os
from datetime import datetime
from pathlib import Path

import joblib
import mlflow
import mlflow.sklearn
import pandas as pd
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error

BASE = Path(__file__).resolve().parents[1]
FEATURES = BASE / "data" / "features" / "zone_hour_features.csv"
OUT = BASE / "data" / "outputs"
OUT.mkdir(parents=True, exist_ok=True)

FEATURE_COLS = ["zone_id", "lag_1h", "lag_24h", "rolling_3h", "rolling_24h", "hour", "dow", "is_weekend"]
EXPERIMENT = "week2_nyc_tlc_demand_forecast"
REGISTERED_MODEL = "portfolio_nyc_tlc_demand_forecast"


def mape(actual: pd.Series, pred: pd.Series) -> float:
    mask = actual != 0
    return float((abs(actual[mask] - pred[mask]) / actual[mask]).mean()) if mask.any() else 0.0


def peak_under_forecast_rate(actual: pd.Series, pred: pd.Series) -> float:
    threshold = actual.quantile(0.8)
    peak = actual >= threshold
    return float((pred[peak] < actual[peak]).mean()) if peak.any() else 0.0


def main() -> None:
    df = pd.read_csv(FEATURES, parse_dates=["forecast_target_ts", "feature_window_end"])
    cutoff = df["forecast_target_ts"].quantile(0.8)
    train = df[df["forecast_target_ts"] <= cutoff]
    eval_df = df[df["forecast_target_ts"] > cutoff]
    model = RandomForestRegressor(n_estimators=80, random_state=42, min_samples_leaf=3)
    model.fit(train[FEATURE_COLS], train["actual_trip_count"])
    pred = pd.Series(model.predict(eval_df[FEATURE_COLS]), index=eval_df.index).clip(lower=0)
    version = datetime.utcnow().strftime("%Y%m%d-%H%M%S")
    metrics = {
        "mae": float(mean_absolute_error(eval_df["actual_trip_count"], pred)),
        "rmse": float(math.sqrt(mean_squared_error(eval_df["actual_trip_count"], pred))),
        "mape": mape(eval_df["actual_trip_count"], pred),
        "weighted_mape": float(abs(eval_df["actual_trip_count"] - pred).sum() / max(eval_df["actual_trip_count"].sum(), 1)),
        "peak_under_forecast_rate": peak_under_forecast_rate(eval_df["actual_trip_count"], pred),
    }
    forecast = eval_df[["zone_id", "forecast_target_ts", "actual_trip_count"]].copy()
    forecast["forecast_date"] = forecast["forecast_target_ts"].dt.date.astype(str)
    forecast["pickup_hour"] = forecast["forecast_target_ts"].dt.hour
    forecast["forecast_trip_count"] = pred.round(2)
    forecast["error"] = (forecast["actual_trip_count"] - forecast["forecast_trip_count"]).round(2)
    forecast["model_name"] = REGISTERED_MODEL
    forecast["model_version"] = version
    pd.DataFrame([metrics]).to_csv(OUT / "demand_forecast_metrics.csv", index=False)
    joblib.dump({"model": model, "feature_columns": FEATURE_COLS, "model_version": version}, OUT / "forecast_model.pkl")
    (OUT / "feature_columns.json").write_text(json.dumps(FEATURE_COLS, indent=2), encoding="utf-8")

    mlflow.set_tracking_uri(os.environ.get("MLFLOW_TRACKING_URI", f"file:{(BASE / 'mlruns').resolve()}"))
    mlflow.set_experiment(EXPERIMENT)
    with mlflow.start_run(run_name=f"nyc-tlc-demand-{version}") as run:
        # mlflow run_id를 forecast/CSV·DDL과 일관되게 기록한 뒤 적재한다.
        forecast["mlflow_run_id"] = run.info.run_id
        forecast = forecast[
            ["zone_id", "forecast_date", "pickup_hour", "forecast_trip_count",
             "actual_trip_count", "error", "model_name", "model_version", "mlflow_run_id"]
        ]
        forecast.to_csv(OUT / "demand_forecast.csv", index=False)

        report_md = OUT / "demand_forecast_report.md"
        report_md.write_text(
            "# NYC TLC Demand Forecast Evaluation\n\n"
            f"- experiment: {EXPERIMENT}\n"
            f"- registered_model: {REGISTERED_MODEL}\n"
            f"- model_version: {version}\n"
            f"- mlflow_run_id: {run.info.run_id}\n\n"
            "| metric | value |\n|--------|-------|\n"
            + "\n".join(f"| {k} | {v:.4f} |" for k, v in metrics.items()) + "\n",
            encoding="utf-8",
        )

        mlflow.log_params({"feature_set": "zone_hour_features_v1", "model_type": "RandomForestRegressor", "forecast_horizon_hours": 24})
        mlflow.log_metrics(metrics)
        mlflow.log_artifact(str(OUT / "demand_forecast_metrics.csv"))
        mlflow.log_artifact(str(OUT / "feature_columns.json"))
        mlflow.log_artifact(str(report_md))
        try:
            # file-store tracking에서는 model registry가 비활성이므로 실패 시 비등록 폴백.
            mlflow.sklearn.log_model(
                sk_model=model,
                artifact_path="model",
                registered_model_name=REGISTERED_MODEL,
            )
            registered = True
        except Exception as exc:
            print(f"model registry registration skipped: {exc}")
            mlflow.sklearn.log_model(sk_model=model, artifact_path="model")
            registered = False

        summary = {
            "experiment_name": EXPERIMENT,
            "registered_model_name": REGISTERED_MODEL if registered else None,
            "run_id": run.info.run_id,
            "model_version": version,
            "feature_set": "zone_hour_features_v1",
            "forecast_horizon_hours": 24,
            "metrics": metrics,
        }
    (OUT / "mlflow_run_summary.json").write_text(json.dumps(summary, indent=2), encoding="utf-8")
    print(f"forecast trained model_version={version} metrics={metrics}")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/scripts/build_resource_plan_queue.py << 'EOF'
from __future__ import annotations

import math
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"


def main() -> None:
    df = pd.read_csv(OUT / "demand_forecast.csv")
    df["baseline_capacity"] = (df["forecast_trip_count"] * 0.82).round(2)
    df["resource_gap"] = (df["forecast_trip_count"] - df["baseline_capacity"]).clip(lower=0)
    df["recommended_extra_drivers"] = df["resource_gap"].apply(lambda x: int(math.ceil(x / 3)))
    max_forecast = max(df["forecast_trip_count"].max(), 1)
    max_gap = max(df["resource_gap"].max(), 1)
    df["priority_score"] = (df["forecast_trip_count"] / max_forecast) * 0.45 + (df["resource_gap"] / max_gap) * 0.55
    df["risk_level"] = pd.cut(df["priority_score"], bins=[-1, 0.55, 0.75, 2], labels=["LOW", "MEDIUM", "HIGH"]).astype(str)
    df = df.sort_values("priority_score", ascending=False).reset_index(drop=True)
    df["priority_rank"] = df.index + 1
    df["reason"] = df.apply(lambda r: f"forecast {r.forecast_trip_count:.1f} trips vs capacity {r.baseline_capacity:.1f}", axis=1)
    cols = ["priority_rank", "zone_id", "forecast_date", "pickup_hour", "forecast_trip_count", "baseline_capacity", "recommended_extra_drivers", "risk_level", "reason"]
    df[cols].to_csv(OUT / "resource_plan_queue.csv", index=False)
    print(f"resource queue written rows={len(df):,}")


if __name__ == "__main__":
    main()
EOF
```

#### A-3. Serving, 검증, 리포트, Airflow 파일

```bash
cat > projects/nyc-tlc-demand/scripts/load_serving_tables.py << 'EOF'
from __future__ import annotations

import os
from pathlib import Path

import pandas as pd
from sqlalchemy import create_engine, text

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"
GOLD = BASE / "data" / "gold"
DDL = BASE / "infra" / "postgres" / "serving_schema.sql"


def main() -> None:
    url = os.environ.get("DATABASE_URL", "postgresql+psycopg2://portfolio:portfolio@localhost:15432/portfolio")
    try:
        engine = create_engine(url)
        with engine.begin() as conn:
            conn.execute(text(DDL.read_text(encoding="utf-8")))
            for table, csv_path in [
                ("zone_hour_demand", GOLD / "zone_hour_demand.csv"),
                ("demand_forecast", OUT / "demand_forecast.csv"),
                ("resource_plan_queue", OUT / "resource_plan_queue.csv"),
            ]:
                # 두 번째 실행에서 PRIMARY KEY 충돌이 나지 않도록 적재 전 비운다.
                conn.execute(text(f"TRUNCATE TABLE portfolio_nyc_tlc.{table}"))
                pd.read_csv(csv_path).to_sql(
                    table, conn, schema="portfolio_nyc_tlc",
                    if_exists="append", index=False, method="multi",
                )
        print("postgres serving tables loaded")
    except Exception as exc:
        print(f"postgres load skipped: {exc}")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/scripts/warm_redis_cache.py << 'EOF'
from __future__ import annotations

import json
import os
from pathlib import Path

import pandas as pd
import redis

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"


def main() -> None:
    try:
        client = redis.Redis(host=os.environ.get("REDIS_HOST", "localhost"), port=int(os.environ.get("REDIS_PORT", "16379")), decode_responses=True)
        client.ping()
        forecast = pd.read_csv(OUT / "demand_forecast.csv")
        for row in forecast.to_dict(orient="records"):
            key = f"nyc:forecast:{int(row['zone_id'])}:{row['forecast_date']}:{int(row['pickup_hour'])}"
            client.set(key, json.dumps(row, ensure_ascii=False), ex=86400)
        queue = pd.read_csv(OUT / "resource_plan_queue.csv")
        for date, group in queue.groupby("forecast_date"):
            client.set(f"nyc:resource_plan:{date}", group.to_json(orient="records", force_ascii=False), ex=86400)
        print("redis cache warmed")
    except Exception as exc:
        print(f"redis warm skipped: {exc}")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/scripts/generate_report_inputs.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"
DOCS = BASE / "docs"


def main() -> None:
    metrics = pd.read_csv(OUT / "demand_forecast_metrics.csv").iloc[0].to_dict()
    queue = pd.read_csv(OUT / "resource_plan_queue.csv").head(10)
    report = f"""# Dispatch Resource Report

## Forecast Quality

| Metric | Value |
|--------|-------|
| MAE | {metrics['mae']:.3f} |
| RMSE | {metrics['rmse']:.3f} |
| MAPE | {metrics['mape']:.3f} |
| Peak under-forecast rate | {metrics['peak_under_forecast_rate']:.3f} |

## Top Resource Actions

{queue.to_markdown(index=False)}

## Interpretation

The model output is translated into a dispatch queue. Operations should review HIGH risk zone-hour rows first and compare recommended extra drivers with available supply.
"""
    (DOCS / "dispatch_resource_report.md").write_text(report, encoding="utf-8")
    print("dispatch report written")


if __name__ == "__main__":
    main()
EOF

cat > projects/nyc-tlc-demand/infra/postgres/serving_schema.sql << 'EOF'
CREATE SCHEMA IF NOT EXISTS portfolio_nyc_tlc;

CREATE TABLE IF NOT EXISTS portfolio_nyc_tlc.zone_hour_demand (
    zone_id INTEGER NOT NULL,
    demand_date DATE NOT NULL,
    pickup_hour INTEGER NOT NULL,
    trip_count INTEGER NOT NULL,
    avg_fare NUMERIC(12, 2),
    avg_distance NUMERIC(12, 2),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (zone_id, demand_date, pickup_hour)
);

CREATE TABLE IF NOT EXISTS portfolio_nyc_tlc.demand_forecast (
    zone_id INTEGER NOT NULL,
    forecast_date DATE NOT NULL,
    pickup_hour INTEGER NOT NULL,
    forecast_trip_count NUMERIC(12, 2) NOT NULL,
    actual_trip_count NUMERIC(12, 2),
    error NUMERIC(12, 2),
    model_name VARCHAR(80) NOT NULL,
    model_version VARCHAR(80) NOT NULL,
    mlflow_run_id VARCHAR(80),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (zone_id, forecast_date, pickup_hour, model_name, model_version)
);

CREATE TABLE IF NOT EXISTS portfolio_nyc_tlc.resource_plan_queue (
    priority_rank INTEGER NOT NULL,
    zone_id INTEGER NOT NULL,
    forecast_date DATE NOT NULL,
    pickup_hour INTEGER NOT NULL,
    forecast_trip_count NUMERIC(12, 2),
    baseline_capacity NUMERIC(12, 2),
    recommended_extra_drivers INTEGER NOT NULL,
    risk_level VARCHAR(20) NOT NULL,
    reason TEXT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (zone_id, forecast_date, pickup_hour)
);
EOF

cat > projects/nyc-tlc-demand/infra/api/app.py << 'EOF'
from __future__ import annotations

import json
import os
from pathlib import Path

import pandas as pd
import redis
from fastapi import FastAPI, HTTPException
from sqlalchemy import create_engine, text

APP_ROOT = Path(__file__).resolve().parents[2]
OUT = APP_ROOT / "data" / "outputs"
app = FastAPI(title="Week 2 NYC TLC Demand API", version="0.1.0")


def redis_client():
    return redis.Redis(host=os.getenv("REDIS_HOST", "redis"), port=int(os.getenv("REDIS_PORT", "6379")), decode_responses=True)


def db_engine():
    url = os.getenv("DATABASE_URL") or (
        f"postgresql+psycopg2://{os.getenv('POSTGRES_USER', 'portfolio')}:{os.getenv('POSTGRES_PASSWORD', 'portfolio')}"
        f"@{os.getenv('POSTGRES_HOST', 'postgres')}:{os.getenv('POSTGRES_PORT', '5432')}/{os.getenv('POSTGRES_DB', 'portfolio')}"
    )
    return create_engine(url)


@app.get("/health")
def health() -> dict[str, object]:
    return {"status": "ok", "service": "nyc-tlc-demand"}


@app.get("/nyc/forecast")
def forecast(zone_id: int, date: str, hour: int) -> dict[str, object]:
    key = f"nyc:forecast:{zone_id}:{date}:{hour}"
    try:
        cached = redis_client().get(key)
        if cached:
            return {"source": "redis", "data": json.loads(cached)}
    except Exception:
        pass
    try:
        with db_engine().begin() as conn:
            row = conn.execute(
                text("SELECT * FROM portfolio_nyc_tlc.demand_forecast WHERE zone_id=:z AND forecast_date=:d AND pickup_hour=:h LIMIT 1"),
                {"z": zone_id, "d": date, "h": hour},
            ).mappings().first()
            if row:
                return {"source": "postgres", "data": dict(row)}
    except Exception:
        pass
    path = OUT / "demand_forecast.csv"
    if path.exists():
        df = pd.read_csv(path)
        hit = df[(df.zone_id == zone_id) & (df.forecast_date.astype(str) == date) & (df.pickup_hour == hour)]
        if not hit.empty:
            return {"source": "csv", "data": hit.iloc[0].to_dict()}
    raise HTTPException(status_code=404, detail="forecast not found")


@app.get("/nyc/resource-plan")
def resource_plan(date: str) -> dict[str, object]:
    key = f"nyc:resource_plan:{date}"
    try:
        cached = redis_client().get(key)
        if cached:
            return {"source": "redis", "data": json.loads(cached)}
    except Exception:
        pass
    path = OUT / "resource_plan_queue.csv"
    if path.exists():
        df = pd.read_csv(path)
        rows = df[df.forecast_date.astype(str) == date].head(50).to_dict(orient="records")
        return {"source": "csv", "data": rows}
    raise HTTPException(status_code=404, detail="resource plan not found")
EOF

cat > projects/nyc-tlc-demand/infra/api/Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir fastapi "uvicorn[standard]" pandas sqlalchemy psycopg2-binary redis
# build context는 프로젝트 루트(docker-compose context: ../..)이므로
# infra/api와 data만 명시적으로 복사한다.
COPY infra/api /app/infra/api
COPY data      /app/data
ENV PYTHONPATH=/app
CMD ["uvicorn", "infra.api.app:app", "--host", "0.0.0.0", "--port", "8000"]
EOF

cat > projects/nyc-tlc-demand/infra/api/docker-compose.nyc-api.yml << 'EOF'
services:
  nyc-api:
    build:
      context: ../..
      dockerfile: infra/api/Dockerfile
    ports:
      - "8101:8000"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_DB: portfolio
      POSTGRES_USER: portfolio
      POSTGRES_PASSWORD: portfolio
      REDIS_HOST: redis
    depends_on:
      - postgres
      - redis
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: portfolio
      POSTGRES_USER: portfolio
      POSTGRES_PASSWORD: portfolio
    ports:
      - "15432:5432"
  redis:
    image: redis:7
    ports:
      - "16379:6379"
EOF
```

```bash
cat > projects/nyc-tlc-demand/verify/verify_raw_profile.py << 'EOF'
from pathlib import Path
import json

path = Path(__file__).resolve().parents[1] / "data" / "raw" / "raw_profile.json"
profile = json.loads(path.read_text(encoding="utf-8"))
assert profile["row_count"] > 0
assert "trip_id" in profile["columns"]
print("raw profile OK")
EOF

cat > projects/nyc-tlc-demand/verify/verify_silver_quality.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "silver" / "silver_trips.csv")
assert len(df) > 0
assert df["pickup_zone_id"].notna().all()
assert (df["fare_amount"] >= 0).all()
assert (df["trip_distance"] > 0).all()
print("silver quality OK")
EOF

cat > projects/nyc-tlc-demand/verify/verify_zone_hour_mart.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "gold" / "zone_hour_demand.csv")
assert not df.duplicated(["zone_id", "demand_date", "pickup_hour"]).any()
assert (df["trip_count"] >= 0).all()
print("zone-hour mart OK")
EOF

cat > projects/nyc-tlc-demand/verify/verify_feature_leakage.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "features" / "zone_hour_features.csv", parse_dates=["forecast_target_ts", "feature_window_end"])
assert (df["feature_window_end"] < df["forecast_target_ts"]).all()
for forbidden in ["future_trip_count", "next_trip_count"]:
    assert forbidden not in df.columns
print("feature leakage OK")
EOF

cat > projects/nyc-tlc-demand/verify/verify_mlflow_run.py << 'EOF'
from pathlib import Path
import json

summary = json.loads((Path(__file__).resolve().parents[1] / "data" / "outputs" / "mlflow_run_summary.json").read_text(encoding="utf-8"))
assert summary["experiment_name"] == "week2_nyc_tlc_demand_forecast"
assert summary["run_id"]
assert "mae" in summary["metrics"]
print("mlflow summary OK")
EOF

cat > projects/nyc-tlc-demand/verify/verify_forecast_outputs.py << 'EOF'
from pathlib import Path
import pandas as pd

base = Path(__file__).resolve().parents[1] / "data" / "outputs"
forecast = pd.read_csv(base / "demand_forecast.csv")
queue = pd.read_csv(base / "resource_plan_queue.csv")
assert len(forecast) > 0
assert len(queue) > 0
assert (forecast["forecast_trip_count"] >= 0).all()
assert queue["priority_rank"].is_monotonic_increasing
print("forecast outputs OK")
EOF

cat > projects/nyc-tlc-demand/verify/verify_serving_postgres.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "outputs" / "demand_forecast.csv")
assert len(df) > 0
print("postgres serving fallback OK")
EOF

cat > projects/nyc-tlc-demand/verify/verify_serving_redis.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "outputs" / "resource_plan_queue.csv")
assert "risk_level" in df.columns
print("redis serving fallback OK")
EOF

cat > projects/nyc-tlc-demand/infra/airflow/nyc_tlc_week2_dag.py << 'EOF'
from __future__ import annotations

from datetime import datetime

try:
    from airflow import DAG
    from airflow.operators.bash import BashOperator
except Exception:
    DAG = None

COMMANDS = [
    "python projects/nyc-tlc-demand/scripts/ingest_raw.py",
    "python projects/nyc-tlc-demand/scripts/build_bronze.py",
    "python projects/nyc-tlc-demand/scripts/build_silver.py",
    "python projects/nyc-tlc-demand/scripts/build_gold.py",
    "python projects/nyc-tlc-demand/scripts/build_features.py",
    "python projects/nyc-tlc-demand/scripts/train_forecast_baseline.py",
    "python projects/nyc-tlc-demand/scripts/build_resource_plan_queue.py",
    "python projects/nyc-tlc-demand/scripts/load_serving_tables.py",
    "python projects/nyc-tlc-demand/scripts/warm_redis_cache.py",
    "python projects/nyc-tlc-demand/scripts/generate_report_inputs.py",
]

if DAG:
    with DAG("week2_nyc_tlc_demand", start_date=datetime(2026, 5, 1), schedule=None, catchup=False) as dag:
        prev = None
        for i, command in enumerate(COMMANDS, 1):
            task = BashOperator(task_id=f"step_{i:02d}", bash_command=command)
            if prev:
                prev >> task
            prev = task


if __name__ == "__main__":
    assert COMMANDS[-1].endswith("generate_report_inputs.py")
    print("nyc dag validation OK")
EOF
```

## 시나리오 2: Logistics Forecasting & Capacity Planning (Day 4 ~ Day 6)

예제 데이터셋: Korea Post 지역 택배 물량 공개 데이터 또는 synthetic regional parcel sample

### 학습 목표

- 대용량 공개 데이터셋을 sample-first로 다루고 portfolio infrastructure로 확장하는 방법을 익힌다.
- raw, Bronze, Silver, Gold, Features, Forecast, Serving 계층을 분리한다.
- 시간 기반 분할과 leakage control을 forecast 모델에 적용한다.
- MLflow로 forecast experiment, metric, artifact, model lineage를 기록한다.
- PostgreSQL에는 조회 가능한 운영 테이블을 적재하고 Redis에는 빠른 조회용 캐시를 구성한다.
- FastAPI를 Docker Compose 안에서 실행해 운영자가 forecast와 resource plan을 조회하게 한다.
- Airflow DAG 초안으로 재처리, backfill, 정기 재학습 경계를 설명한다.
- 최종 리포트에서 forecast 수치를 인력, 차량, 거점, SLA 의사결정으로 해석한다.

### 산출물 목록

| 구분 | 산출물 | 폴더 위치 | 목적 |
|------|--------|-----------|------|
| 기본 파일 | `README.md` | `projects/korea-post-parcel/` | 시나리오 한 줄 설명 + 실행 명령 |
| 의존성 | `requirements.txt` | `projects/korea-post-parcel/` | 시나리오 단위 환경 재현 |
| 고객 뷰 | `customer_view.md` | `projects/korea-post-parcel/docs/` | 임원·운영자 발화 원문 |
| 실행 프레임 | `project_brief.md` | `projects/korea-post-parcel/docs/` | 요구를 물류 계획 과제로 변환 |
| 제안서 | `proposal.md` | `projects/korea-post-parcel/docs/` | AS-IS, TO-BE, 4주 도입 로드맵 |
| 개념설계 | `concept_design.md` | `projects/korea-post-parcel/docs/` | 아키텍처, 스키마, 품질, ML, serving 설계 |
| 데이터 입수 메모 | `public_data_mapping.md` | `projects/korea-post-parcel/docs/` | 공공데이터 필드와 fallback 매핑 |
| Raw sample | `parcel_volume_raw.csv` | `projects/korea-post-parcel/data/raw/` | 공개 파일 또는 신데틱 fallback |
| Bronze | `bronze_parcel_volume.csv` | `projects/korea-post-parcel/data/bronze/` | 원천 보존과 load metadata |
| Silver | `silver_parcel_volume.csv` | `projects/korea-post-parcel/data/silver/` | 지역, 우편번호, 월, 물량 표준화 |
| Gold | `regional_monthly_volume.csv` | `projects/korea-post-parcel/data/gold/` | region-month 물량 mart |
| Features | `regional_forecast_features.csv` | `projects/korea-post-parcel/data/features/` | forecast 학습 입력 |
| Forecast | `regional_delivery_forecast.csv` | `projects/korea-post-parcel/data/outputs/` | 지역-월 물량 예측 |
| Capacity queue | `capacity_plan_queue.csv` | `projects/korea-post-parcel/data/outputs/` | 증원/차량/거점 우선순위 |
| Metrics | `regional_forecast_metrics.csv` | `projects/korea-post-parcel/data/outputs/` | MAE, RMSE, MAPE, weighted MAPE |
| Model | `forecast_model.pkl` | `projects/korea-post-parcel/data/outputs/` | sklearn baseline artifact |
| MLflow summary | `mlflow_run_summary.json` | `projects/korea-post-parcel/data/outputs/` | experiment, run, artifact lineage |
| Serving DDL | `serving_schema.sql` | `projects/korea-post-parcel/infra/postgres/` | PostgreSQL schema |
| API | `app.py` | `projects/korea-post-parcel/infra/api/` | Redis-first forecast 조회 |
| Docker Compose | `docker-compose.parcel-api.yml` | `projects/korea-post-parcel/infra/api/` | API/PostgreSQL/Redis 실행 |
| Airflow DAG | `korea_post_week2_dag.py` | `projects/korea-post-parcel/infra/airflow/` | end-to-end orchestration 초안 |
| NiFi 계약 | `flow_contract.md` | `projects/korea-post-parcel/infra/nifi/` | 공개 데이터 파일 수집 flow 명세 |
| Kafka 계약 | `topic_contract.md` | `projects/korea-post-parcel/infra/kafka/` | raw/validated/dlq 토픽 명세 |
| Flink 계약 | `validation_enrichment_contract.md` | `projects/korea-post-parcel/infra/flink/` | streaming validation·enrichment 명세 |
| Spark 계약 | `delta_paths.md` | `projects/korea-post-parcel/infra/spark/` | Bronze/Silver/Gold/Features Delta path |
| ROI/리스크 | `roi_and_risks.md` | `projects/korea-post-parcel/docs/` | ROI 가정·계산식·리스크·완화 |
| Feedback loop | `apply_feedback_loop.py` | `projects/korea-post-parcel/scripts/` | actual 회수 → bias-corrected forecast/queue |
| Adjusted forecast | `regional_delivery_forecast_adjusted.csv` | `projects/korea-post-parcel/data/outputs/` | bias-corrected forecast |
| Adjusted queue | `capacity_plan_queue_adjusted.csv` | `projects/korea-post-parcel/data/outputs/` | bias-corrected capacity queue |
| Bias log | `forecast_bias_log.csv` | `projects/korea-post-parcel/data/outputs/` | feedback loop 학습 로그 |
| 운영 메모 | `logistics_resource_planning_memo.md` | `projects/korea-post-parcel/docs/` | 물류 리소스 계획 해석 |

### Week 2 진행 후 폴더 트리

```text
projects/
  korea-post-parcel/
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
      public_data_mapping.md
      logistics_resource_planning_memo.md
    scripts/
      download_or_generate_dataset.py
      ingest_raw.py
      build_bronze.py
      build_silver.py
      build_gold.py
      build_features.py
      train_regional_forecast.py
      build_capacity_plan_queue.py
      load_serving_tables.py
      warm_redis_cache.py
      generate_report_inputs.py
    verify/
      verify_raw_profile.py
      verify_region_standardization.py
      verify_regional_monthly_mart.py
      verify_feature_leakage.py
      verify_mlflow_run.py
      verify_forecast_outputs.py
      verify_serving_postgres.py
      verify_serving_redis.py
    infra/
      nifi/
        flow_contract.md
      kafka/
        topic_contract.md
      flink/
        validation_enrichment_contract.md
      spark/
        delta_paths.md
      postgres/
        serving_schema.sql
      api/
        app.py
        Dockerfile
        docker-compose.parcel-api.yml
      airflow/
        korea_post_week2_dag.py
```

### 환경 준비

Week 2는 Week 1과 같은 가상환경을 사용한다. Git Bash 기준으로는 아래 흐름이 가장 단순하다.

```bash
cd ~/study/study-scenario-portfolio
# Week 1을 거치지 않은 경우에도 동작하도록 .venv가 없으면 생성한다.
if [ ! -d ".venv" ]; then python -m venv .venv; fi
source .venv/Scripts/activate
python -m pip install --upgrade pip
python -m pip install \
  pandas pyarrow scikit-learn joblib "mlflow>=2.10,<3" \
  fastapi "uvicorn[standard]" sqlalchemy psycopg2-binary redis pydantic pyyaml \
  tabulate requests
```

PowerShell을 사용하는 경우 활성화 명령만 다르다.

```powershell
cd C:\Users\roadseeker\study\study-scenario-portfolio
# Week 1을 거치지 않은 경우에도 동작하도록 .venv가 없으면 생성한다.
if (-not (Test-Path .venv)) { python -m venv .venv }
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install `
  pandas pyarrow scikit-learn joblib "mlflow>=2.10,<3" `
  fastapi "uvicorn[standard]" sqlalchemy psycopg2-binary redis pydantic pyyaml `
  tabulate requests
```

### Portfolio Infrastructure Path

Week 2의 포트폴리오 인프라 경로는 `study-data-pipeline`을 기준으로 한다. 이 저장소에서 Compose 스택을 다시 만들지 않고 공유 런타임을 그대로 가져다 쓴다.

#### 1) 필요한 컨테이너만 골라서 띄운다

```bash
cd /c/Users/roadseeker/study/study-data-pipeline
docker compose up -d \
  postgres redis \
  kafka-1 kafka-2 kafka-3 \
  nifi flink-jobmanager flink-taskmanager \
  spark-master spark-worker \
  airflow-init airflow-webserver airflow-scheduler
bash scripts/foundation/healthcheck-all.sh
```

전체 스택을 통째로 띄울 필요는 없다. Day 2~Day 3은 Spark·PostgreSQL·Redis만으로도 진행 가능하고, NiFi/Kafka/Flink는 NiFi flow 구성과 streaming validation을 시연할 시점에 추가하면 된다.

#### 2) 포트와 책임 — 학습자 PC에서 충돌 없는 매핑

| 컴포넌트 | 컨테이너 | 호스트 포트 | 비고 |
|----------|----------|-------------|------|
| NiFi (HTTPS) | `lab-nifi` | `8443` | `study-data-pipeline/docker-compose.yml`의 기본 노출 — 브라우저는 `https://localhost:8443/nifi/` |
| NiFi (HTTP, 일부 빌드) | `lab-nifi` | `8080` | 빌드에 따라 HTTP가 열려 있으면 `http://localhost:8080/nifi/` |
| Kafka | `lab-kafka-1~3` | `30092~30094` | bootstrap은 컨테이너 내부에서 `kafka-1:9092` |
| Flink JobManager | `lab-flink-jm` | `8081` | streaming validation, late-data flag |
| Spark Master | `lab-spark-master` | `8082`, `7077` | Bronze/Silver/Gold/Feature batch |
| Airflow Webserver | `lab-airflow-web` | `8083` | DAG orchestration |
| PostgreSQL (공유) | `lab-postgres` | `5432` | Portfolio path에서 시나리오 schema(`portfolio_nyc_tlc`, `portfolio_korea_post`)를 같은 DB에 둔다 |
| Redis (공유) | `lab-redis` | `6379` | Portfolio path 캐시 |

`bash scripts/foundation/healthcheck-all.sh`이 OK가 아닌 항목은 그 컨테이너만 다시 `up -d`로 재기동하고 로그를 확인한다.

#### 3) PostgreSQL/Redis 포트 정책 — 어느 포트를 쓰는지 한 번에 정한다

| 시나리오 실행 모드 | DATABASE_URL | Redis host:port | 비고 |
|--------------------|--------------|------------------|------|
| Portfolio path (공유 인프라) | `postgresql+psycopg2://portfolio:portfolio@localhost:5432/portfolio` | `localhost:6379` | `study-data-pipeline`의 공용 PostgreSQL/Redis |
| NYC 단독 Compose | `postgresql+psycopg2://portfolio:portfolio@localhost:15432/portfolio` | `localhost:16379` | `docker-compose.nyc-api.yml` host port |
| Korea Post 단독 Compose | `postgresql+psycopg2://portfolio:portfolio@localhost:25432/portfolio` | `localhost:26379` | `docker-compose.parcel-api.yml` host port |

스크립트는 `DATABASE_URL`/`REDIS_HOST`/`REDIS_PORT` 환경변수가 있으면 그것을 쓰고, 없으면 단독 Compose default를 쓴다. Portfolio path를 쓸 때는 셸에서 다음을 먼저 둔다.

```bash
export DATABASE_URL="postgresql+psycopg2://portfolio:portfolio@localhost:5432/portfolio"
export REDIS_HOST="localhost"
export REDIS_PORT="6379"
```

#### 4) 시나리오 코드를 인프라에서 실행 — bind mount

`study-scenario-portfolio`를 인프라 컨테이너 안에서 보이게 한다. 한 번만 설정.

```text
Host:
  C:\Users\roadseeker\study\study-scenario-portfolio
Container (Spark/Airflow):
  /opt/scenario-portfolio
```

bind mount는 `study-data-pipeline`의 Compose override 파일(`docker-compose.override.yml`) 또는 mount 옵션을 가진 보조 스크립트로 추가한다. mount 후 다음 명령이 동작한다.

```bash
# Spark 컨테이너 안에서 시나리오 batch 실행 (Day 2 zone-hour mart 빌드 예시)
docker exec lab-spark-master spark-submit \
  --master spark://spark-master:7077 \
  /opt/scenario-portfolio/projects/nyc-tlc-demand/scripts/build_gold.py
```

#### 5) Kafka topic 생성 — Week 2 시나리오 전용

```bash
for topic in \
  portfolio.nyc_tlc.trip_raw portfolio.nyc_tlc.trip_validated portfolio.nyc_tlc.zone_hour_demand \
  portfolio.korea_post.parcel_raw portfolio.korea_post.parcel_validated portfolio.korea_post.regional_monthly_volume; do
  docker exec lab-kafka-1 /opt/kafka/bin/kafka-topics.sh \
    --bootstrap-server kafka-1:9092 \
    --create --if-not-exists --topic "$topic" \
    --partitions 3 --replication-factor 3
done
```

#### 6) Airflow DAG 배치

`study-data-pipeline/dags/`에 시나리오 DAG 파일을 복사하거나, Compose mount로 `/opt/scenario-portfolio/projects/{scenario}/infra/airflow/`를 Airflow `dags_folder`에 추가한다. DAG 안의 `BashOperator`는 `cwd=/opt/scenario-portfolio`로 실행되도록 설정해 `python projects/...` 상대 경로가 그대로 동작하게 한다.

#### 7) `study-ml-pipeline`에서 재사용할 패턴

| 패턴 | Week 2 적용 |
|------|-------------|
| time-aware split | forecast 기준 시점 이전 데이터만 학습 |
| leakage checklist | lag/rolling feature가 target 이후 값을 쓰지 않도록 검증 |
| MLflow tracking | experiment, params, metrics, artifact, model lineage 기록 |
| FastAPI serving | forecast/resource plan 조회 API |
| Airflow DAG draft | 정기 재학습과 backfill 경계 정의 |

### Local Fallback Path

Korea Post 시나리오는 공개 데이터 파일이 없거나 스키마가 달라도, 또는 Docker 인프라가 준비되기 전에도 끝까지 완주 가능해야 한다. 호환되는 raw 파일이 없으면 `ingest_raw.py`가 deterministic synthetic parcel volume을 생성하고, PostgreSQL/Redis/MLflow 서버가 없어도 CSV 산출물과 local `mlruns/`로 끝까지 흘러간다.

```bash
python projects/korea-post-parcel/scripts/ingest_raw.py
python projects/korea-post-parcel/scripts/build_bronze.py
python projects/korea-post-parcel/scripts/build_silver.py
python projects/korea-post-parcel/scripts/build_gold.py
python projects/korea-post-parcel/scripts/build_features.py
python projects/korea-post-parcel/scripts/train_regional_forecast.py
python projects/korea-post-parcel/scripts/build_capacity_plan_queue.py
python projects/korea-post-parcel/scripts/load_serving_tables.py
python projects/korea-post-parcel/scripts/warm_redis_cache.py
python projects/korea-post-parcel/scripts/generate_report_inputs.py
```

#### Local fallback → Portfolio path 전환 시점

| 단계 | 신호 | 다음 행동 |
|------|------|-----------|
| 1 | local fallback로 end-to-end가 통과한다 | 산출물 CSV·MLflow run·리포트가 생긴 상태 |
| 2 | `study-data-pipeline` healthcheck가 OK | PostgreSQL/Redis 컨테이너가 떠 있다 |
| 3 | `DATABASE_URL`/`REDIS_HOST` export | `load_serving_tables.py`/`warm_redis_cache.py` 재실행으로 공유 인프라에 적재 |
| 4 | Kafka/Flink/NiFi 추가 | NiFi에서 공개 데이터 파일을 감지하고 Kafka topic으로 흘리는 구성 시연 |
| 5 | Spark 컨테이너로 batch 이동 | `docker exec lab-spark-master spark-submit ...`로 같은 산출물 재생성 |
| 6 | Airflow DAG 등록 | `korea_post_week2_dag`를 `dags/`에 두고 backfill 1회 실행 |

consulting-grade 완료 기준은 5~6단계에서 같은 산출물이 인프라 위에서 재생성되고 lineage가 설명된다는 것이다. 1~4단계만으로는 demo 수준이고, 5~6단계가 실제 제안서 백업이 된다.

### 공통 구현 계약

| Layer | Korea Post artifact | Responsibility |
|-------|---------------------|----------------|
| Raw | public parcel csv or synthetic sample | source file preservation |
| Bronze | `bronze_parcel_volume` | source columns + load metadata |
| Silver | `silver_parcel_volume` | region, postal code, month, volume standardization |
| Gold | `regional_monthly_volume` | region-month operating mart |
| Features | `regional_forecast_features` | lag, rolling, seasonality, region trend |
| Forecast | `regional_delivery_forecast` | prediction, actual, error, model version |
| Queue | `capacity_plan_queue` | capacity priority |
| Tracking | MLflow experiment | lineage, metrics, artifacts |
| Serving | PostgreSQL + Redis + FastAPI | operations lookup |

| MLflow item | Value |
|-------------|-------|
| experiment | `week2_korea_post_parcel_forecast` |
| registered model | `portfolio_korea_post_parcel_forecast` |
| params | feature version, horizon, train/eval range, model type |
| metrics | MAE, RMSE, MAPE, weighted MAPE, peak under-forecast rate |
| artifacts | model, feature columns, metrics CSV, evaluation report, run summary JSON |

### 수행 시나리오 — 배경 설정

가상 고객사는 `Hanbit Logistics`다. 전국 권역별 택배 물량이 계절, 월말, 명절, 지역별 성장률에 따라 달라지지만, 현장 리소스 계획은 전년도 평균과 담당자 경험에 크게 의존한다.

### Day 4: Logistics Forecasting & Capacity Planning — 고객 발화를 지역 물류 예측 프로젝트로 전환

#### 4-1. 고객 뷰 — 모호하고 정제 안 된 현장 발화

컨설팅 첫 미팅에서 들리는 발화 그대로를 채집한다. 해석은 다음 단계에서 한다.

```markdown
# Hanbit Logistics Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 매년 명절과 월말에 특정 권역 물량이 튀는데, 우리는 늘 전년도 경험으로만 인력과 차량을 잡는다.
> 예측이 필요하다는 건 알지만, 지점장이 쓸 수 있는 건 "다음 달 어느 지역에 몇 명을 더 붙일지"다.
> — COO

> 지역명, 우편번호, 월별 물량 파일은 있는데 해마다 컬럼명이 조금씩 다르고 결측도 있다.
> 분석보다 먼저 표준화와 품질 규칙이 필요하다.
> — Data Manager

> 물량 예측을 해도 허브 증설 같은 큰 투자는 바로 못 한다.
> 우선은 다음 달 단기 증원, 차량 배차, 외주 물량 조정에 쓸 수 있어야 한다.
> — Logistics Operations Lead

> 임원 보고에는 모델 정확도보다 과소예측으로 SLA가 깨질 위험 지역이 더 중요하다.
> — Service Quality Manager

## 메모

- 발화 톤이 그대로 보존되어야 한다. 정제하면 다음 단계의 변환 과정이 사라진다.
- 같은 발화에서 여러 의사결정 문제가 도출될 수 있다. project_brief.md에서 매핑한다.
- 고객은 예측 모델 자체가 아니라 region-month capacity decision table을 원한다.
```

#### 4-2. 모호한 요구사항을 프로젝트 실행 관점으로 변환

발화 → 의사결정 문제 → 산출물 → 데이터 입력의 4단계 변환을 표 한 장에 정리한다. 이 표가 Day 5~6 코드의 사양서다.

| 고객 발화 | 의사결정 문제 | 산출물 | 데이터 입력 |
|-----------|----------------|--------|-------------|
| 전년도 경험에 의존 | region-month forecast | `regional_delivery_forecast.csv` | regional monthly mart |
| 다음 달 증원 판단 필요 | capacity plan queue | `capacity_plan_queue.csv` | forecast, baseline capacity |
| 컬럼명/결측/지역명이 흔들림 | public mapping + synthetic fallback + Silver 표준화 | `public_data_mapping.md`, `silver_parcel_volume.csv` | raw public file, synthetic sample |
| SLA 위험 지역 필요 | peak under-forecast와 capacity shortage | `logistics_resource_planning_memo.md` | metrics, capacity queue |

프로젝트 범위는 다음으로 고정한다.

| 구분 | 내용 |
|------|------|
| In Scope | 우편번호/지역/월/물량 데이터, region-month mart, 다음 1~3개월 forecast, capacity queue, API |
| Out of Scope | 실시간 배송 라우팅, 창고 입지 최적화, 개인 택배 기사 스케줄 최적화 |
| 성공 기준 | 지역별 forecast와 capacity queue가 API로 조회되고, 리포트가 리소스 의사결정을 설명 |

#### 4-3. 컨설팅 제안 — AS-IS 진단 / TO-BE / 4주 로드맵

```markdown
# Hanbit Logistics 지역 택배 물량 예측 — 컨설팅 제안서

## AS-IS 진단

### 운영 측면
- 지역별 인력과 차량 계획이 전년도 경험과 담당자 감에 의존한다.
- 명절, 월말, 지역 이벤트처럼 물량이 튀는 기간의 사전 리드타임이 부족하다.
- SLA 위험 지역을 월초에 식별하지 못해 외주 물량 조정이 늦다.

### 데이터 측면
- 월별 물량 파일은 있으나 지역명, 우편번호, 기준월 표준화가 일관되지 않다.
- 공개 데이터 접근과 파일 schema 변경 가능성 때문에 학습 흐름이 중단될 수 있다.
- region-month 단위 Gold mart가 없어 운영 리포트와 모델 입력이 분리되어 있다.

### 분석/AI 측면
- 예측값이 있더라도 capacity action으로 변환되지 않으면 운영자가 사용할 수 없다.
- 모델 metric과 SLA 위험, 증원 인력, 추가 차량 권고가 연결되어 있지 않다.
- MLflow lineage가 없으면 어느 기간과 feature로 만든 예측인지 설명하기 어렵다.

한 줄 진단: 데이터는 있지만 지역-월 의사결정 단위로 정리되지 않았고, 예측 결과가 capacity plan으로 닫혀 있지 않다.

## TO-BE — 3가지 핵심 변화

| 변화 | 내용 | 산출물 |
|------|------|--------|
| 경험 기반 계획에서 forecast 기반 계획으로 | region-month 물량 예측을 표준 mart에서 산출 | `regional_delivery_forecast.csv` |
| 예측값에서 운영 queue로 | capacity gap을 인력/차량 권고로 변환 | `capacity_plan_queue.csv` |
| 일회성 분석에서 재현 가능한 운영 사이클로 | MLflow lineage, PostgreSQL/Redis/API, Airflow DAG로 반복 가능하게 구성 | `mlflow_run_summary.json`, API |

## 4주 도입 로드맵

| 주차 | 활동 | 산출물 | 검수자 |
|------|------|--------|--------|
| Week 1 | 공개 데이터 매핑, 품질 진단, region-month mart | `public_data_mapping.md`, `regional_monthly_volume` | Data Manager |
| Week 2 | baseline forecast, capacity queue, API | `regional_delivery_forecast`, `capacity_plan_queue` | Logistics Operations Lead |
| Week 3 | 파일럿 운영과 actual feedback 회수 | forecast feedback, SLA risk log | Service Quality Manager |
| Week 4 | backfill 자동화, MLflow registry, 임원 리포트 | executive logistics report | COO |

## 제안서 재사용 문구

> 월별 택배 물량 데이터를 분석 보고서가 아닌 지역별 capacity planning queue로 전환합니다. 공개 데이터 접근이 막혀도 synthetic fallback으로 학습 흐름을 유지하고, 실제 적용 시에는 NiFi/Kafka/Flink/Spark/Delta/Airflow 기반 파이프라인으로 확장합니다. 예측 모델은 MLflow에 lineage를 남기고, 결과는 PostgreSQL/Redis/FastAPI를 통해 운영자가 조회 가능한 형태로 제공합니다.
```

#### 4-4. 개념 설계 — 아키텍처 / 데이터 모델 / AI/ML 접근

#### 아키텍처 다이어그램

```text
┌──────────────────────────────────────────────────────────────────────┐
│ Logistics Forecasting & Capacity Planning                            │
│                                                                      │
│  Korea Post Public File or Synthetic Sample                          │
│        │                                                             │
│        ▼                                                             │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐          │
│  │ NiFi ingest  │ ──▶ │ Kafka topic  │ ──▶ │ Flink rules  │          │
│  └──────────────┘     └──────────────┘     └──────────────┘          │
│        │                         │                    │              │
│        ▼                         ▼                    ▼              │
│  ┌─────────────────────────────────────────────────────────┐          │
│  │ Spark/Delta Bronze -> Silver -> Gold region-month mart   │          │
│  └─────────────────────────────────────────────────────────┘          │
│        │                                                             │
│        ▼                                                             │
│  regional_forecast_features                                          │
│        │                                                             │
│        ▼                                                             │
│  MLflow baseline forecast                                            │
│        │                                                             │
│        ├── regional_forecast_metrics.csv + mlflow_run_summary.json    │
│        │                                                             │
│        ▼                                                             │
│  regional_delivery_forecast -> capacity_plan_queue                    │
│        │                         │                                    │
│        ▼                         ▼                                    │
│  PostgreSQL serving tables ──▶ Redis cache ─────────▶ FastAPI         │
│        │                                                             │
│        ▼                                                             │
│  logistics_resource_planning_memo.md                                  │
└──────────────────────────────────────────────────────────────────────┘
```

```text
Korea Post Public File or Synthetic Sample
-> NiFi file ingest / local raw
-> Kafka topic: portfolio.korea_post.parcel_raw
-> Flink validation: month, postal code, region, volume
-> Spark/Delta Bronze: 원천 보존
-> Spark/Delta Silver: region/postal/month 표준화
-> Spark/Delta Gold: regional_monthly_volume
-> Forecast features: lag/rolling/seasonality/region trend
-> MLflow baseline forecast
-> regional_delivery_forecast + capacity_plan_queue
-> PostgreSQL serving table
-> Redis cache
-> FastAPI 조회
-> logistics_resource_planning_memo.md
```

상세 스키마는 아래 grain을 기준으로 한다.

| 테이블 | Grain | 주요 컬럼 |
|--------|-------|-----------|
| `silver_parcel_volume` | postal-month | `base_month`, `postal_code`, `region_id`, `region_name`, `parcel_volume` |
| `regional_monthly_volume` | region-month | `region_id`, `base_month`, `parcel_volume`, `postal_count`, `avg_volume_per_postal` |
| `regional_forecast_features` | region-month target | `lag_1m`, `lag_3m`, `lag_12m`, `rolling_3m`, `rolling_6m`, `month_no`, `is_peak_season` |
| `regional_delivery_forecast` | region-month-horizon | `forecast_month`, `region_id`, `region_name`, `forecast_volume`, `actual_volume`, `error`, `model_name`, `model_version`, `mlflow_run_id` |
| `capacity_plan_queue` | region-month | `priority_rank`, `recommended_extra_workers`, `recommended_extra_vehicles`, `risk_level`, `reason` |


#### 4-5. 데이터 입수 전략 — 공개 데이터 + 신데틱 fallback

Korea Post 시나리오는 실제 공개 데이터 접근이 API 키, 파일 다운로드 정책, 컬럼명 변경에 영향을 받을 수 있다. 따라서 학습 흐름은 두 트랙을 모두 가진다.

| 트랙 | 목적 | 구현 |
|------|------|------|
| 공개 데이터 트랙 | 실제 공공데이터 기반 포트폴리오 설명 | `public_data_mapping.md`에 출처, 필드, 라이선스, 컬럼 매핑 기록 |
| 신데틱 fallback | 학습 중단 방지 | `download_or_generate_dataset.py`/`ingest_raw.py`가 동일 schema sample 생성 |

##### 공개 데이터 트랙 절차

| 단계 | 내용 |
|------|------|
| 1 | 공공데이터포털(data.go.kr)에 로그인하고 검색어 "우편번호별 택배물량" 또는 "우정사업본부 택배물량"으로 데이터셋 페이지로 이동 |
| 2 | 파일 데이터(csv 또는 xlsx) 다운로드 또는 OpenAPI 인증키 신청 — 인증키 발급은 보통 즉시 처리되며 일/월 호출량 제한이 있다 |
| 3 | 다운로드 파일을 `projects/korea-post-parcel/data/raw/parcel_volume_raw.csv`에 둔다 (xlsx인 경우 csv로 변환) |
| 4 | `scripts/ingest_raw.py` 실행 — 파일이 있으면 실데이터, 없으면 synthetic fallback |

##### 표준 입력 schema

| 표준 컬럼 | 공개 데이터 한글 컬럼 매핑 예 | 설명 |
|-----------|-------------------------------|------|
| `base_month` | 기준월 / 기준_월 / 월 | `YYYY-MM` |
| `postal_code` | 우편번호 | 5자리 문자열 |
| `region_id` | (한글 시도명을 영문 코드로 매핑) | 예: 서울→SEOUL, 부산→BUSAN |
| `region_name` | 시도 / 시도명 / 배달지 | 표준 지역명 (한글) |
| `parcel_volume` | 택배물량 / 물량 | 월별 건수 |
| `source_file` | 파일명 (lineage용) | bronze 단계에서 자동 추가 |

매핑은 `build_silver.py`가 한글 컬럼 → 표준 컬럼으로 변환한다. 실제 파일의 컬럼명이 변경된 경우 `public_data_mapping.md`의 매핑 표를 먼저 업데이트하고 Silver 스크립트를 다시 실행한다.

##### 라이선스와 사용 범위

공공데이터포털 자료는 별도 명시가 없으면 OPEN API 라이선스 또는 공공누리 1유형(출처표시) 조건을 따른다. 포트폴리오·제안서에 사용할 때 출처를 표기한다.

#### Day 4 완료 기준

- `projects/korea-post-parcel/docs/`에 `customer_view.md`, `project_brief.md`, `proposal.md`, `concept_design.md`, `public_data_mapping.md`가 생성되어 있다.
- VOC → 의사결정 문제 → 산출물 → 데이터 입력 4단계 변환 매트릭스에 발화 4개 이상이 매핑되어 있다.
- `concept_design.md`에 공개 데이터 입수 → NiFi → Kafka → Flink → Spark/Delta → MLflow → PostgreSQL/Redis/FastAPI → 리포트 흐름이 명시되어 있다.
- `public_data_mapping.md`에 출처(data.go.kr), 인증·다운로드 절차, 한글 → 표준 컬럼 매핑, 라이선스가 기록되어 있다.
- `proposal.md`의 4주 도입 로드맵이 활동·산출물·검수자(역할명)를 함께 가지고 있다.
- In Scope / Out of Scope / Success Criteria가 명시되어 있다.

### Day 5: Logistics Forecasting & Capacity Planning — 데이터 파이프라인 end-to-end 구현

#### 5-1. 프로젝트 구조 셋업

```bash
mkdir -p projects/korea-post-parcel/{data/{raw,bronze,silver,gold,features,outputs},docs,scripts,verify,infra/{postgres,api,airflow}}
```

#### 5-2. Bronze/Silver/Gold 책임

| 스크립트 | 입력 | 출력 | 검증 |
|----------|------|------|------|
| `ingest_raw.py` | public csv 또는 synthetic | raw profile | 기간, 지역, row count |
| `build_bronze.py` | raw | `bronze_parcel_volume.csv` | raw row count 보존 |
| `build_silver.py` | bronze | `silver_parcel_volume.csv` | 월, 우편번호, 지역명, 물량 표준화 |
| `build_gold.py` | silver | `regional_monthly_volume.csv` | region-month uniqueness |
| `build_features.py` | gold | `regional_forecast_features.csv` | future leakage 방지 |

Silver 품질 규칙은 다음을 구현한다.

| 규칙 | 조건 | 운영 영향 |
|------|------|-----------|
| 기준월 | `YYYY-MM` 변환 불가 행 제외 | 월별 forecast grain 보호 |
| 우편번호 | 5자리 숫자 문자열로 표준화 | 지역 매핑 오류 방지 |
| 지역명 | 공백/약칭/시도명 표준화 | 권역별 집계 일관성 |
| 물량 | 음수, 결측, 비정상 outlier flag | capacity plan 왜곡 방지 |
| 중복 | region-month 중복 row 집계 또는 제거 | forecast target 중복 방지 |

#### 5-3. Feature leakage control

Forecast feature는 `forecast_month` 이전에 확정된 월별 물량만 사용한다.

| Feature | 허용 입력 |
|---------|-----------|
| `lag_1m` | target 1개월 전 물량 |
| `lag_3m` | target 3개월 전 물량 |
| `lag_12m` | target 12개월 전 물량 |
| `rolling_3m` | target 이전 3개월 평균 |
| `rolling_6m` | target 이전 6개월 평균 |
| `month_no`, `is_peak_season` | target month에서 알 수 있는 calendar 정보 |

`verify_feature_leakage.py`는 다음을 확인한다.

- rolling window가 target month 이전 데이터만 사용
- `actual_volume`이 feature payload에 포함되지 않음
- train/eval split이 시간 순서를 유지

#### 5-4. Portfolio infrastructure contract

Kafka topic은 다음 이름을 사용한다.

```text
portfolio.korea_post.parcel_raw
portfolio.korea_post.parcel_validated
portfolio.korea_post.regional_monthly_volume
```

Delta path는 다음 convention을 따른다.

```text
/data/korea-post-parcel/delta/bronze/parcel_volume
/data/korea-post-parcel/delta/silver/parcel_volume
/data/korea-post-parcel/delta/gold/regional_monthly_volume
/data/korea-post-parcel/delta/features/regional_forecast_features
```

Airflow DAG의 task boundary는 다음 순서를 따른다.

```text
ingest_raw
-> build_bronze
-> build_silver
-> build_gold
-> build_features
-> train_regional_forecast
-> build_capacity_plan_queue
-> load_serving_tables
-> warm_redis_cache
-> generate_report_inputs
```

#### Day 5 완료 기준

- `projects/korea-post-parcel/data/raw/raw_profile.json`이 row count·columns·source_file 정보를 담고 있다.
- `bronze_parcel_volume.csv`, `silver_parcel_volume.csv`, `regional_monthly_volume.csv`, `regional_forecast_features.csv`가 단계별로 생성되어 있다.
- `verify_region_standardization.py`가 우편번호 5자리 정규식과 음수 물량 제외를 통과한다.
- `verify_regional_monthly_mart.py`가 region-month 유일성을 통과한다.
- `verify_feature_leakage.py`가 모든 feature row에서 `feature_window_end < forecast_month`임을 확인한다.
- Kafka topic 이름(`portfolio.korea_post.parcel_*`)·Delta path convention·Airflow task boundary가 본문 표와 일치한다.

### Day 6: Logistics Forecasting & Capacity Planning — MLflow Forecast, Capacity Queue, Serving 구현

#### 6-1. MLflow regional forecast

`train_regional_forecast.py`는 다음을 수행한다.

| 단계 | 내용 |
|------|------|
| split | 월 기준 time-aware train/eval 분리 |
| model | `RandomForestRegressor` baseline |
| metrics | MAE, RMSE, MAPE, weighted MAPE, peak under-forecast rate |
| artifacts | `forecast_model.pkl`, feature columns, metrics CSV, report markdown |
| MLflow | experiment/run/params/metrics/artifacts/model registry 기록 |

MLflow summary JSON은 아래 필드를 포함한다.

```json
{
  "experiment_name": "week2_korea_post_parcel_forecast",
  "registered_model_name": "portfolio_korea_post_parcel_forecast",
  "run_id": "mlflow-run-id",
  "model_version": "20260501-120000",
  "feature_set": "regional_forecast_features_v1",
  "forecast_horizon_months": 3,
  "metrics": {
    "mae": 0.0,
    "rmse": 0.0,
    "mape": 0.0,
    "weighted_mape": 0.0,
    "peak_under_forecast_rate": 0.0
  }
}
```

#### 6-2. Capacity plan queue

`build_capacity_plan_queue.py`는 forecast를 물류 운영 액션으로 바꾼다.

```text
capacity_gap = max(forecast_volume - baseline_processing_capacity, 0)
recommended_extra_workers = ceil(capacity_gap / parcels_per_worker_per_month)
recommended_extra_vehicles = ceil(capacity_gap / parcels_per_vehicle_per_month)
priority_score = normalized_forecast * 0.35
               + normalized_gap * 0.35
               + peak_season_score * 0.20
               + sla_risk_score * 0.10
```

`capacity_plan_queue.csv`에는 최소한 다음 컬럼이 있어야 한다.

| 컬럼 | 의미 |
|------|------|
| `priority_rank` | 운영자가 볼 우선순위 |
| `region_id` | 대상 지역 |
| `forecast_month` | 대상 월 |
| `forecast_volume` | 예측 물량 |
| `baseline_processing_capacity` | 현재 처리 가능 물량 |
| `recommended_extra_workers` | 추가 인력 권고 |
| `recommended_extra_vehicles` | 추가 차량 권고 |
| `risk_level` | `HIGH`, `MEDIUM`, `LOW` |
| `reason` | 운영자 설명 |

#### 6-3. PostgreSQL, Redis, FastAPI serving

PostgreSQL schema는 다음을 기본으로 한다.

```sql
CREATE SCHEMA IF NOT EXISTS portfolio_korea_post;

CREATE TABLE IF NOT EXISTS portfolio_korea_post.regional_monthly_volume (
    region_id VARCHAR(40) NOT NULL,
    region_name VARCHAR(120) NOT NULL,
    base_month DATE NOT NULL,
    parcel_volume INTEGER NOT NULL,
    postal_count INTEGER,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (region_id, base_month)
);

CREATE TABLE IF NOT EXISTS portfolio_korea_post.regional_delivery_forecast (
    region_id VARCHAR(40) NOT NULL,
    region_name VARCHAR(120),
    forecast_month DATE NOT NULL,
    forecast_volume NUMERIC(14, 2) NOT NULL,
    actual_volume NUMERIC(14, 2),
    error NUMERIC(14, 2),
    model_name VARCHAR(80) NOT NULL,
    model_version VARCHAR(80) NOT NULL,
    mlflow_run_id VARCHAR(80),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (region_id, forecast_month, model_name, model_version)
);

CREATE TABLE IF NOT EXISTS portfolio_korea_post.capacity_plan_queue (
    priority_rank INTEGER NOT NULL,
    region_id VARCHAR(40) NOT NULL,
    region_name VARCHAR(120) NOT NULL,
    forecast_month DATE NOT NULL,
    forecast_volume NUMERIC(14, 2),
    baseline_processing_capacity NUMERIC(14, 2),
    recommended_extra_workers INTEGER NOT NULL,
    recommended_extra_vehicles INTEGER NOT NULL,
    risk_level VARCHAR(20) NOT NULL,
    reason TEXT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (region_id, forecast_month)
);
```

Redis key는 다음 규칙을 따른다.

```text
parcel:forecast:{region_id}:{yyyy-mm}
parcel:capacity_plan:{yyyy-mm}
```

FastAPI endpoint는 다음을 제공한다.

| Endpoint | 사용 목적 |
|----------|-----------|
| `GET /health` | API, PostgreSQL, Redis 상태 확인 |
| `GET /parcel/forecast?region_id=&month=` | 특정 지역-월 forecast 조회 |
| `GET /parcel/capacity-plan?month=` | 월별 capacity queue 조회 |

```python
from __future__ import annotations

from fastapi import FastAPI

app = FastAPI(title="Week 2 Korea Post Parcel API", version="0.1.0")


@app.get("/health")
def health() -> dict[str, str]:
    return {"status": "ok", "service": "korea-post-parcel"}


@app.get("/parcel/forecast")
def get_forecast(region_id: str, month: str) -> dict[str, object]:
    cache_key = f"parcel:forecast:{region_id}:{month}"
    return {
        "source_order": ["redis", "postgres", "csv"],
        "cache_key": cache_key,
        "region_id": region_id,
        "month": month,
    }


@app.get("/parcel/capacity-plan")
def get_capacity_plan(month: str) -> dict[str, object]:
    cache_key = f"parcel:capacity_plan:{month}"
    return {"source_order": ["redis", "postgres", "csv"], "cache_key": cache_key, "month": month}
```

Docker Compose 단독 실행 예시는 다음이다.

```yaml
services:
  parcel-api:
    build: .
    container_name: week2-parcel-api
    ports:
      - "8102:8000"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: "5432"
      POSTGRES_DB: portfolio
      POSTGRES_USER: portfolio
      POSTGRES_PASSWORD: portfolio
      REDIS_HOST: redis
      REDIS_PORT: "6379"
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: portfolio
      POSTGRES_USER: portfolio
      POSTGRES_PASSWORD: portfolio
    ports:
      - "25432:5432"

  redis:
    image: redis:7
    ports:
      - "26379:6379"
```

#### Day 6 완료 기준

- `regional_delivery_forecast.csv`, `capacity_plan_queue.csv`, `regional_forecast_metrics.csv`가 생성되어 있다.
- MLflow experiment `week2_korea_post_parcel_forecast`에 run, params, metrics, artifacts가 기록되어 있다.
- `mlflow_run_summary.json`이 output 폴더에 생성되어 있다.
- PostgreSQL `portfolio_korea_post` schema에서 forecast와 queue를 조회할 수 있다.
- Redis key `parcel:forecast:*`, `parcel:capacity_plan:*`이 생성되어 있다.
- Docker Compose API에서 `/health`, `/parcel/forecast`, `/parcel/capacity-plan`이 응답한다.
- `logistics_resource_planning_memo.md`가 forecast metric과 capacity queue를 근거로 물류 운영 액션을 설명한다.
- `regional_forecast_report.md`가 MLflow run_id, model_version, evaluation metric을 표로 기록하고 MLflow artifact로도 등록되어 있다.
- `infra/nifi/flow_contract.md`, `infra/kafka/topic_contract.md`, `infra/flink/validation_enrichment_contract.md`, `infra/spark/delta_paths.md` 4개 contract md가 작성되어 있다.
- `roi_and_risks.md`가 ROI 가정·산식·리스크 5항목·완화 방안을 가진다.
- `apply_feedback_loop.py`를 실행하면 `regional_delivery_forecast_adjusted.csv`, `capacity_plan_queue_adjusted.csv`, `forecast_bias_log.csv`가 생성된다.

### 실행형 파일 구현 — Week 1과 같은 방식으로 생성

앞 절까지가 설계와 구현 계약이라면, 이 절은 학습자가 실제 파일을 만들기 위한 전체 내용이다. Week 2도 Week 1과 동일하게 `.md`, `.py`, `.sql`, `Dockerfile`, `docker-compose`, Airflow DAG, 검증 스크립트를 가이드 안에 포함한다.

아래 구현은 **local fallback을 기본값**으로 둔다. 실제 NYC TLC 파일이나 Korea Post 공개 파일이 없으면 synthetic sample을 생성하고, PostgreSQL/Redis/MLflow 서버가 없으면 CSV와 local `mlruns/`로 끝까지 완주한다.

### Korea Post 파일 전체 내용

#### B-1. 문서 파일

```bash
cat > projects/korea-post-parcel/README.md << 'EOF'
# Korea Post Parcel Forecast Portfolio

## Customer Requirement

Hanbit Logistics wants to forecast regional monthly parcel volume and convert it into a capacity planning queue.

## Proposed Solution

public or synthetic parcel data -> Bronze -> Silver -> regional monthly Gold mart -> forecast features -> MLflow baseline forecast -> capacity queue -> PostgreSQL/Redis/FastAPI serving -> logistics memo

## Business Decision

The final decision unit is a region-month action such as: "Add 8 temporary workers and 2 vehicles in Seoul next month."
EOF

cat > projects/korea-post-parcel/requirements.txt << 'EOF'
pandas
pyarrow
scikit-learn
joblib
mlflow>=2.10,<3
fastapi
uvicorn[standard]
sqlalchemy
psycopg2-binary
redis
pydantic
pyyaml
tabulate
requests
EOF

cat > projects/korea-post-parcel/docs/customer_view.md << 'EOF'
# Hanbit Logistics Customer View — Raw Voice

본 문서는 컨설팅 킥오프 미팅에서 채집한 모호한 발화를 가공 없이 기록한 것이다.
해석과 실행 관점 변환은 project_brief.md에서 수행한다.

## 임원·운영자 발화

> 매년 명절과 월말에 특정 권역 물량이 튀는데, 우리는 늘 전년도 경험으로만 인력과 차량을 잡는다.
> 예측이 필요하다는 건 알지만, 지점장이 쓸 수 있는 건 "다음 달 어느 지역에 몇 명을 더 붙일지"다.
> — COO

> 지역명, 우편번호, 월별 물량 파일은 있는데 해마다 컬럼명이 조금씩 다르고 결측도 있다.
> 분석보다 먼저 표준화와 품질 규칙이 필요하다.
> — Data Manager

> 물량 예측을 해도 허브 증설 같은 큰 투자는 바로 못 한다.
> 우선은 다음 달 단기 증원, 차량 배차, 외주 물량 조정에 쓸 수 있어야 한다.
> — Logistics Operations Lead

> 임원 보고에는 모델 정확도보다 과소예측으로 SLA가 깨질 위험 지역이 더 중요하다.
> — Service Quality Manager

## 메모

- 발화 톤이 그대로 보존되어야 한다. 정제하면 다음 단계의 변환 과정이 사라진다.
- 같은 발화에서 여러 의사결정 문제가 도출될 수 있다. project_brief.md에서 매핑한다.
EOF

cat > projects/korea-post-parcel/docs/project_brief.md << 'EOF'
# Hanbit Logistics Project Brief — Customer View → Execution Frame

## 변환 매트릭스

| VOC 키워드 | 의사결정 문제 | 산출물 | 데이터 입력 |
|------------|---------------|--------|-------------|
| "전년도 경험으로만 잡는다" | region-month forecast 필요 | `regional_delivery_forecast.csv` | regional monthly mart |
| "몇 명을 더 붙일지" | forecast를 capacity queue로 변환 | `capacity_plan_queue.csv` | forecast, baseline capacity |
| "컬럼명이 바뀌고 결측도 있다" | 공개 데이터 mapping과 Silver 표준화 필요 | `public_data_mapping.md`, `silver_parcel_volume.csv` | raw public file, synthetic fallback |
| "SLA가 깨질 위험 지역" | 과소예측과 capacity gap을 운영 리스크로 해석 | `logistics_resource_planning_memo.md` | metrics, capacity queue |

## In Scope

- 공개 데이터 또는 synthetic sample 기반 raw/Bronze/Silver/Gold 구현
- region-month 물량 mart와 forecast feature dataset 생성
- MLflow 기반 baseline forecast 학습과 metric 기록
- forecast를 capacity plan queue로 변환
- PostgreSQL/Redis/FastAPI serving 경로 검증

## Out of Scope

- 실시간 배송 라우팅
- 창고 입지 최적화
- 개인 기사 스케줄 최적화
- 상용 TMS/WMS 직접 연동

## Success Criteria

- `regional_delivery_forecast.csv`와 `capacity_plan_queue.csv`가 생성된다.
- MLflow run summary가 생성되고 metric과 artifact lineage가 설명 가능하다.
- PostgreSQL/Redis/FastAPI 조회 경로가 검증된다.
- 운영 메모가 Top region-month capacity action을 제시한다.
EOF

cat > projects/korea-post-parcel/docs/proposal.md << 'EOF'
# Hanbit Logistics 지역 택배 물량 예측 — 컨설팅 제안서

## AS-IS 진단

### 운영 측면
- 지역별 인력과 차량 계획이 전년도 경험과 담당자 감에 의존한다.
- 명절, 월말, 지역 이벤트처럼 물량이 튀는 기간의 사전 리드타임이 부족하다.
- SLA 위험 지역을 월초에 식별하지 못해 외주 물량 조정이 늦다.

### 데이터 측면
- 월별 물량 파일은 있으나 지역명, 우편번호, 기준월 표준화가 일관되지 않다.
- 공개 데이터 접근과 파일 schema 변경 가능성 때문에 학습 흐름이 중단될 수 있다.
- region-month 단위 Gold mart가 없어 운영 리포트와 모델 입력이 분리되어 있다.

### 분석/AI 측면
- 예측값이 있더라도 capacity action으로 변환되지 않으면 운영자가 사용할 수 없다.
- 모델 metric과 SLA 위험, 증원 인력, 추가 차량 권고가 연결되어 있지 않다.
- MLflow lineage가 없으면 어느 기간과 feature로 만든 예측인지 설명하기 어렵다.

## TO-BE — 3가지 핵심 변화

| 변화 | 내용 | 산출물 |
|------|------|--------|
| 경험 기반 계획에서 forecast 기반 계획으로 | region-month 물량 예측을 표준 mart에서 산출 | `regional_delivery_forecast.csv` |
| 예측값에서 운영 queue로 | capacity gap을 인력/차량 권고로 변환 | `capacity_plan_queue.csv` |
| 일회성 분석에서 재현 가능한 운영 사이클로 | MLflow, Airflow, PostgreSQL/Redis/API로 운영화 | `mlflow_run_summary.json`, API |

## 4주 도입 로드맵

| Week | Activity | Deliverable |
|------|----------|-------------|
| Week 1 | 공개 데이터 매핑, 품질 진단, region-month mart | `public_data_mapping.md`, `regional_monthly_volume` |
| Week 2 | baseline forecast, capacity queue, API | `regional_delivery_forecast`, `capacity_plan_queue` |
| Week 3 | 파일럿 운영과 actual feedback 회수 | forecast feedback, SLA risk log |
| Week 4 | backfill 자동화, MLflow registry, 임원 리포트 | executive logistics report |
EOF

cat > projects/korea-post-parcel/docs/concept_design.md << 'EOF'
# Hanbit Logistics 지역 택배 물량 예측 — 개념 설계

## 솔루션 아키텍처

### 아키텍처 다이어그램

```text
Public or synthetic parcel file
  -> NiFi ingest
  -> Kafka raw topic
  -> Flink validation
  -> Spark/Delta Bronze/Silver/Gold
  -> regional_forecast_features
  -> MLflow forecast
     -> regional_forecast_metrics.csv + mlflow_run_summary.json
     -> regional_delivery_forecast
  -> capacity_plan_queue
  -> PostgreSQL/Redis/FastAPI
  -> logistics_resource_planning_memo.md
```

```text
Public or synthetic parcel file
-> NiFi file ingest
-> Kafka raw topic
-> Flink validation
-> Spark/Delta Bronze/Silver/Gold
-> regional_forecast_features
-> MLflow baseline forecast
   -> regional_forecast_metrics.csv + mlflow_run_summary.json
   -> regional_delivery_forecast
-> capacity_plan_queue
-> PostgreSQL/Redis/FastAPI
-> logistics_resource_planning_memo.md
```

## 데이터 모델

| 계층 | Grain | 주요 컬럼 |
|------|-------|-----------|
| Silver | postal-month | `base_month`, `postal_code`, `region_id`, `parcel_volume` |
| Gold | region-month | `region_id`, `base_month`, `parcel_volume`, `postal_count` |
| Features | region-month target | `lag_1m`, `lag_3m`, `lag_12m`, `rolling_3m`, `rolling_6m` |
| Forecast | region-month | `forecast_volume`, `actual_volume`, `model_version` |
| Queue | region-month | `priority_rank`, `recommended_extra_workers`, `recommended_extra_vehicles` |

## AI/ML 접근

- baseline 모델은 `RandomForestRegressor`로 고정한다.
- time-aware split을 사용하고 forecast target month 이후 정보는 feature에 넣지 않는다.
- metric은 MAE, RMSE, MAPE, weighted MAPE, peak under-forecast rate를 기록한다.
- MLflow는 experiment, params, metrics, artifacts를 남긴다.
EOF

cat > projects/korea-post-parcel/docs/public_data_mapping.md << 'EOF'
# Public Data Mapping

## Source

공공데이터포털 `과학기술정보통신부 우정사업본부_전국 우편번호(배달지 기준)별 택배물량`

## Standard Columns

| Standard | Meaning |
|----------|---------|
| `base_month` | 기준월 |
| `postal_code` | 우편번호 |
| `region_name` | 지역명 |
| `parcel_volume` | 월별 택배 물량 |

## Fallback

If the public file is unavailable, `ingest_raw.py` creates a synthetic sample with the same standard columns.
EOF
```

#### B-1b. 인프라 contract와 ROI/feedback 자료

Week 1과 같은 깊이로 NiFi/Kafka/Flink/Spark contract 4종, ROI/risks 메모, forecast feedback loop 스크립트를 만든다. NYC TLC 시나리오와 동일 패턴이고 grain만 region-month로 바뀐다.

```bash
cat > projects/korea-post-parcel/docs/roi_and_risks.md << 'EOF'
# Korea Post Regional Forecast — ROI and Risks

## ROI 산식 — 컨설팅 가설

가정 (조정 가능):

| 가정 | 기준값 | 출처 |
|------|--------|------|
| 일 평균 권역 처리 물량 | 1,800,000 parcels/day (전국) | 우정사업본부 통계 평균 |
| 명절·월말 피크 share | 0.22 | 운영 인터뷰 |
| 피크 SLA 위반률 (현행) | 0.06 | 분기 SLA 보고 |
| 피크 SLA 위반률 (목표, 4주 후) | 0.03 | 도입 1차 목표 |
| SLA 위반 1건당 손실 (재배송·페널티·VOC) | 1.10 USD | CS 팀 추정 |
| 단기 외주 인력 1명/월 | 1,800 USD | 인력 단가 |
| 단기 외주 1인이 처리하는 parcels/월 | 4,500 | 권역 평균 |
| 추가 차량 1대/월 | 4,200 USD | 위탁 단가 |
| 추가 차량 1대가 처리하는 parcels/월 | 12,000 | 권역 평균 |

핵심 산식:

```
monthly_loss = parcels_per_day * 30 * peak_share * sla_violation_rate * loss_per_violation
```

| 시나리오 | sla_violation_rate | 월 손실(USD) | 12주 누적(USD) |
|----------|--------------------|--------------|----------------|
| AS-IS | 0.06 | 1,800,000 * 30 * 0.22 * 0.06 * 1.10 = 784,080 | 2,352,240 |
| TO-BE (4주 후) | 0.03 | 392,040 | 1,176,120 |
| 개선분 | -0.03 | 392,040 | 1,176,120 |

추가 인력·차량 비용은 capacity queue가 권고하는 권역에 한해 산출. 권역 가중 평균 +8% 추가 capacity 가정 시 12주 누적 비용 +540K USD, 손실 회피 +1.18M USD → net +640K USD. 더 큰 효과는 SLA 페널티·VOC 회피 외 브랜드 신뢰 유지에서 온다.

> 위 숫자는 가정 시뮬이다. 파일럿 4주차 종료 후 actual로 자동 대체 (`apply_feedback_loop.py`).

## 리스크와 완화

| # | 리스크 | 영향 | 완화 |
|---|--------|------|------|
| 1 | 공개 데이터 schema 변경 (컬럼명·인코딩) | Silver 적재 실패 | `public_data_mapping.md` 매핑 표 + Bronze raw 보존 + Jolt 매핑 schema-version 키 분기 |
| 2 | 명절 시점 변동 (음력) | 피크 month 외삽 오차 | calendar feature에 음력 휴일 dataset, peak season 플래그 자동 갱신 |
| 3 | 권역 통폐합 / 우편번호 정책 변경 | region_id 매핑 깨짐 | `region_id` 매핑 표를 Silver 적재 시 lookup_version과 함께 적재 |
| 4 | 외주 단가 변동 | ROI 가정 흔들림 | 분기마다 단가 갱신, ROI 산식의 단가만 별도 config로 분리 |
| 5 | 정책 이벤트 (파업·재해) | 단기간 forecast 의미 상실 | event_window flag로 anomaly 영향 기간 제외, 인근 권역 평균으로 대체 |

## 다음 행동

- 파일럿 1주차: feedback loop 가동, region bias 측정, ROI 가정 갱신
- 파일럿 2~3주차: bias-corrected forecast로 capacity 운영, 단기 외주 효율 회수
- 파일럿 4주차: 실측 ROI vs 가정 ROI 비교 후 임원 보고
EOF

cat > projects/korea-post-parcel/infra/nifi/flow_contract.md << 'EOF'
# Korea Post Parcel Raw — NiFi Flow Contract

## Flow ID
`korea_post_parcel_raw_v1`

## 목적
data.go.kr에서 다운로드한 `parcel_volume_*.csv`(또는 .xlsx → csv 변환)를 폴링해 한 row를 한 record로 정규화한 뒤 Kafka 토픽 `portfolio.korea_post.parcel_raw`에 publish한다. 한글 컬럼은 본 contract 안에서 표준 컬럼으로 매핑한다.

## 프로세서 체인

| 순서 | 프로세서 | 핵심 설정 |
|------|----------|----------|
| 1 | ListFile | Input Directory = `/opt/scenario-portfolio/projects/korea-post-parcel/data/raw`, File Filter = `parcel_volume.*\.csv`, Polling Interval = 60s |
| 2 | FetchFile | Keep Source File = false |
| 3 | ConvertRecord | Record Reader = CSVReader (UTF-8, header 사용), Record Writer = JsonRecordSetWriter |
| 4 | UpdateAttribute | mime.type = application/json, source.file = ${filename}, nifi.ingest_ts = ${now():toISO8601()} |
| 5 | JoltTransformJSON | 한글 → 표준 컬럼 매핑 (기준월/시도명/택배물량 등) |
| 6 | SplitJson | JsonPath = `$.*` |
| 7 | UpdateAttribute | kafka.key = ${region_id}_${base_month} |
| 8 | PublishKafkaRecord_2_6 | Kafka Brokers = kafka-1:9092,kafka-2:9092,kafka-3:9092, Topic = portfolio.korea_post.parcel_raw, Use Transactions = true, Acks = all |

## Jolt 매핑 (한글 → 표준)

- `기준월` / `기준_월` / `월` → `base_month`
- `우편번호` → `postal_code`
- `시도` / `시도명` / `배달지` → `region_name`
- `택배물량` / `물량` → `parcel_volume`
- `region_id`는 `region_name` → 영문 코드(SEOUL/BUSAN/...) 매핑 lookup으로 부여

## 실패 처리

- 인코딩(EUC-KR/UTF-8) 자동 감지 실패 → `flowfiles/encoding_failed/`로 라우팅 + LogAttribute
- ConvertRecord 실패 → `flowfiles/failed/`
- PublishKafkaRecord 실패 → 재시도 3회 후 `portfolio.korea_post.dlq` 토픽으로 publish

## 메타데이터

- 모든 record에 `nifi.ingest_ts`, `source.file`, `lookup_version`(region 매핑 표 버전) 부여

## 컨트롤러 서비스

- CSVReader: Schema Access Strategy = Use String Fields From Header, Character Set Selector = `${file.encoding}` (UpdateAttribute에서 자동 감지)
- JsonRecordSetWriter: Output Grouping = Array
EOF

cat > projects/korea-post-parcel/infra/kafka/topic_contract.md << 'EOF'
# Korea Post Parcel — Kafka Topic Contract

## 토픽 명세

| Topic | Partitions | Replication | Cleanup Policy | Retention | Compression |
|-------|-----------|-------------|----------------|-----------|-------------|
| portfolio.korea_post.parcel_raw | 6 | 3 | delete | 7d | snappy |
| portfolio.korea_post.parcel_validated | 6 | 3 | delete | 30d | snappy |
| portfolio.korea_post.regional_monthly_volume | 3 | 3 | delete | 90d | snappy |
| portfolio.korea_post.dlq | 3 | 3 | delete | 30d | snappy |

retention이 NYC보다 긴 이유: parcel 시나리오는 월 단위 grain이므로 12개월 비교가 필요하다.

## 메시지 스키마 (raw, JSON)

```json
{
  "base_month": "string (YYYY-MM)",
  "postal_code": "string (5 digits)",
  "region_id": "string",
  "region_name": "string",
  "parcel_volume": "int",
  "nifi_ingest_ts": "string",
  "source_file": "string",
  "lookup_version": "string"
}
```

## 키 정책

- key = `${region_id}_${base_month}` (region-month 단위로 같은 파티션 → Spark 집계 셔플 감소)

## 토픽 생성 명령

```bash
for spec in "parcel_raw:6:604800000" "parcel_validated:6:2592000000" "regional_monthly_volume:3:7776000000" "dlq:3:2592000000"; do
  IFS=":" read -r topic parts retention <<< "$spec"
  docker exec -it lab-kafka-1 kafka-topics.sh \
    --bootstrap-server kafka-1:9092 \
    --create --if-not-exists \
    --topic portfolio.korea_post.$topic \
    --partitions $parts --replication-factor 3 \
    --config cleanup.policy=delete \
    --config retention.ms=$retention \
    --config compression.type=snappy
done
```

## 컨슈머 그룹

- flink-validate-korea-post (Flink validation/enrichment)
- spark-bronze-korea-post (Bronze 적재)
- audit-korea-post (감사·검증)

## 검증

```bash
docker exec -it lab-kafka-1 kafka-console-consumer.sh \
  --bootstrap-server kafka-1:9092 \
  --topic portfolio.korea_post.parcel_raw \
  --from-beginning --max-messages 5
```
EOF

cat > projects/korea-post-parcel/infra/flink/validation_enrichment_contract.md << 'EOF'
# Korea Post Parcel — Flink Validation/Enrichment Contract

## Job Name
`korea_post_parcel_validate_enrich_v1`

## 입력

- Source: Kafka topic `portfolio.korea_post.parcel_raw`
- Consumer Group: `flink-validate-korea-post`
- Watermark: `base_month` 기반(월 단위)이라 wall-clock processing time 사용, `nifi_ingest_ts`로 보조

## 검증 규칙

| 규칙 | 조건 | 처리 |
|------|------|------|
| 기준월 형식 | `YYYY-MM` 파싱 가능 | 위반 → DLQ |
| 우편번호 | 5자리 숫자 정규식 | 위반 → DLQ |
| region_id | lookup 매핑 존재 | 결측 → side output `unknown_region`, region_id = `UNKNOWN` |
| 물량 | parcel_volume ≥ 0 | 위반 → DLQ |
| 중복 | (region_id, base_month, postal_code) 중복 | 위반 → 합산 후 정상 stream에 emit (집계 처리), 원본은 audit topic |

## Enrichment

| 단계 | 내용 |
|------|------|
| region 매핑 갱신 | `region_lookup` broadcast state로 한글 region_name → 영문 region_id 부여 |
| calendar 파생 | `is_peak_season` (1, 9, 12월) boolean 추가 |
| 외부 이벤트 flag | `event_window` (예: 명절·재해) lookup join — 학습 단계에서는 빈 lookup 허용 |

## 출력

- 정상 record → Kafka topic `portfolio.korea_post.parcel_validated`
- 위반 record → `portfolio.korea_post.dlq`
- 중복 합산 audit → `portfolio.korea_post.parcel_validated_audit` (선택)

## 메트릭

- 처리량 (events/min — 월 단위 데이터라 sec 단위는 의미 약함)
- DLQ 비율
- unknown_region 비율
- 중복 합산 건수

## 운영 노트

- region_lookup은 분기마다 갱신
- DLQ 비율 5% 초과 시 알림
EOF

cat > projects/korea-post-parcel/infra/spark/delta_paths.md << 'EOF'
# Korea Post Parcel — Spark/Delta Path Convention

## Lakehouse Root
`/data/lakehouse/scenario-portfolio/korea-post-parcel`

## 계층별 경로

| 계층 | 경로 | Partition Keys | Compaction |
|------|------|----------------|------------|
| Bronze | `bronze/parcel_volume` | `year` (base_month에서 파생) | 월 1회 OPTIMIZE |
| Silver | `silver/parcel_volume` | `year`, `month` (z-order: `region_id`) | 월 1회 OPTIMIZE + Z-ORDER |
| Gold | `gold/regional_monthly_volume` | `year` | 월 1회 OPTIMIZE |
| Features | `features/regional_forecast_features` | `year` | 월 1회 OPTIMIZE |
| Forecast | `outputs/regional_delivery_forecast` | `forecast_year` | 월 1회 OPTIMIZE |
| Queue | `outputs/capacity_plan_queue` | `forecast_year` | 매 적재 시 OPTIMIZE |

## 적재 정책

- Bronze: append only
- Silver: MERGE INTO using `(region_id, base_month, postal_code)` as key
- Gold: overwrite by `year` partition (재계산 시 atomic 교체)
- Features: 동일 (`year` partition overwrite)
- Forecast: append + `(region_id, forecast_month, model_name, model_version)`로 dedup
- Queue: 월 단위 overwrite

## VACUUM

- 30일 이전 파일 정리 (`VACUUM ... RETAIN 720 HOURS`)
- Bronze는 365일 (`RETAIN 8760 HOURS`) — 연간 backfill 대비

## Z-ORDER

- Silver `(region_id, base_month)` — region-month 집계 가속
- Gold `(region_id)`

## 학습자 노트

- local fallback에서는 위 경로 대신 `data/{bronze,silver,gold,features,outputs}/*.csv`를 사용한다.
- Portfolio path로 옮길 때 region 매핑 lookup_version을 컬럼으로 보관해야 권역 통폐합 영향이 격리된다.
EOF

cat > projects/korea-post-parcel/scripts/apply_feedback_loop.py << 'EOF'
"""Korea Post Regional Forecast — Feedback Loop

actual_volume(없으면 forecast_volume + 합성 노이즈)을 회수해
region-level bias를 계산하고 regional_delivery_forecast/capacity_plan_queue를 보정한다.

산출물:
- regional_delivery_forecast_adjusted.csv
- capacity_plan_queue_adjusted.csv
- forecast_bias_log.csv
"""
from __future__ import annotations

import math
import os
import random
from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"
SEED = int(os.environ.get("FEEDBACK_SEED", "13"))


def collect_actuals(forecast: pd.DataFrame) -> pd.DataFrame:
    actuals_path = OUT / "forecast_actuals.csv"
    if actuals_path.exists():
        return pd.read_csv(actuals_path)
    rng = random.Random(SEED)
    sample = forecast.copy()
    base = sample["actual_volume"].fillna(sample["forecast_volume"])
    sample["actual_volume"] = base.apply(
        lambda v: max(0.0, round(float(v) * (1 + rng.uniform(-0.10, 0.10)), 2))
    )
    sample = sample[["region_id", "forecast_month", "actual_volume"]].copy()
    sample.to_csv(actuals_path, index=False)
    return sample


def main() -> None:
    forecast = pd.read_csv(OUT / "regional_delivery_forecast.csv")
    actuals = collect_actuals(forecast)

    merged = forecast.merge(
        actuals.rename(columns={"actual_volume": "actual_observed"}),
        on=["region_id", "forecast_month"],
        how="left",
    )
    merged["actual_observed"] = merged["actual_observed"].fillna(merged["actual_volume"])
    merged["region_bias"] = merged["actual_observed"] - merged["forecast_volume"]

    region_bias = (
        merged.groupby("region_id", as_index=False)["region_bias"]
        .mean()
        .rename(columns={"region_bias": "region_bias_mean"})
    )
    adjusted = merged.merge(region_bias, on="region_id", how="left")
    adjusted["forecast_volume_adjusted"] = (
        adjusted["forecast_volume"] + adjusted["region_bias_mean"]
    ).clip(lower=0).round(2)

    adjusted_out = adjusted[
        ["region_id", "region_name", "forecast_month",
         "forecast_volume", "forecast_volume_adjusted",
         "actual_observed", "region_bias_mean", "model_name", "model_version", "mlflow_run_id"]
    ].copy()
    adjusted_out.to_csv(OUT / "regional_delivery_forecast_adjusted.csv", index=False)

    q = adjusted.copy()
    q["forecast_volume"] = q["forecast_volume_adjusted"]
    q["baseline_processing_capacity"] = (q["forecast_volume"] * 0.88).round(2)
    q["capacity_gap"] = (q["forecast_volume"] - q["baseline_processing_capacity"]).clip(lower=0)
    q["recommended_extra_workers"] = q["capacity_gap"].apply(lambda x: int(math.ceil(float(x) / 4500)))
    q["recommended_extra_vehicles"] = q["capacity_gap"].apply(lambda x: int(math.ceil(float(x) / 12000)))
    max_forecast = max(q["forecast_volume"].max(), 1)
    max_gap = max(q["capacity_gap"].max(), 1)
    q["priority_score"] = (q["forecast_volume"] / max_forecast) * 0.4 + (q["capacity_gap"] / max_gap) * 0.6
    q["risk_level"] = pd.cut(q["priority_score"], bins=[-1, 0.55, 0.75, 2], labels=["LOW", "MEDIUM", "HIGH"]).astype(str)
    q = q.sort_values("priority_score", ascending=False).reset_index(drop=True)
    q["priority_rank"] = q.index + 1
    q["reason"] = q.apply(
        lambda r: f"adjusted forecast {r.forecast_volume:.0f} (region_bias {r.region_bias_mean:+.0f}) vs capacity {r.baseline_processing_capacity:.0f}",
        axis=1,
    )
    cols = ["priority_rank", "region_id", "region_name", "forecast_month",
            "forecast_volume", "baseline_processing_capacity",
            "recommended_extra_workers", "recommended_extra_vehicles",
            "risk_level", "reason", "region_bias_mean"]
    q[cols].to_csv(OUT / "capacity_plan_queue_adjusted.csv", index=False)

    log_row = {
        "run_id": datetime.utcnow().strftime("%Y%m%dT%H%M%SZ"),
        "feedback_count": int(len(actuals)),
        "region_count": int(region_bias["region_id"].nunique()),
        "mean_bias": round(float(region_bias["region_bias_mean"].mean()), 2),
        "abs_mean_bias": round(float(region_bias["region_bias_mean"].abs().mean()), 2),
        "max_bias_region": str(region_bias.loc[region_bias["region_bias_mean"].abs().idxmax(), "region_id"]),
        "next_run_note": "Top 5 priority_rank를 다음 capacity 회의에 노출",
    }
    log_path = OUT / "forecast_bias_log.csv"
    if log_path.exists():
        pd.concat([pd.read_csv(log_path), pd.DataFrame([log_row])], ignore_index=True).to_csv(log_path, index=False)
    else:
        pd.DataFrame([log_row]).to_csv(log_path, index=False)
    print(f"feedback loop run_id={log_row['run_id']} mean_bias={log_row['mean_bias']} regions={log_row['region_count']}")


if __name__ == "__main__":
    main()
EOF
```

#### B-2. 데이터 파이프라인과 MLflow 스크립트

```bash
cat > projects/korea-post-parcel/scripts/download_or_generate_dataset.py << 'EOF'
from __future__ import annotations

from pathlib import Path

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw"
RAW.mkdir(parents=True, exist_ok=True)


def main() -> None:
    note = """# Korea Post Parcel Dataset Placement

## Source
공공데이터포털 (data.go.kr)
파일: 과학기술정보통신부 우정사업본부_전국 우편번호(배달지 기준)별 택배물량
포털 검색어: "우편번호별 택배물량" 또는 "우정사업본부 택배물량"

## How to obtain
1. data.go.kr에 로그인하고 위 데이터셋 페이지로 이동한다.
2. 파일 데이터(csv 또는 xlsx)를 직접 다운로드하거나, OpenAPI를 신청해 인증키를 발급받는다.
3. 다운로드한 파일을 아래 경로에 둔다.

## Local placement
- projects/korea-post-parcel/data/raw/parcel_volume_raw.csv

## Standard columns expected by the pipeline
- base_month     (기준월, YYYY-MM)
- postal_code    (우편번호 5자리 문자열)
- region_id      (영문 지역 코드, 예: SEOUL)
- region_name    (한글 지역명)
- parcel_volume  (월별 건수)

## Korean column → standard column mapping (build_silver.py에서 사용)
- 기준월 / 기준_월     -> base_month
- 우편번호           -> postal_code
- 시도 / 시도명      -> region_name (region_id는 매핑 표로 변환)
- 택배물량 / 물량     -> parcel_volume

## Fallback
공개 파일을 받기 어렵거나 컬럼명이 다르면 `ingest_raw.py`가 동일 standard schema의
deterministic synthetic sample을 생성하므로 학습 흐름은 끊기지 않는다.
"""
    (RAW / "README.txt").write_text(note, encoding="utf-8")
    print("dataset placement note written. Add public file manually or run ingest_raw.py for synthetic fallback.")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/scripts/ingest_raw.py << 'EOF'
from __future__ import annotations

import json
import random
from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw"
RAW.mkdir(parents=True, exist_ok=True)


def synthetic(path: Path) -> pd.DataFrame:
    random.seed(7)
    regions = [("SEOUL", "서울"), ("BUSAN", "부산"), ("DAEGU", "대구"), ("INCHEON", "인천"), ("GWANGJU", "광주"), ("DAEJEON", "대전")]
    months = pd.period_range("2023-01", "2025-06", freq="M")
    rows = []
    for region_id, name in regions:
        for i, month in enumerate(months):
            season = 1.25 if month.month in [1, 9, 12] else 1.0
            trend = 1 + i * 0.01
            base = 60000 + (region_id == "SEOUL") * 35000 + (region_id == "BUSAN") * 18000
            volume = int(base * season * trend + random.randint(-3500, 3500))
            rows.append({"base_month": str(month), "postal_code": f"{random.randint(10000, 69999)}", "region_id": region_id, "region_name": name, "parcel_volume": max(volume, 1)})
    df = pd.DataFrame(rows)
    df.to_csv(path, index=False)
    return df


def main() -> None:
    candidates = sorted(RAW.glob("parcel_volume*.csv"))
    if candidates:
        path = candidates[0]
        df = pd.read_csv(path)
    else:
        path = RAW / "parcel_volume_raw.csv"
        df = synthetic(path)
    profile = {"source_file": path.name, "row_count": int(len(df)), "columns": list(df.columns), "generated_at": datetime.utcnow().isoformat() + "Z"}
    (RAW / "raw_profile.json").write_text(json.dumps(profile, indent=2), encoding="utf-8")
    print(f"parcel raw ready: {path.name} rows={len(df):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/scripts/build_bronze.py << 'EOF'
from __future__ import annotations

from datetime import datetime
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
RAW = BASE / "data" / "raw" / "parcel_volume_raw.csv"
BRONZE = BASE / "data" / "bronze"
BRONZE.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(RAW)
    df["load_id"] = datetime.utcnow().strftime("%Y%m%d%H%M%S")
    df["loaded_at"] = datetime.utcnow().isoformat() + "Z"
    df["source_file"] = RAW.name
    df.to_csv(BRONZE / "bronze_parcel_volume.csv", index=False)
    print(f"bronze written rows={len(df):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/scripts/build_silver.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
BRONZE = BASE / "data" / "bronze" / "bronze_parcel_volume.csv"
SILVER = BASE / "data" / "silver"
SILVER.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(BRONZE)
    df["base_month"] = pd.to_datetime(df["base_month"].astype(str) + "-01", errors="coerce")
    df["postal_code"] = df["postal_code"].astype(str).str.extract(r"(\d{5})")[0]
    df["region_id"] = df["region_id"].astype(str).str.upper().str.strip()
    df["region_name"] = df["region_name"].astype(str).str.strip()
    df["parcel_volume"] = pd.to_numeric(df["parcel_volume"], errors="coerce")
    clean = df[df["base_month"].notna() & df["postal_code"].notna() & df["region_id"].ne("") & (df["parcel_volume"] >= 0)].copy()
    clean.to_csv(SILVER / "silver_parcel_volume.csv", index=False)
    print(f"silver written rows={len(clean):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/scripts/build_gold.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
SILVER = BASE / "data" / "silver" / "silver_parcel_volume.csv"
GOLD = BASE / "data" / "gold"
GOLD.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(SILVER, parse_dates=["base_month"])
    mart = (
        df.groupby(["region_id", "region_name", "base_month"], as_index=False)
        .agg(parcel_volume=("parcel_volume", "sum"), postal_count=("postal_code", "nunique"))
        .sort_values(["region_id", "base_month"])
    )
    mart["avg_volume_per_postal"] = (mart["parcel_volume"] / mart["postal_count"].clip(lower=1)).round(2)
    mart["base_month"] = mart["base_month"].dt.strftime("%Y-%m-%d")
    mart.to_csv(GOLD / "regional_monthly_volume.csv", index=False)
    print(f"gold written rows={len(mart):,}")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/scripts/build_features.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
GOLD = BASE / "data" / "gold" / "regional_monthly_volume.csv"
FEATURES = BASE / "data" / "features"
FEATURES.mkdir(parents=True, exist_ok=True)


def main() -> None:
    df = pd.read_csv(GOLD, parse_dates=["base_month"])
    frames = []
    for region_id, group in df.sort_values("base_month").groupby("region_id"):
        g = group.set_index("base_month").asfreq("MS")
        g["region_id"] = region_id
        g["region_name"] = g["region_name"].ffill().bfill()
        g["parcel_volume"] = g["parcel_volume"].interpolate().ffill().bfill()
        g["lag_1m"] = g["parcel_volume"].shift(1)
        g["lag_3m"] = g["parcel_volume"].shift(3)
        g["lag_12m"] = g["parcel_volume"].shift(12)
        g["rolling_3m"] = g["parcel_volume"].shift(1).rolling(3).mean()
        g["rolling_6m"] = g["parcel_volume"].shift(1).rolling(6).mean()
        g["month_no"] = g.index.month
        g["is_peak_season"] = g["month_no"].isin([1, 9, 12]).astype(int)
        g["actual_volume"] = g["parcel_volume"]
        g["feature_window_end"] = g.index - pd.offsets.MonthBegin(1)
        frames.append(g.reset_index().rename(columns={"base_month": "forecast_month"}))
    features = pd.concat(frames, ignore_index=True).dropna(subset=["lag_1m", "lag_3m", "lag_12m", "rolling_3m", "rolling_6m"])
    features.to_csv(FEATURES / "regional_forecast_features.csv", index=False)
    print(f"features written rows={len(features):,}")


if __name__ == "__main__":
    main()
EOF
```

```bash
cat > projects/korea-post-parcel/scripts/train_regional_forecast.py << 'EOF'
from __future__ import annotations

import json
import math
import os
from datetime import datetime
from pathlib import Path

import joblib
import mlflow
import mlflow.sklearn
import pandas as pd
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error

BASE = Path(__file__).resolve().parents[1]
FEATURES = BASE / "data" / "features" / "regional_forecast_features.csv"
OUT = BASE / "data" / "outputs"
OUT.mkdir(parents=True, exist_ok=True)

FEATURE_COLS = ["lag_1m", "lag_3m", "lag_12m", "rolling_3m", "rolling_6m", "month_no", "is_peak_season"]
EXPERIMENT = "week2_korea_post_parcel_forecast"
REGISTERED_MODEL = "portfolio_korea_post_parcel_forecast"


def mape(actual: pd.Series, pred: pd.Series) -> float:
    mask = actual != 0
    return float((abs(actual[mask] - pred[mask]) / actual[mask]).mean()) if mask.any() else 0.0


def peak_under_forecast_rate(actual: pd.Series, pred: pd.Series) -> float:
    threshold = actual.quantile(0.8)
    peak = actual >= threshold
    return float((pred[peak] < actual[peak]).mean()) if peak.any() else 0.0


def main() -> None:
    df = pd.read_csv(FEATURES, parse_dates=["forecast_month", "feature_window_end"])
    cutoff = df["forecast_month"].quantile(0.75)
    train = df[df["forecast_month"] <= cutoff]
    eval_df = df[df["forecast_month"] > cutoff]
    model = RandomForestRegressor(n_estimators=80, random_state=42, min_samples_leaf=2)
    model.fit(train[FEATURE_COLS], train["actual_volume"])
    pred = pd.Series(model.predict(eval_df[FEATURE_COLS]), index=eval_df.index).clip(lower=0)
    version = datetime.utcnow().strftime("%Y%m%d-%H%M%S")
    metrics = {
        "mae": float(mean_absolute_error(eval_df["actual_volume"], pred)),
        "rmse": float(math.sqrt(mean_squared_error(eval_df["actual_volume"], pred))),
        "mape": mape(eval_df["actual_volume"], pred),
        "weighted_mape": float(abs(eval_df["actual_volume"] - pred).sum() / max(eval_df["actual_volume"].sum(), 1)),
        "peak_under_forecast_rate": peak_under_forecast_rate(eval_df["actual_volume"], pred),
    }
    forecast = eval_df[["region_id", "region_name", "forecast_month", "actual_volume"]].copy()
    forecast["forecast_month"] = forecast["forecast_month"].dt.strftime("%Y-%m-%d")
    forecast["forecast_volume"] = pred.round(2)
    forecast["error"] = (forecast["actual_volume"] - forecast["forecast_volume"]).round(2)
    forecast["model_name"] = REGISTERED_MODEL
    forecast["model_version"] = version
    pd.DataFrame([metrics]).to_csv(OUT / "regional_forecast_metrics.csv", index=False)
    joblib.dump({"model": model, "feature_columns": FEATURE_COLS, "model_version": version}, OUT / "forecast_model.pkl")
    (OUT / "feature_columns.json").write_text(json.dumps(FEATURE_COLS, indent=2), encoding="utf-8")

    mlflow.set_tracking_uri(os.environ.get("MLFLOW_TRACKING_URI", f"file:{(BASE / 'mlruns').resolve()}"))
    mlflow.set_experiment(EXPERIMENT)
    with mlflow.start_run(run_name=f"korea-post-parcel-{version}") as run:
        # mlflow run_id를 forecast/CSV·DDL과 일관되게 기록한 뒤 적재한다.
        forecast["mlflow_run_id"] = run.info.run_id
        forecast = forecast[
            ["region_id", "region_name", "forecast_month", "forecast_volume",
             "actual_volume", "error", "model_name", "model_version", "mlflow_run_id"]
        ]
        forecast.to_csv(OUT / "regional_delivery_forecast.csv", index=False)

        report_md = OUT / "regional_forecast_report.md"
        report_md.write_text(
            "# Korea Post Regional Forecast Evaluation\n\n"
            f"- experiment: {EXPERIMENT}\n"
            f"- registered_model: {REGISTERED_MODEL}\n"
            f"- model_version: {version}\n"
            f"- mlflow_run_id: {run.info.run_id}\n\n"
            "| metric | value |\n|--------|-------|\n"
            + "\n".join(f"| {k} | {v:.4f} |" for k, v in metrics.items()) + "\n",
            encoding="utf-8",
        )

        mlflow.log_params({"feature_set": "regional_forecast_features_v1", "model_type": "RandomForestRegressor", "forecast_horizon_months": 3})
        mlflow.log_metrics(metrics)
        mlflow.log_artifact(str(OUT / "regional_forecast_metrics.csv"))
        mlflow.log_artifact(str(OUT / "feature_columns.json"))
        mlflow.log_artifact(str(report_md))
        try:
            # file-store tracking에서는 model registry가 비활성이므로 실패 시 비등록 폴백.
            mlflow.sklearn.log_model(
                sk_model=model,
                artifact_path="model",
                registered_model_name=REGISTERED_MODEL,
            )
            registered = True
        except Exception as exc:
            print(f"model registry registration skipped: {exc}")
            mlflow.sklearn.log_model(sk_model=model, artifact_path="model")
            registered = False

        summary = {
            "experiment_name": EXPERIMENT,
            "registered_model_name": REGISTERED_MODEL if registered else None,
            "run_id": run.info.run_id,
            "model_version": version,
            "feature_set": "regional_forecast_features_v1",
            "forecast_horizon_months": 3,
            "metrics": metrics,
        }
    (OUT / "mlflow_run_summary.json").write_text(json.dumps(summary, indent=2), encoding="utf-8")
    print(f"regional forecast trained model_version={version} metrics={metrics}")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/scripts/build_capacity_plan_queue.py << 'EOF'
from __future__ import annotations

import math
from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"


def main() -> None:
    df = pd.read_csv(OUT / "regional_delivery_forecast.csv")
    df["baseline_processing_capacity"] = (df["forecast_volume"] * 0.88).round(2)
    df["capacity_gap"] = (df["forecast_volume"] - df["baseline_processing_capacity"]).clip(lower=0)
    df["recommended_extra_workers"] = df["capacity_gap"].apply(lambda x: int(math.ceil(x / 4500)))
    df["recommended_extra_vehicles"] = df["capacity_gap"].apply(lambda x: int(math.ceil(x / 12000)))
    max_forecast = max(df["forecast_volume"].max(), 1)
    max_gap = max(df["capacity_gap"].max(), 1)
    df["priority_score"] = (df["forecast_volume"] / max_forecast) * 0.4 + (df["capacity_gap"] / max_gap) * 0.6
    df["risk_level"] = pd.cut(df["priority_score"], bins=[-1, 0.55, 0.75, 2], labels=["LOW", "MEDIUM", "HIGH"]).astype(str)
    df = df.sort_values("priority_score", ascending=False).reset_index(drop=True)
    df["priority_rank"] = df.index + 1
    df["reason"] = df.apply(lambda r: f"forecast {r.forecast_volume:.0f} parcels vs capacity {r.baseline_processing_capacity:.0f}", axis=1)
    cols = ["priority_rank", "region_id", "region_name", "forecast_month", "forecast_volume", "baseline_processing_capacity", "recommended_extra_workers", "recommended_extra_vehicles", "risk_level", "reason"]
    df[cols].to_csv(OUT / "capacity_plan_queue.csv", index=False)
    print(f"capacity queue written rows={len(df):,}")


if __name__ == "__main__":
    main()
EOF
```

#### B-3. Serving, 검증, 리포트, Airflow 파일

```bash
cat > projects/korea-post-parcel/scripts/load_serving_tables.py << 'EOF'
from __future__ import annotations

import os
from pathlib import Path

import pandas as pd
from sqlalchemy import create_engine, text

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"
GOLD = BASE / "data" / "gold"
DDL = BASE / "infra" / "postgres" / "serving_schema.sql"


def main() -> None:
    url = os.environ.get("DATABASE_URL", "postgresql+psycopg2://portfolio:portfolio@localhost:25432/portfolio")
    try:
        engine = create_engine(url)
        with engine.begin() as conn:
            conn.execute(text(DDL.read_text(encoding="utf-8")))
            for table, csv_path in [
                ("regional_monthly_volume", GOLD / "regional_monthly_volume.csv"),
                ("regional_delivery_forecast", OUT / "regional_delivery_forecast.csv"),
                ("capacity_plan_queue", OUT / "capacity_plan_queue.csv"),
            ]:
                # 두 번째 실행에서 PRIMARY KEY 충돌이 나지 않도록 적재 전 비운다.
                conn.execute(text(f"TRUNCATE TABLE portfolio_korea_post.{table}"))
                pd.read_csv(csv_path).to_sql(
                    table, conn, schema="portfolio_korea_post",
                    if_exists="append", index=False, method="multi",
                )
        print("postgres serving tables loaded")
    except Exception as exc:
        print(f"postgres load skipped: {exc}")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/scripts/warm_redis_cache.py << 'EOF'
from __future__ import annotations

import json
import os
from pathlib import Path

import pandas as pd
import redis

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"


def main() -> None:
    try:
        client = redis.Redis(host=os.environ.get("REDIS_HOST", "localhost"), port=int(os.environ.get("REDIS_PORT", "26379")), decode_responses=True)
        client.ping()
        forecast = pd.read_csv(OUT / "regional_delivery_forecast.csv")
        forecast["month_key"] = forecast["forecast_month"].astype(str).str.slice(0, 7)
        for row in forecast.to_dict(orient="records"):
            key = f"parcel:forecast:{row['region_id']}:{row['month_key']}"
            client.set(key, json.dumps(row, ensure_ascii=False), ex=86400)
        queue = pd.read_csv(OUT / "capacity_plan_queue.csv")
        queue["month_key"] = queue["forecast_month"].astype(str).str.slice(0, 7)
        for month, group in queue.groupby("month_key"):
            client.set(f"parcel:capacity_plan:{month}", group.to_json(orient="records", force_ascii=False), ex=86400)
        print("redis cache warmed")
    except Exception as exc:
        print(f"redis warm skipped: {exc}")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/scripts/generate_report_inputs.py << 'EOF'
from __future__ import annotations

from pathlib import Path

import pandas as pd

BASE = Path(__file__).resolve().parents[1]
OUT = BASE / "data" / "outputs"
DOCS = BASE / "docs"


def main() -> None:
    metrics = pd.read_csv(OUT / "regional_forecast_metrics.csv").iloc[0].to_dict()
    queue = pd.read_csv(OUT / "capacity_plan_queue.csv").head(10)
    report = f"""# Logistics Resource Planning Memo

## Forecast Quality

| Metric | Value |
|--------|-------|
| MAE | {metrics['mae']:.3f} |
| RMSE | {metrics['rmse']:.3f} |
| MAPE | {metrics['mape']:.3f} |
| Peak under-forecast rate | {metrics['peak_under_forecast_rate']:.3f} |

## Top Capacity Actions

{queue.to_markdown(index=False)}

## Interpretation

The queue translates regional monthly forecast into staffing and vehicle planning. HIGH risk regions should be reviewed first for temporary labor, vehicle allocation, and outsourcing.
"""
    (DOCS / "logistics_resource_planning_memo.md").write_text(report, encoding="utf-8")
    print("logistics memo written")


if __name__ == "__main__":
    main()
EOF

cat > projects/korea-post-parcel/infra/postgres/serving_schema.sql << 'EOF'
CREATE SCHEMA IF NOT EXISTS portfolio_korea_post;

CREATE TABLE IF NOT EXISTS portfolio_korea_post.regional_monthly_volume (
    region_id VARCHAR(40) NOT NULL,
    region_name VARCHAR(120) NOT NULL,
    base_month DATE NOT NULL,
    parcel_volume INTEGER NOT NULL,
    postal_count INTEGER,
    avg_volume_per_postal NUMERIC(14, 2),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (region_id, base_month)
);

CREATE TABLE IF NOT EXISTS portfolio_korea_post.regional_delivery_forecast (
    region_id VARCHAR(40) NOT NULL,
    region_name VARCHAR(120),
    forecast_month DATE NOT NULL,
    forecast_volume NUMERIC(14, 2) NOT NULL,
    actual_volume NUMERIC(14, 2),
    error NUMERIC(14, 2),
    model_name VARCHAR(80) NOT NULL,
    model_version VARCHAR(80) NOT NULL,
    mlflow_run_id VARCHAR(80),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (region_id, forecast_month, model_name, model_version)
);

CREATE TABLE IF NOT EXISTS portfolio_korea_post.capacity_plan_queue (
    priority_rank INTEGER NOT NULL,
    region_id VARCHAR(40) NOT NULL,
    region_name VARCHAR(120) NOT NULL,
    forecast_month DATE NOT NULL,
    forecast_volume NUMERIC(14, 2),
    baseline_processing_capacity NUMERIC(14, 2),
    recommended_extra_workers INTEGER NOT NULL,
    recommended_extra_vehicles INTEGER NOT NULL,
    risk_level VARCHAR(20) NOT NULL,
    reason TEXT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (region_id, forecast_month)
);
EOF

cat > projects/korea-post-parcel/infra/api/app.py << 'EOF'
from __future__ import annotations

import json
import os
from pathlib import Path

import pandas as pd
import redis
from fastapi import FastAPI, HTTPException
from sqlalchemy import create_engine, text

APP_ROOT = Path(__file__).resolve().parents[2]
OUT = APP_ROOT / "data" / "outputs"
app = FastAPI(title="Week 2 Korea Post Parcel API", version="0.1.0")


def redis_client():
    return redis.Redis(host=os.getenv("REDIS_HOST", "redis"), port=int(os.getenv("REDIS_PORT", "6379")), decode_responses=True)


def db_engine():
    url = os.getenv("DATABASE_URL") or (
        f"postgresql+psycopg2://{os.getenv('POSTGRES_USER', 'portfolio')}:{os.getenv('POSTGRES_PASSWORD', 'portfolio')}"
        f"@{os.getenv('POSTGRES_HOST', 'postgres')}:{os.getenv('POSTGRES_PORT', '5432')}/{os.getenv('POSTGRES_DB', 'portfolio')}"
    )
    return create_engine(url)


@app.get("/health")
def health() -> dict[str, object]:
    return {"status": "ok", "service": "korea-post-parcel"}


@app.get("/parcel/forecast")
def forecast(region_id: str, month: str) -> dict[str, object]:
    key = f"parcel:forecast:{region_id}:{month}"
    try:
        cached = redis_client().get(key)
        if cached:
            return {"source": "redis", "data": json.loads(cached)}
    except Exception:
        pass
    try:
        with db_engine().begin() as conn:
            row = conn.execute(
                text("SELECT * FROM portfolio_korea_post.regional_delivery_forecast WHERE region_id=:r AND TO_CHAR(forecast_month, 'YYYY-MM')=:m LIMIT 1"),
                {"r": region_id, "m": month},
            ).mappings().first()
            if row:
                return {"source": "postgres", "data": dict(row)}
    except Exception:
        pass
    path = OUT / "regional_delivery_forecast.csv"
    if path.exists():
        df = pd.read_csv(path)
        hit = df[(df.region_id.astype(str) == region_id) & (df.forecast_month.astype(str).str.slice(0, 7) == month)]
        if not hit.empty:
            return {"source": "csv", "data": hit.iloc[0].to_dict()}
    raise HTTPException(status_code=404, detail="forecast not found")


@app.get("/parcel/capacity-plan")
def capacity_plan(month: str) -> dict[str, object]:
    key = f"parcel:capacity_plan:{month}"
    try:
        cached = redis_client().get(key)
        if cached:
            return {"source": "redis", "data": json.loads(cached)}
    except Exception:
        pass
    path = OUT / "capacity_plan_queue.csv"
    if path.exists():
        df = pd.read_csv(path)
        rows = df[df.forecast_month.astype(str).str.slice(0, 7) == month].head(50).to_dict(orient="records")
        return {"source": "csv", "data": rows}
    raise HTTPException(status_code=404, detail="capacity plan not found")
EOF

cat > projects/korea-post-parcel/infra/api/Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir fastapi "uvicorn[standard]" pandas sqlalchemy psycopg2-binary redis
# build context는 프로젝트 루트(docker-compose context: ../..)이므로
# infra/api와 data만 명시적으로 복사한다.
COPY infra/api /app/infra/api
COPY data      /app/data
ENV PYTHONPATH=/app
CMD ["uvicorn", "infra.api.app:app", "--host", "0.0.0.0", "--port", "8000"]
EOF

cat > projects/korea-post-parcel/infra/api/docker-compose.parcel-api.yml << 'EOF'
services:
  parcel-api:
    build:
      context: ../..
      dockerfile: infra/api/Dockerfile
    ports:
      - "8102:8000"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_DB: portfolio
      POSTGRES_USER: portfolio
      POSTGRES_PASSWORD: portfolio
      REDIS_HOST: redis
    depends_on:
      - postgres
      - redis
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: portfolio
      POSTGRES_USER: portfolio
      POSTGRES_PASSWORD: portfolio
    ports:
      - "25432:5432"
  redis:
    image: redis:7
    ports:
      - "26379:6379"
EOF
```

```bash
cat > projects/korea-post-parcel/verify/verify_raw_profile.py << 'EOF'
from pathlib import Path
import json

profile = json.loads((Path(__file__).resolve().parents[1] / "data" / "raw" / "raw_profile.json").read_text(encoding="utf-8"))
assert profile["row_count"] > 0
assert "parcel_volume" in profile["columns"]
print("raw profile OK")
EOF

cat > projects/korea-post-parcel/verify/verify_region_standardization.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "silver" / "silver_parcel_volume.csv")
assert len(df) > 0
assert df["postal_code"].astype(str).str.match(r"^\d{5}$").all()
assert (df["parcel_volume"] >= 0).all()
print("region standardization OK")
EOF

cat > projects/korea-post-parcel/verify/verify_regional_monthly_mart.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "gold" / "regional_monthly_volume.csv")
assert not df.duplicated(["region_id", "base_month"]).any()
assert (df["parcel_volume"] >= 0).all()
print("regional monthly mart OK")
EOF

cat > projects/korea-post-parcel/verify/verify_feature_leakage.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "features" / "regional_forecast_features.csv", parse_dates=["forecast_month", "feature_window_end"])
assert (df["feature_window_end"] < df["forecast_month"]).all()
assert "future_volume" not in df.columns
print("feature leakage OK")
EOF

cat > projects/korea-post-parcel/verify/verify_mlflow_run.py << 'EOF'
from pathlib import Path
import json

summary = json.loads((Path(__file__).resolve().parents[1] / "data" / "outputs" / "mlflow_run_summary.json").read_text(encoding="utf-8"))
assert summary["experiment_name"] == "week2_korea_post_parcel_forecast"
assert summary["run_id"]
assert "mae" in summary["metrics"]
print("mlflow summary OK")
EOF

cat > projects/korea-post-parcel/verify/verify_forecast_outputs.py << 'EOF'
from pathlib import Path
import pandas as pd

base = Path(__file__).resolve().parents[1] / "data" / "outputs"
forecast = pd.read_csv(base / "regional_delivery_forecast.csv")
queue = pd.read_csv(base / "capacity_plan_queue.csv")
assert len(forecast) > 0
assert len(queue) > 0
assert (forecast["forecast_volume"] >= 0).all()
assert queue["priority_rank"].is_monotonic_increasing
print("forecast outputs OK")
EOF

cat > projects/korea-post-parcel/verify/verify_serving_postgres.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "outputs" / "regional_delivery_forecast.csv")
assert len(df) > 0
print("postgres serving fallback OK")
EOF

cat > projects/korea-post-parcel/verify/verify_serving_redis.py << 'EOF'
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path(__file__).resolve().parents[1] / "data" / "outputs" / "capacity_plan_queue.csv")
assert "risk_level" in df.columns
print("redis serving fallback OK")
EOF

cat > projects/korea-post-parcel/infra/airflow/korea_post_week2_dag.py << 'EOF'
from __future__ import annotations

from datetime import datetime

try:
    from airflow import DAG
    from airflow.operators.bash import BashOperator
except Exception:
    DAG = None

COMMANDS = [
    "python projects/korea-post-parcel/scripts/ingest_raw.py",
    "python projects/korea-post-parcel/scripts/build_bronze.py",
    "python projects/korea-post-parcel/scripts/build_silver.py",
    "python projects/korea-post-parcel/scripts/build_gold.py",
    "python projects/korea-post-parcel/scripts/build_features.py",
    "python projects/korea-post-parcel/scripts/train_regional_forecast.py",
    "python projects/korea-post-parcel/scripts/build_capacity_plan_queue.py",
    "python projects/korea-post-parcel/scripts/load_serving_tables.py",
    "python projects/korea-post-parcel/scripts/warm_redis_cache.py",
    "python projects/korea-post-parcel/scripts/generate_report_inputs.py",
]

if DAG:
    with DAG("week2_korea_post_parcel", start_date=datetime(2026, 5, 1), schedule=None, catchup=False) as dag:
        prev = None
        for i, command in enumerate(COMMANDS, 1):
            task = BashOperator(task_id=f"step_{i:02d}", bash_command=command)
            if prev:
                prev >> task
            prev = task


if __name__ == "__main__":
    assert COMMANDS[-1].endswith("generate_report_inputs.py")
    print("korea post dag validation OK")
EOF
```

## Week 2 통합 검증

Week 2의 정합성은 데이터 계층, forecast output, MLflow lineage, serving API, 운영 리포트가 같은 grain과 같은 business question을 공유하는지로 판단한다.

| 검증 영역 | 확인 질문 | 기대 상태 |
|-----------|-----------|-----------|
| 데이터 계층 | raw, Bronze, Silver, Gold 책임이 분리되어 있는가 | 원천 보존, 정제, mart, feature가 구분된다 |
| grain 정합성 | forecast output의 시간/지역 grain이 Gold mart와 일치하는가 | zone-hour 또는 region-month 기준으로 join 가능하다 |
| leakage control | forecast 기준 이후 정보가 feature에 섞이지 않았는가 | lag/rolling feature가 과거 window만 사용한다 |
| metric 정합성 | 평가 지표가 evaluation actual만 사용해 계산되는가 | train period와 evaluation period가 분리되어 있다 |
| MLflow lineage | experiment, run, params, metrics, artifacts가 남는가 | `mlflow_run_summary.json`과 MLflow UI가 일치한다 |
| backfill | 누락 또는 지연 도착 데이터 재처리 기준이 있는가 | 대상 기간과 key overwrite 기준이 문서화되어 있다 |
| PostgreSQL serving | 운영 테이블에서 forecast와 queue가 조회되는가 | API fallback 없이 DB 조회 가능 |
| Redis serving | 최신 forecast/cache key가 생성되는가 | 반복 조회가 Redis hit로 처리 가능 |
| API | Docker Compose 안에서 endpoint가 응답하는가 | `/health`, forecast, plan endpoint가 200 |
| report grounding | 운영 리포트가 forecast와 queue를 근거로 하는가 | 피크, 부족 지역, 리소스 권고가 output table에서 추적된다 |
| infra contract | NiFi/Kafka/Flink/Spark contract 4종이 작성되어 있는가 | flow/topic/validation/delta_paths 모두 본문 표·코드와 일치 |
| ROI/risks | ROI 가정·산식·리스크·완화가 문서화되어 있는가 | `roi_and_risks.md`가 5개 리스크와 완화 방안을 포함 |
| feedback loop | actual을 회수해 bias-corrected forecast/queue가 만들어지는가 | `apply_feedback_loop.py` 실행 후 adjusted CSV 2개 + bias log 1개 생성 |

검증 명령은 다음 순서로 실행한다.

```bash
python projects/nyc-tlc-demand/verify/verify_raw_profile.py
python projects/nyc-tlc-demand/verify/verify_silver_quality.py
python projects/nyc-tlc-demand/verify/verify_zone_hour_mart.py
python projects/nyc-tlc-demand/verify/verify_feature_leakage.py
python projects/nyc-tlc-demand/verify/verify_mlflow_run.py
python projects/nyc-tlc-demand/verify/verify_forecast_outputs.py
python projects/nyc-tlc-demand/verify/verify_serving_postgres.py
python projects/nyc-tlc-demand/verify/verify_serving_redis.py

python projects/korea-post-parcel/verify/verify_raw_profile.py
python projects/korea-post-parcel/verify/verify_region_standardization.py
python projects/korea-post-parcel/verify/verify_regional_monthly_mart.py
python projects/korea-post-parcel/verify/verify_feature_leakage.py
python projects/korea-post-parcel/verify/verify_mlflow_run.py
python projects/korea-post-parcel/verify/verify_forecast_outputs.py
python projects/korea-post-parcel/verify/verify_serving_postgres.py
python projects/korea-post-parcel/verify/verify_serving_redis.py
```

API 검증 예시는 다음이다.

```bash
# NYC API
cd projects/nyc-tlc-demand/infra/api
docker compose -f docker-compose.nyc-api.yml up -d --build
curl "http://localhost:8101/health"
curl "http://localhost:8101/nyc/forecast?zone_id=161&date=2025-01-15&hour=18"
curl "http://localhost:8101/nyc/resource-plan?date=2025-01-15"

# Korea Post API
cd ../../../korea-post-parcel/infra/api
docker compose -f docker-compose.parcel-api.yml up -d --build
curl "http://localhost:8102/health"
curl "http://localhost:8102/parcel/forecast?region_id=SEOUL&month=2025-02"
curl "http://localhost:8102/parcel/capacity-plan?month=2025-02"
```

## 컨설팅 해석 메모

Week 2의 고객은 "예측 모델"을 원하는 것이 아니라 "운영 리소스를 어디에 먼저 배치할지"를 원한다. 따라서 좋은 산출물은 forecast metric만 보여주지 않는다.

NYC TLC 시나리오에서는 다음 메시지가 중요하다.

> zone-hour forecast는 dispatch team의 사전 배치 판단을 돕기 위한 운영 테이블이다. MAE는 모델 품질의 내부 지표이고, 임원과 운영자가 보는 지표는 피크 시간대 과소예측률, 추가 기사 권고 수, 서비스 수준 위험 구역이다.

Korea Post 시나리오에서는 다음 메시지가 중요하다.

> region-month forecast는 장기 투자 의사결정 이전의 단기 리소스 계획 도구다. forecast가 완벽하지 않더라도 과소예측 위험 지역과 capacity gap을 조기에 보여주면 인력, 차량, 외주 물량 조정의 리드타임을 확보할 수 있다.

MLflow는 이 두 메시지를 기술적으로 뒷받침한다. 모델이 언제, 어떤 feature와 기간으로 학습되었고, 어떤 metric과 artifact를 남겼는지 설명할 수 있어야 forecast 결과를 고객 조직이 신뢰한다.

## 다음 주 연결점

Week 3는 상권 분석과 VOC/RAG 시나리오로 확장한다. Week 2에서 익힌 시간/지역 mart, forecast feature, MLflow lineage, PostgreSQL/Redis/API serving 패턴은 다음과 같이 재사용된다.

| Week 2 자산 | Week 3 재사용 |
|-------------|---------------|
| region/time mart | 상권-시간대 매출/유동인구 mart |
| leakage control | 시점 이후 매출/리뷰를 feature에 넣지 않는 기준 |
| MLflow lineage | 분석/모델 결과의 재현성 설명 |
| Redis/API serving | 대시보드 또는 운영 조회 endpoint |
| resource queue | location/action recommendation queue |
| executive report | 고객 제안서와 임원 보고 구조 |
| infra contract 4종 (NiFi/Kafka/Flink/Spark) | 시나리오마다 동일 4종 contract를 만들고 차이점만 갱신 |
| ROI/risks 패턴 | 매출/유동인구·VOC 시나리오의 ROI 가정·리스크 표 회수 |
| forecast feedback loop | VOC 분류 결과/추천 acceptance를 회수해 다음 회차 score 보정 |
