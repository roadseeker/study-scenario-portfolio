# Week 1 - 해외 커머스 시나리오 기반 확립

## 목적

이 문서는 Scenario Pipeline Portfolio Build의 1주차 학습 가이드다. 목표는 6개 시나리오 전체에 반복 적용할 컨설팅형 실습 흐름을 만들고, 해외 커머스 데이터셋 2개에 먼저 적용하는 것이다.

- UCI Online Retail
- Instacart Market Basket Analysis

Week 1의 핵심은 mart나 모델을 하나 만드는 데서 끝나지 않는다. 거래 데이터와 장바구니 데이터를 고객 유지, 매출 증대, 개인화 추천, 운영 재사용이 가능한 컨설팅 산출물로 전환하는 훈련이다.

## 이번 주 고객 문제

### 이커머스 고객/매출 분석

리테일 고객사는 어떤 고객이 가장 가치 있는지, 어떤 고객이 재구매할 가능성이 높은지, CRM 캠페인을 어디에 우선 투입해야 하는지 알고 싶어 한다. 산출물은 마케팅팀과 매출 조직이 고객 유지 캠페인의 우선순위를 정할 수 있게 해야 한다.

### 장바구니 추천/개인화

이커머스 또는 식료품 커머스 고객사는 구매 이력을 활용해 장바구니 크기와 반복 구매를 늘리고 싶어 한다. 산출물은 주문 이력이 추천 테이블, API 초안, 개인화 제안서로 어떻게 전환되는지 보여줘야 한다.

## 대상 데이터셋과 시나리오

| 시나리오 | 데이터셋 | 비즈니스 산출물 |
|----------|----------|----------------|
| 해외 1 | UCI Online Retail | RFM mart, rebuy score table, CRM 제안 리포트 |
| 해외 2 | Instacart Market Basket Analysis | recommendation table, 개인화 추천 API 초안, 매출 상승 제안 메모 |

## 학습 목표

- 공개 커머스 데이터셋의 구조와 한계를 파악한다.
- 원천 데이터 수집 절차와 라이선스/사용 가정을 문서화한다.
- 거래 및 장바구니 데이터에 대한 Bronze, Silver, Gold 계층을 설계한다.
- 비즈니스 이해관계자가 읽을 수 있는 데이터 품질 규칙을 정의한다.
- 고객, 상품, 주문, 장바구니 mart를 설계한다.
- baseline score 또는 추천 결과를 만든다.
- CRM과 개인화 추천 관점의 제안서형 해석을 작성한다.

## 산출물 목록

- `projects/online-retail/README.md`
- `projects/online-retail/docs/data_quality_report.md`
- `projects/online-retail/docs/crm_proposal_memo.md`
- `projects/instacart-recommendation/README.md`
- `projects/instacart-recommendation/docs/recommendation_design.md`
- `projects/instacart-recommendation/docs/personalization_proposal_memo.md`

위 경로는 구현을 시작할 때 생성한다. 이 가이드는 학습과 산출물 작성 기준을 정의한다.

## End-to-End 실습 원칙

Week 1은 `study-data-pipeline`에서 수행한 데이터 수집, 변환, 정제, 로딩 workflow를 앞단 역량으로 재사용한다. 이 저장소에서는 그 결과를 AI/ML workflow와 consulting proposal까지 확장한다.

```text
데이터 원천 수집
-> raw/Bronze 적재
-> Silver 정제와 표준화
-> Gold mart 생성
-> feature dataset 생성
-> AI/ML 또는 추천 workflow 수행
-> output table 생성
-> API/query/report serving 초안 작성
-> stakeholder report 작성
-> consulting proposal 문구 작성
```

`study-data-pipeline`에서 재사용하는 역량은 source profiling, schema definition, load script, validation rule, Bronze/Silver/Gold modeling이다. Week 1에서 새로 강화할 역량은 feature engineering, rebuy scoring, recommendation output, report packaging, proposal-ready interpretation이다.

## 공통 구현 구조

