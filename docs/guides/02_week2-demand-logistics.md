# Week 2 - 수요 예측과 물류 운영 시나리오

## 목적

이 문서는 Scenario Pipeline Portfolio Build의 2주차 학습 가이드다. 목표는 이동 데이터와 지역 물류 데이터를 활용해 수요 예측과 운영 의사결정 지원 역량을 학습하는 것이다.

- NYC TLC Trip Record Data
- 우정사업본부 전국 우편번호별 택배물량 데이터

Week 2는 데이터 규모, 파티셔닝, 시간 기반 mart, backfill 관점, 운영 리포트 작성에 초점을 둔다. 컨설팅 목표는 고객사가 수요 예측 결과를 기반으로 인력, 차량, 지역 리소스, 서비스 수준을 계획할 수 있게 돕는 것이다.

## 이번 주 고객 문제

### 이동 수요 예측

모빌리티 또는 운송 고객사는 지역과 시간대별 수요를 예측해 기사, 차량, 고객 지원 리소스를 배치하고 싶어 한다. 산출물은 운영팀의 인력 배치와 서비스 커버리지 의사결정을 지원해야 한다.

### 지역별 택배 물량 예측

물류 고객사는 지역별 택배 물량 패턴을 파악하고 월별, 계절별 리소스를 계획하고 싶어 한다. 산출물은 물류 거점, 인력, 서비스 수준 관리에 활용될 수 있어야 한다.

## 대상 데이터셋과 시나리오

| 시나리오 | 데이터셋 | 비즈니스 산출물 |
|----------|----------|----------------|
| 해외 3 | NYC TLC Trip Record Data | zone-hour demand mart, forecast result table, 운영 인력 배치 리포트 |
| 국내 1 | 우정사업본부 전국 우편번호별 택배물량 | regional delivery forecast, 물류 리소스 계획 리포트 |

## 학습 목표

- 대용량 공개 데이터셋의 ingestion과 partitioning 계획을 세운다.
- 시간 기반 Bronze, Silver, Gold 계층을 설계한다.
- 운영 레코드에 대한 품질 체크를 정의한다.
- 시간과 지역 기준의 demand mart를 설계한다.
- baseline forecasting 방법을 정의하거나 학습한다.
- forecast output을 리소스 계획 권고로 해석한다.
- backfill과 재처리 기준을 문서화한다.

## 산출물 목록

- `projects/nyc-tlc-demand/README.md`
- `projects/nyc-tlc-demand/docs/demand_forecast_report.md`
- `projects/nyc-tlc-demand/docs/backfill_and_quality_notes.md`
- `projects/korea-post-parcel/README.md`
- `projects/korea-post-parcel/docs/regional_delivery_forecast_report.md`
- `projects/korea-post-parcel/docs/logistics_resource_planning_memo.md`

위 경로는 구현을 시작할 때 생성한다. 이 가이드는 학습과 산출물 작성 기준을 정의한다.

## End-to-End 실습 원칙

Week 2는 `study-data-pipeline`에서 학습한 데이터 수집, 정제, 적재 역량과 `study-ml-pipeline`에서 학습한 AI/ML workflow를 연결한다. 목표는 이동/물류 원천 데이터를 forecast output과 운영 컨설팅 제안으로 전환하는 것이다.

```text
데이터 원천 수집
-> raw/Bronze 적재
-> Silver 정제와 표준화
-> Gold demand mart 생성
-> forecasting feature dataset 생성
-> baseline forecast model 수행
-> forecast output table 생성
-> 운영 리포트 작성
-> consulting proposal 문구 작성
```

`study-data-pipeline`에서 재사용하는 역량은 source profiling, partitioning, schema validation, incremental/backfill policy, Bronze/Silver/Gold modeling이다. `study-ml-pipeline`에서 재사용하는 역량은 time-aware split, leakage control, feature generation, baseline training, metric reporting, model output 저장이다.

## 공통 구현 구조

