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

## Day 1 - NYC TLC 원천 검토와 파티셔닝 전략

### 수행 내용

- TLC 데이터 필드, 파일 형식, 기간 범위, zone reference data를 검토한다.
- raw와 Bronze 보존 규칙을 정의한다.
- pickup date, month, zone 등 파티셔닝 기준을 선택한다.
- Silver 정제 규칙을 정의한다.
  - pickup/dropoff timestamp 누락
  - 불가능한 운행 시간
  - 잘못된 이동 거리
  - 잘못된 요금
  - 누락 또는 잘못된 zone ID
- 전체 처리 전 manageable sample 기준의 처리 계획을 만든다.

### 완료 기준

- 원천 스키마와 파일 가정이 문서화되어 있다.
- 파티셔닝 전략의 이유가 설명되어 있다.
- Silver 품질 규칙이 비즈니스 영향과 함께 정리되어 있다.
- sample-first 처리 계획이 정의되어 있다.

## Day 2 - Zone-Hour Demand Mart

### 수행 내용

- `zone_hour_demand` Gold mart를 설계한다.
- 집계 컬럼을 정의한다.
  - pickup date
  - pickup hour
  - pickup zone
  - trip count
  - average fare
  - average distance
  - invalid record count
- row count, date completeness, zone coverage 검증을 정의한다.
- 누락 기간 또는 지연 도착 파일 처리 방식을 문서화한다.

### 완료 기준

- `zone_hour_demand` 스키마가 초안으로 작성되어 있다.
- 시간과 zone completeness 품질 체크가 문서화되어 있다.
- 데이터 gap과 backfill 처리 방식이 설명되어 있다.
- mart의 비즈니스 활용 사례가 정리되어 있다.

## Day 3 - Forecast Output과 인력 배치 리포트

### 수행 내용

- baseline forecasting 방법을 정의한다.
  - lag feature
  - rolling average
  - weekday/hour seasonality
  - simple regression 또는 time-series baseline
- forecast horizon과 평가 지표를 정의한다.
- `demand_forecast` 결과 테이블을 설계한다.
- 인력 배치, 피크 수요 대비, 서비스 커버리지 관점으로 해석을 작성한다.

### 완료 기준

- feature와 forecast horizon 정의가 문서화되어 있다.
- forecast result schema가 초안으로 작성되어 있다.
- 평가 지표가 선택되고 설명되어 있다.
- 운영 인력 배치 리포트에 실행 액션과 한계가 포함되어 있다.

## Day 4 - 우정사업본부 데이터 표준화

### 수행 내용

- 택배 물량 데이터의 원천, 필드, 접근 가정을 검토한다.
- 지역, 우편번호, 월, 물량 표준화 규칙을 정의한다.
- Bronze와 Silver 데이터 구조를 설계한다.
- 품질 체크를 정의한다.
  - 지역명 누락
  - 우편번호 형식 오류
  - region-month 중복
  - 물량 이상치
  - 행정구역명 불일치
- 지역별 월간 Gold mart를 정의한다.

### 완료 기준

- 원천 가정과 라이선스 메모가 문서화되어 있다.
- 지역/우편번호 표준화 규칙이 초안으로 작성되어 있다.
- regional monthly mart 스키마가 정의되어 있다.
- 품질 리스크가 물류 계획 의사결정과 연결되어 있다.

## Day 5 - 지역별 Forecast와 물류 리소스 계획 메모

### 수행 내용

- 택배 물량 예측 feature를 정의한다.
  - lag volume
  - rolling average
  - month/seasonality
  - region-level trend
  - peak season flag
- 지역별 forecast output을 정의한다.
- 물류 리소스 계획 메모를 작성한다.
- Korea Post 시나리오와 NYC TLC 시나리오의 재사용 가능 패턴을 비교한다.

### 완료 기준

- regional forecast schema가 초안으로 작성되어 있다.
- forecast 방법과 metrics가 문서화되어 있다.
- 물류 리소스 계획 메모에 지역별 액션, 리스크, 다음 단계가 포함되어 있다.
- Week 4에서 재사용할 demand forecasting 템플릿 메모가 작성되어 있다.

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