Week 1 구현을 시작할 때는 아래 구조를 기준으로 생성한다. 실제 파일은 각 Day의 완료 기준을 만족할 때 추가한다.

```text
projects/
  online-retail/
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
      train_or_score_rebuy.py
      generate_report_inputs.py
    verify/
      verify_raw_profile.py
      verify_silver_quality.py
      verify_gold_marts.py
      verify_rebuy_outputs.py
    docs/
      data_quality_report.md
      crm_proposal_memo.md
  instacart-recommendation/
    README.md
    data/
      raw/
      bronze/
      silver/
      gold/
      outputs/
    scripts/
      ingest_raw.py
      build_bronze.py
      build_silver.py
      build_gold.py
      build_recommendations.py
      draft_query_interface.py
    verify/
      verify_raw_profile.py
      verify_key_integrity.py
      verify_basket_marts.py
      verify_recommendation_outputs.py
    docs/
      recommendation_design.md
      personalization_proposal_memo.md
```

데이터 원천 파일과 생성 산출물은 기본적으로 Git에 커밋하지 않는다. README와 report에는 데이터 입수 방법, 재현 명령, 품질 한계, 결과 해석을 남긴다.

## Day 1 - 공통 실행 기반과 데이터 입수 계획

### 수행 내용

- Week 1의 두 시나리오가 공유할 실행 규칙을 정의한다.
- `study-data-pipeline`에서 가져올 workflow 요소를 명시한다.
  - source profiling
  - raw landing
  - Bronze retained source
  - Silver cleaned table
  - Gold analytical mart
  - validation report
- 공개 데이터셋 입수 경로, 라이선스 가정, raw 저장 정책을 문서화한다.
- README와 report가 공통으로 포함해야 할 컨설팅 내러티브를 정의한다.
  - 고객 문제와 의사결정 상황
  - 원천 데이터와 주요 품질 리스크
  - 데이터 계층과 mart 설계
  - AI/ML 또는 추천 접근
  - output table과 사용 방식
  - stakeholder report 요약
  - consulting proposal 재사용 문구

### 구현 파일

- `projects/online-retail/README.md`
- `projects/instacart-recommendation/README.md`
- `projects/online-retail/docs/data_quality_report.md`
- `projects/instacart-recommendation/docs/recommendation_design.md`

### 처리 흐름

1. 각 데이터셋의 공식 또는 공개 배포 위치를 확인한다.
2. raw data를 repository 외부 또는 ignored path에 저장하는 기준을 정한다.
3. raw, Bronze, Silver, Gold, feature, output table naming convention을 정의한다.
4. 두 시나리오의 고객 문제를 각각 1문단으로 작성한다.
5. Day 2-5에서 생성할 산출물이 어떤 business decision에 쓰이는지 연결한다.

### 검증 방법

- README에 데이터 입수 경로와 raw 저장 위치가 있는지 확인한다.
- 각 시나리오가 최소 하나의 business decision과 연결되어 있는지 확인한다.
- 파일 경로와 계층명이 이후 Day 2-5에서 반복 사용되는 이름과 일치하는지 확인한다.

### 완료 기준

- 두 시나리오 README 초안에 데이터 입수, pipeline, AI/ML, report, proposal 구조가 있다.
- 데이터 품질 체크리스트 초안이 business risk와 연결되어 있다.
- Week 1의 두 시나리오에 대해 고객 문제 정의 문단이 있다.
- 두 시나리오의 예상 산출물과 대상 경로가 정리되어 있다.

## Day 2 - Online Retail 데이터 수집, 정제, Gold Mart 구현

### 수행 내용

- UCI Online Retail 데이터셋을 입수하고 raw landing 규칙에 따라 저장한다.
- 원천 스키마, row count, null ratio, value range를 profile한다.
- Bronze table은 원천 컬럼과 load metadata를 보존하도록 만든다.
- Silver order line table을 만든다.
  - 취소 invoice
  - 반품
  - customer ID 누락
  - 잘못된 quantity 또는 price
  - invoice date 파싱