Week 2 구현을 시작할 때는 아래 구조를 기준으로 생성한다. 원천 데이터와 생성 산출물은 기본적으로 Git에 커밋하지 않고, README와 report에는 입수 방법, 재현 명령, 품질 한계, forecast 해석을 남긴다.

```text
projects/
  nyc-tlc-demand/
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
      train_forecast_baseline.py
      generate_report_inputs.py
    verify/
      verify_raw_profile.py
      verify_silver_quality.py
      verify_zone_hour_mart.py
      verify_forecast_outputs.py
    docs/
      demand_forecast_report.md
      backfill_and_quality_notes.md
  korea-post-parcel/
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
      train_regional_forecast.py
      generate_report_inputs.py
    verify/
      verify_raw_profile.py
      verify_region_standardization.py
      verify_regional_monthly_mart.py
      verify_forecast_outputs.py
    docs/
      regional_delivery_forecast_report.md
      logistics_resource_planning_memo.md
```

## Day 1 - NYC TLC 데이터 수집, Profiling, 파티셔닝 구현

### 수행 내용

- TLC Trip Record Data와 zone reference data의 입수 경로를 확인하고 README에 기록한다.
- raw file을 ignored path에 저장하고 파일 기간, 포맷, row count를 profile한다.
- Bronze layer는 원천 컬럼과 load metadata를 보존하도록 만든다.
- pickup date, month, zone 기준의 partitioning 정책을 구현한다.
- Silver 정제 규칙을 구현한다.
  - pickup/dropoff timestamp 누락
  - 불가능한 운행 시간
  - 잘못된 이동 거리
  - 잘못된 요금
  - 누락 또는 잘못된 zone ID
- 전체 처리 전 manageable sample 기준의 실행 경로를 만든다.
- backfill과 late-arriving file 처리 가정을 `backfill_and_quality_notes.md`에 기록한다.

### 구현 파일

- `projects/nyc-tlc-demand/scripts/ingest_raw.py`
- `projects/nyc-tlc-demand/scripts/build_bronze.py`
- `projects/nyc-tlc-demand/scripts/build_silver.py`
- `projects/nyc-tlc-demand/verify/verify_raw_profile.py`
- `projects/nyc-tlc-demand/verify/verify_silver_quality.py`
- `projects/nyc-tlc-demand/docs/backfill_and_quality_notes.md`

### 처리 흐름

1. raw trip file과 zone lookup file의 출처, 기간, 파일명을 README에 기록한다.
2. `ingest_raw.py`로 raw file 존재 여부, schema, sample row를 확인한다.
3. `build_bronze.py`로 원천 보존 dataset과 load metadata를 만든다.
4. `build_silver.py`로 유효한 trip record, pickup/dropoff time, zone, fare, distance를 정제한다.
5. partitioning 기준을 pickup month와 pickup date 중심으로 정하고 재처리 범위를 문서화한다.
6. verify script로 raw/Bronze row count, invalid timestamp, invalid zone, invalid fare/distance를 검증한다.

### 완료 기준

- 원천 스키마와 파일 가정이 문서화되어 있다.
- 파티셔닝 전략의 이유가 설명되어 있다.
- Silver 품질 규칙이 비즈니스 영향과 함께 정리되어 있다.
- sample-first 처리 계획이 정의되어 있다.
- Day 2의 `zone_hour_demand` Gold mart가 사용할 Silver trip dataset이 생성되어 있다.

## Day 2 - Zone-Hour Demand Mart와 Forecast Feature 구현

### 수행 내용

- Day 1의 Silver trip dataset을 입력으로 `zone_hour_demand` Gold mart를 생성한다.
- 운영 의사결정에 필요한 집계 컬럼을 만든다.
  - pickup date
  - pickup hour
  - pickup zone
  - trip count
  - average fare
  - average distance
  - invalid record count
- forecasting feature dataset을 생성한다.
  - lag demand
  - rolling average demand
  - weekday/hour seasonality
  - holiday 또는 event placeholder
  - zone-level trend
- row count, date completeness, zone coverage 검증을 구현한다.
- 누락 기간 또는 지연 도착 파일 처리 방식을 문서화한다.