- Gold mart를 생성한다.
  - customer RFM
  - 월별 매출
  - 상품별 매출
  - 국가별 매출
- data quality report에 정제 전후 row count와 제외 사유를 기록한다.

### 구현 파일

- `projects/online-retail/scripts/ingest_raw.py`
- `projects/online-retail/scripts/build_bronze.py`
- `projects/online-retail/scripts/build_silver.py`
- `projects/online-retail/scripts/build_gold.py`
- `projects/online-retail/verify/verify_raw_profile.py`
- `projects/online-retail/verify/verify_silver_quality.py`
- `projects/online-retail/verify/verify_gold_marts.py`
- `projects/online-retail/docs/data_quality_report.md`

### 처리 흐름

1. raw file을 `data/raw/`에 배치하고 파일명, 출처, 다운로드 일자를 README에 기록한다.
2. `ingest_raw.py`로 raw file 존재 여부와 schema를 확인한다.
3. `build_bronze.py`로 원천 컬럼을 유지한 Bronze dataset을 만든다.
4. `build_silver.py`로 분석 가능한 주문 라인 단위 Silver dataset을 만든다.
5. `build_gold.py`로 RFM, monthly revenue, product revenue, country revenue mart를 만든다.
6. verify script로 row count, key null, negative quantity, invalid price, date parsing 결과를 검증한다.
7. `data_quality_report.md`에 품질 이슈와 business impact를 작성한다.

### 검증 방법

- Bronze row count가 raw row count와 일치하는지 확인한다.
- Silver에서 분석 제외 정책이 명시되어 있고 제외 건수가 report에 기록되어 있는지 확인한다.
- Gold RFM mart의 customer key가 null이 아니고 중복되지 않는지 확인한다.
- monthly revenue mart의 총매출이 Silver 주문 라인 합계와 reconciliation되는지 확인한다.

### 완료 기준

- 원천 스키마와 데이터 가정이 문서화되어 있다.
- raw, Bronze, Silver, Gold 산출물의 책임이 분리되어 있다.
- 데이터 품질 체크가 비즈니스 언어로 설명되어 있다.
- RFM mart가 Day 3 feature dataset의 입력으로 사용할 수 있는 형태로 생성되어 있다.

## Day 3 - Online Retail Feature, Rebuy Score, CRM Proposal 구현

### 수행 내용

- Day 2의 RFM mart와 Silver order line을 입력으로 feature dataset을 만든다.
- 재구매 target 또는 score 산정 정책을 정의한다.
- baseline scoring 또는 baseline ML 모델을 구현한다.
  - recency
  - frequency
  - monetary value
  - order count
  - return/cancel behavior
  - product diversity
- `rebuy_score` output table을 생성한다.
- CRM stakeholder report와 consulting proposal memo를 작성한다.

### 구현 파일

- `projects/online-retail/scripts/build_features.py`
- `projects/online-retail/scripts/train_or_score_rebuy.py`
- `projects/online-retail/scripts/generate_report_inputs.py`
- `projects/online-retail/verify/verify_rebuy_outputs.py`
- `projects/online-retail/docs/crm_proposal_memo.md`

### 처리 흐름

1. Gold RFM mart를 기준으로 customer-level feature dataset을 만든다.
2. 학습 또는 scoring 기준일을 정의해 future leakage를 막는다.
3. 첫 baseline은 해석 가능한 rule-based score 또는 scikit-learn-compatible baseline으로 만든다.
4. `rebuy_score` table에 customer_id, score, segment, recommended_action, score_reason을 저장한다.
5. score distribution과 segment별 고객 수를 report input으로 저장한다.
6. CRM proposal memo에 유지, 재활성화, 업셀, 모니터링 action을 쓴다.

### 검증 방법

- feature 기준일 이후의 주문 정보가 feature에 섞이지 않았는지 확인한다.
- `rebuy_score`의 customer_id가 RFM mart의 customer_id와 연결되는지 확인한다.
- score와 segment가 null 없이 생성되는지 확인한다.
- proposal memo가 실제 segment와 recommended_action을 근거로 작성되었는지 확인한다.

### 완료 기준

- feature 목록과 target 또는 scoring policy가 문서화되어 있다.
- baseline 평가 접근 방식이 정의되어 있다.
- `rebuy_score` 테이블이 report와 proposal의 근거로 사용할 수 있게 생성되어 있다.
- CRM 제안 메모에 유지, 재활성화, 업셀, 모니터링 같은 세그먼트별 액션이 포함되어 있다.

## Day 4 - Instacart 데이터 수집, Fact/Dimension, Basket Mart 구현

### 수행 내용

- Instacart 원천 테이블을 입수하고 raw landing 규칙에 따라 저장한다.
- 원천 테이블과 관계를 profile한다.
- Bronze layer는 원천 테이블별로 보존한다.
- Silver layer에서 key integrity와 시간 순서를 검증한다.
- fact/dimension table을 정의하고 생성한다.
  - orders
  - users
  - products
  - aisles
  - departments
  - order-product lines
- basket-level mart와 product-level mart를 생성한다.
- 중복 라인, orphan key, 상품 메타데이터 누락, 시간 순서 오류에 대한 품질 체크를 수행한다.

### 구현 파일

- `projects/instacart-recommendation/scripts/ingest_raw.py`
- `projects/instacart-recommendation/scripts/build_bronze.py`
- `projects/instacart-recommendation/scripts/build_silver.py`
- `projects/instacart-recommendation/scripts/build_gold.py`
- `projects/instacart-recommendation/verify/verify_raw_profile.py`
- `projects/instacart-recommendation/verify/verify_key_integrity.py`
- `projects/instacart-recommendation/verify/verify_basket_marts.py`
- `projects/instacart-recommendation/docs/recommendation_design.md`

### 처리 흐름

1. orders, products, aisles, departments, order_products files의 출처와 버전을 README에 기록한다.
2. `build_bronze.py`로 원천 테이블별 Bronze dataset을 만든다.
3. `build_silver.py`로 product, order, order-product line의 key integrity를 검증하고 정제한다.
4. `build_gold.py`로 basket mart와 product affinity 입력 mart를 만든다.
5. order sequence와 prior/train 구분을 유지해 추천 학습과 평가 기준을 세운다.
6. `recommendation_design.md`에 entity relationship과 추천 입력 구조를 기록한다.

### 검증 방법

- order-product line의 order_id가 orders에 존재하는지 확인한다.
- product_id가 products에 존재하고 aisle, department metadata와 연결되는지 확인한다.
- user별 order_number가 시간 순서를 위반하지 않는지 확인한다.
- basket mart의 item count가 order-product line 집계와 일치하는지 확인한다.

### 완료 기준

- entity relationship 요약이 문서화되어 있다.
- basket mart와 product affinity 입력 mart가 생성되어 있다.
- 상품 affinity 또는 co-occurrence 입력 구조가 정의되어 있다.
- 데이터 품질 체크가 비즈니스 리스크와 연결되어 있다.

## Day 5 - Recommendation Output, Query Interface, Consulting Proposal 구현

### 수행 내용

- Day 4의 basket/product mart를 입력으로 baseline recommendation workflow를 구현한다.
- 포트폴리오 baseline에 적합한 추천 방법을 선택한다.
  - co-occurrence rule
  - product affinity ranking
  - repeat purchase likelihood
  - next basket baseline
- recommendation output table을 생성한다.
- 개인화 결과를 조회할 API 또는 query interface 초안을 작성한다.
- 고객사가 추천 결과를 어떻게 활용할 수 있는지 매출 상승 제안 메모를 작성한다.

### 구현 파일

- `projects/instacart-recommendation/scripts/build_recommendations.py`
- `projects/instacart-recommendation/scripts/draft_query_interface.py`
- `projects/instacart-recommendation/verify/verify_recommendation_outputs.py`
- `projects/instacart-recommendation/docs/personalization_proposal_memo.md`

### 처리 흐름