### 구현 파일

- `projects/nyc-tlc-demand/scripts/build_gold.py`
- `projects/nyc-tlc-demand/scripts/build_features.py`
- `projects/nyc-tlc-demand/verify/verify_zone_hour_mart.py`
- `projects/nyc-tlc-demand/docs/backfill_and_quality_notes.md`

### 처리 흐름

1. Silver trip dataset을 pickup zone, date, hour 기준으로 집계한다.
2. `zone_hour_demand` mart에 demand count와 운영 참고 지표를 저장한다.
3. date-hour-zone grid를 기준으로 누락 시간대와 zone coverage를 확인한다.
4. forecast 기준 시점을 정하고 lag/rolling feature를 만든다.
5. feature 생성 시 forecast 기준 이후의 demand가 섞이지 않도록 window를 제한한다.
6. mart와 feature dataset의 row count, key uniqueness, null rate를 검증한다.

### 검증 방법

- `zone_hour_demand`의 trip count 합계가 Silver trip count와 reconciliation되는지 확인한다.
- date, hour, zone key 조합이 중복되지 않는지 확인한다.
- feature dataset의 lag와 rolling window가 기준 시점 이전 데이터만 사용하는지 확인한다.
- backfill 대상 기간을 재처리했을 때 같은 key의 결과가 idempotent하게 갱신되는지 확인한다.

### 완료 기준

- `zone_hour_demand` Gold mart가 생성되어 있다.
- forecast feature dataset이 Day 3 baseline model 입력으로 사용할 수 있게 생성되어 있다.
- 시간과 zone completeness 품질 체크가 문서화되어 있다.
- 데이터 gap과 backfill 처리 방식이 설명되어 있다.
- mart의 비즈니스 활용 사례가 정리되어 있다.

## Day 3 - NYC TLC Forecast Output, 운영 리포트, Proposal 구현

### 수행 내용

- Day 2의 forecast feature dataset을 입력으로 baseline forecasting workflow를 수행한다.
- baseline forecasting 방법을 선택하고 구현한다.
  - lag feature
  - rolling average
  - weekday/hour seasonality
  - simple regression 또는 time-series baseline
- forecast horizon과 평가 지표를 정의하고 metric을 저장한다.
- `demand_forecast` output table을 생성한다.
- 운영 인력 배치 리포트를 작성한다.
- consulting proposal 문구를 작성해 forecast output이 고객사의 인력, 차량, 서비스 수준 의사결정에 어떻게 쓰이는지 설명한다.

### 구현 파일

- `projects/nyc-tlc-demand/scripts/train_forecast_baseline.py`
- `projects/nyc-tlc-demand/scripts/generate_report_inputs.py`
- `projects/nyc-tlc-demand/verify/verify_forecast_outputs.py`
- `projects/nyc-tlc-demand/docs/demand_forecast_report.md`

### 처리 흐름

1. time-aware train/evaluation split을 정의한다.
2. lag/rolling/seasonality feature로 baseline forecast를 생성한다.
3. `demand_forecast` table에 zone_id, forecast_timestamp, horizon, forecast_trip_count, actual_trip_count, error, model_version을 저장한다.
4. MAE, RMSE, MAPE 또는 business-friendly error metric을 계산한다.
5. 피크 시간대와 과소 예측 위험 구간을 report input으로 추출한다.
6. `demand_forecast_report.md`에 인력 배치, 피크 대비, 커버리지, 한계, 다음 단계를 작성한다.

### 검증 방법

- forecast output의 zone_id와 forecast_timestamp가 `zone_hour_demand`와 연결되는지 확인한다.
- evaluation 구간의 actual 값만 metric에 사용되는지 확인한다.
- model feature가 forecast timestamp 이후 정보를 사용하지 않는지 확인한다.
- report의 운영 권고가 forecast output과 metric을 근거로 작성되었는지 확인한다.

### 완료 기준

- feature와 forecast horizon 정의가 문서화되어 있다.
- `demand_forecast` output table이 생성되어 있다.
- 평가 지표가 계산되고 설명되어 있다.
- 운영 인력 배치 리포트에 실행 액션과 한계가 포함되어 있다.
- consulting proposal에 고객 문제, forecast 산출물, 운영 활용, 다음 단계가 연결되어 있다.

## Day 4 - Korea Post 데이터 수집, 표준화, Regional Mart 구현

### 수행 내용

- 택배 물량 데이터의 원천, 필드, 접근 가정, 라이선스 메모를 README에 기록한다.
- raw file을 ignored path에 저장하고 row count, 기간, 지역 범위를 profile한다.
- Bronze layer는 원천 컬럼과 load metadata를 보존하도록 만든다.
- 지역, 우편번호, 월, 물량 표준화 규칙을 구현한다.
- Silver quality check를 구현한다.
  - 지역명 누락
  - 우편번호 형식 오류
  - region-month 중복
  - 물량 이상치
  - 행정구역명 불일치
- 지역별 월간 Gold mart를 생성한다.
- regional forecasting feature dataset을 생성한다.

### 구현 파일

- `projects/korea-post-parcel/scripts/ingest_raw.py`
- `projects/korea-post-parcel/scripts/build_bronze.py`
- `projects/korea-post-parcel/scripts/build_silver.py`
- `projects/korea-post-parcel/scripts/build_gold.py`
- `projects/korea-post-parcel/scripts/build_features.py`
- `projects/korea-post-parcel/verify/verify_raw_profile.py`
- `projects/korea-post-parcel/verify/verify_region_standardization.py`
- `projects/korea-post-parcel/verify/verify_regional_monthly_mart.py`

### 처리 흐름

1. raw file의 출처, 기간, 지역 단위, 갱신 주기를 README에 기록한다.
2. `ingest_raw.py`와 `build_bronze.py`로 원천 보존 layer를 만든다.
3. `build_silver.py`로 우편번호, 행정구역명, 월, 물량을 표준화한다.
4. `build_gold.py`로 region-month grain의 delivery volume mart를 만든다.
5. `build_features.py`로 lag volume, rolling average, seasonality, peak season flag, region trend를 만든다.
6. verify script로 region-month uniqueness, volume anomaly, null region, postal code format을 검증한다.

### 검증 방법

- Bronze row count가 raw row count와 일치하는지 확인한다.
- Silver의 region, postal_code, month가 표준 형식을 만족하는지 확인한다.
- regional monthly mart의 region-month key가 중복되지 않는지 확인한다.
- feature dataset이 Day 5 forecast 입력으로 사용할 수 있게 target period와 feature period를 분리했는지 확인한다.

### 완료 기준

- 원천 가정과 라이선스 메모가 문서화되어 있다.
- 지역/우편번호 표준화 규칙이 구현되어 있다.
- regional monthly mart와 forecast feature dataset이 생성되어 있다.
- 품질 리스크가 물류 계획 의사결정과 연결되어 있다.

## Day 5 - Regional Forecast, 물류 리포트, Consulting Proposal 구현

### 수행 내용

- Day 4의 regional feature dataset을 입력으로 regional forecast workflow를 수행한다.
- 택배 물량 예측 feature를 사용한다.
  - lag volume
  - rolling average
  - month/seasonality
  - region-level trend
  - peak season flag
- 지역별 forecast output table을 생성한다.
- 물류 리소스 계획 리포트와 consulting proposal memo를 작성한다.
- Korea Post 시나리오와 NYC TLC 시나리오의 재사용 가능 패턴을 비교한다.

### 구현 파일

- `projects/korea-post-parcel/scripts/train_regional_forecast.py`
- `projects/korea-post-parcel/scripts/generate_report_inputs.py`
- `projects/korea-post-parcel/verify/verify_forecast_outputs.py`
- `projects/korea-post-parcel/docs/regional_delivery_forecast_report.md`
- `projects/korea-post-parcel/docs/logistics_resource_planning_memo.md`

### 처리 흐름