1. co-occurrence 또는 product affinity baseline을 선택하고 선택 이유를 문서화한다.
2. product-pair 또는 user-product 후보를 만들고 score를 계산한다.
3. `recommendation` table에 user_id 또는 basket_context, product_id, rank, score, reason을 저장한다.
4. query interface 초안에 입력값과 반환 schema를 정의한다.
5. recommendation quality를 최소 검증한다.
   - 같은 상품 중복 추천 방지
   - 이미 장바구니에 있는 상품 제외 정책
   - 품절/비활성 상품 제외 가능성
   - rank 중복 방지
6. personalization proposal memo에 활용 사례, 예상 효과, 운영 한계, 다음 단계를 작성한다.

### 검증 방법

- recommendation table의 product_id가 product dimension과 연결되는지 확인한다.
- 동일 context 안에서 rank가 중복되지 않는지 확인한다.
- 추천 reason이 비즈니스 사용자가 이해할 수 있는 언어로 생성되는지 확인한다.
- proposal memo가 recommendation table, query interface, business KPI를 함께 참조하는지 확인한다.

### 완료 기준

- `recommendation` 테이블이 개인화 query interface의 입력으로 사용할 수 있게 생성되어 있다.
- API 초안 또는 query 예시가 문서화되어 있다.
- 개인화 제안 메모에 활용 사례, 한계, 다음 단계가 포함되어 있다.
- Week 1 학습 노트에 이후 시나리오로 재사용할 패턴이 정리되어 있다.

## 최종 정합성 검증

Week 1의 정합성은 개별 스크립트 실행 성공만으로 판단하지 않는다. 데이터 계층, AI/ML output, report, proposal이 같은 근거를 공유해야 한다.

| 검증 영역 | 확인 질문 | 기대 상태 |
|-----------|-----------|-----------|
| 데이터 계층 | raw, Bronze, Silver, Gold의 책임이 분리되어 있는가 | 원천 보존, 정제, 분석 mart가 서로 다른 역할을 가진다 |
| lineage | output table이 어떤 Gold mart와 feature에서 생성되었는가 | README 또는 design 문서에서 추적 가능하다 |
| key integrity | customer_id, order_id, product_id가 계층 간 유지되는가 | output table이 mart와 join 가능하다 |
| leakage control | scoring 또는 추천 기준 시점 이후 정보가 feature에 섞이지 않았는가 | 기준일과 train/evaluation policy가 문서화되어 있다 |
| quality to business | 품질 이슈가 단순 오류가 아니라 business risk로 설명되는가 | report에 매출, CRM, 추천 신뢰도 영향이 적혀 있다 |
| report grounding | stakeholder report가 실제 output table을 근거로 하는가 | segment, score, recommendation 결과가 report 문장과 연결된다 |
| proposal reuse | consulting proposal이 고객 문제, 산출물, 운영 활용을 연결하는가 | 제안 문구가 다른 고객사에도 재사용 가능한 형태다 |

## 검증 체크리스트

- 데이터셋 출처와 사용 가정이 문서화되어 있다.
- Bronze, Silver, Gold의 책임이 명확하다.
- 품질 규칙이 비즈니스 영향과 연결되어 있다.
- 모델 또는 추천 output에 안정적인 식별자가 있다.
- 리포트가 기술 절차뿐 아니라 고객 가치를 설명한다.
- 이해관계자 리뷰에 필요한 한계점이 명확히 적혀 있다.

## 컨설팅 해석 메모

Week 1은 거래 데이터와 장바구니 데이터가 매출 컨설팅 산출물로 전환될 수 있음을 보여줘야 한다. 가장 강한 포트폴리오 메시지는 "모델을 학습했다"가 아니라 "주문 이력을 고객 액션, 추천 output, CRM/개인화 투자 근거로 바꿀 수 있다"이다.

## 다음 주 연결점

Week 2는 커머스 데이터에서 이동/물류 수요 예측으로 확장한다. 원천 이해, 품질 통제, Gold mart 설계, forecast output, 운영 의사결정 지원 구조를 그대로 재사용한다.