1. time-aware train/evaluation split을 정의한다.
2. region-month grain으로 baseline forecast를 생성한다.
3. `regional_delivery_forecast` table에 region_id, forecast_month, horizon, forecast_volume, actual_volume, error, model_version을 저장한다.
4. 지역별 forecast error와 peak season risk를 계산한다.
5. report input으로 capacity shortage 후보, 증원 필요 지역, service-level risk를 추출한다.
6. `regional_delivery_forecast_report.md`에 결과와 한계를 작성한다.
7. `logistics_resource_planning_memo.md`에 물류 거점, 인력, 차량, SLA 계획 관점의 consulting proposal 문구를 작성한다.

### 검증 방법

- forecast output의 region_id와 forecast_month가 regional monthly mart와 연결되는지 확인한다.
- metric 계산에 evaluation period actual만 사용되는지 확인한다.
- forecast 결과가 report의 지역별 액션과 일치하는지 확인한다.
- logistics proposal이 데이터 품질 한계, forecast confidence, 운영 활용 방식을 함께 설명하는지 확인한다.

### 완료 기준

- `regional_delivery_forecast` output table이 생성되어 있다.
- forecast 방법과 metrics가 계산 및 문서화되어 있다.
- 물류 리소스 계획 메모에 지역별 액션, 리스크, 다음 단계가 포함되어 있다.
- Week 4에서 재사용할 demand forecasting 템플릿 메모가 작성되어 있다.

## 최종 정합성 검증

Week 2의 정합성은 데이터 계층, forecast output, 운영 리포트, consulting proposal이 같은 시간/지역 grain과 같은 business question을 공유하는지로 판단한다.

| 검증 영역 | 확인 질문 | 기대 상태 |
|-----------|-----------|-----------|
| 데이터 계층 | raw, Bronze, Silver, Gold의 책임이 분리되어 있는가 | 원천 보존, 정제, demand mart, feature dataset이 구분된다 |
| grain 정합성 | forecast output의 시간/지역 grain이 Gold mart와 일치하는가 | zone-hour 또는 region-month 기준으로 join 가능하다 |
| leakage control | forecast 기준 시점 이후 정보가 feature에 섞이지 않았는가 | lag/rolling feature가 과거 window만 사용한다 |
| metric 정합성 | 평가 지표가 evaluation actual만 사용해 계산되는가 | train period와 evaluation period가 분리되어 있다 |
| backfill | 누락 또는 지연 도착 데이터 재처리 기준이 있는가 | 대상 기간과 key overwrite 기준이 문서화되어 있다 |
| report grounding | 운영 리포트가 forecast output과 metric을 근거로 하는가 | 피크, 부족 지역, 리소스 권고가 output table에서 추적된다 |
| proposal reuse | consulting proposal이 고객 문제, 산출물, 운영 의사결정을 연결하는가 | 다른 모빌리티/물류 고객에게 재사용 가능한 문구다 |

## 검증 체크리스트

- 시간과 지역 dimension이 표준화되어 있다.
- forecast output에 안정적인 region 또는 zone identifier가 있다.
- backfill과 late data 가정이 문서화되어 있다.
- 품질 규칙이 운영 의사결정을 보호한다.
- 리포트가 forecast를 인력, 리소스 배치, 서비스 수준 계획과 연결한다.
- production 적용 전 검증해야 할 한계가 설명되어 있다.

## 컨설팅 해석 메모

Week 2는 수요 데이터가 운영 계획으로 전환될 수 있음을 보여줘야 한다. 좋은 컨설팅 스토리는 forecast 수치 자체가 아니라, 그 수치가 어떤 결정을 바꾸는지 설명한다. 어디에 리소스를 늘릴지, 언제 피크에 대비할지, 리더십이 수치를 믿기 전에 어떤 품질을 모니터링해야 하는지가 핵심이다.

## 다음 주 연결점

Week 3는 수요 예측에서 상권 분석과 VOC/RAG로 확장한다. Week 2의 시간/지역 mart 설계 규율을 국내 비즈니스 분석 시나리오에 재사용한다.
