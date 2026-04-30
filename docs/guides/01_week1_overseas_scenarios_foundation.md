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

## Day 1 - 공통 시나리오 워크플로우 정의

### 수행 내용

- 공통 시나리오 README 구조를 정의한다.
- raw, Bronze, Silver, Gold, feature, output table 명명 규칙을 정한다.
- 공개 데이터셋용 공통 데이터 품질 체크리스트 초안을 작성한다.
- 각 시나리오의 최소 컨설팅 내러티브를 정의한다.
  - 고객 문제
  - 사용 데이터
  - 파이프라인 설계
  - 분석 또는 ML 방법
  - 비즈니스 산출물
  - 이해관계자 해석

### 완료 기준

- 시나리오 README 초안 구조가 있다.
- 데이터 품질 체크리스트 초안이 있다.
- Week 1의 두 시나리오에 대해 고객 문제 정의 문단이 있다.
- 두 시나리오의 예상 산출물과 대상 경로가 정리되어 있다.

## Day 2 - UCI Online Retail 데이터 계층 설계

### 수행 내용

- 데이터셋 필드, 단위, 알려진 품질 이슈를 검토한다.
- raw와 Bronze 보존 규칙을 정의한다.
- Silver 정제 규칙을 정의한다.
  - 취소 invoice
  - 반품
  - customer ID 누락
  - 잘못된 quantity 또는 price
  - invoice date 파싱
- Gold mart를 설계한다.
  - customer RFM
  - 월별 매출
  - 상품별 매출
  - 국가별 매출

### 완료 기준

- 원천 스키마와 데이터 가정이 문서화되어 있다.
- Bronze, Silver, Gold 테이블 정의가 초안으로 작성되어 있다.
- 데이터 품질 체크가 비즈니스 언어로 설명되어 있다.
- RFM mart 컬럼이 정의되어 있다.

## Day 3 - 재구매 Score와 CRM 해석

### 수행 내용

- 재구매 target 또는 score 산정 정책을 정의한다.
- recency, frequency, monetary value, 주문 횟수, 반품 행동, 상품 다양성 기반 feature 후보를 만든다.
- baseline scoring 또는 baseline ML 모델 접근을 정의한다.
- `rebuy_score` output table을 설계한다.
- CRM 실행 계획 관점으로 결과를 해석한다.

### 완료 기준

- feature 목록과 target 또는 scoring policy가 문서화되어 있다.
- baseline 평가 접근 방식이 정의되어 있다.
- `rebuy_score` 테이블 스키마가 초안으로 작성되어 있다.
- CRM 제안 메모에 유지, 재활성화, 업셀, 모니터링 같은 세그먼트별 액션이 포함되어 있다.

## Day 4 - Instacart 데이터 모델링

### 수행 내용

- Instacart 원천 테이블과 관계를 검토한다.
- fact/dimension 테이블을 정의한다.
  - orders
  - users
  - products
  - aisles
  - departments
  - order-product lines
- basket-level mart와 product-level mart를 설계한다.
- 중복 라인, orphan key, 상품 메타데이터 누락, 시간 순서 오류에 대한 품질 체크를 정의한다.

### 완료 기준

- entity relationship 요약이 문서화되어 있다.
- basket mart 스키마가 초안으로 작성되어 있다.
- 상품 affinity 또는 co-occurrence 입력 구조가 정의되어 있다.
- 데이터 품질 체크가 비즈니스 리스크와 연결되어 있다.

## Day 5 - 추천 결과와 개인화 제안 메모

### 수행 내용

- 포트폴리오 baseline에 적합한 추천 방법을 선택한다.
  - co-occurrence rule
  - product affinity ranking
  - repeat purchase likelihood
  - next basket baseline
- 추천 결과 테이블을 정의한다.
- 개인화 결과를 조회할 API 또는 query interface 초안을 작성한다.
- 고객사가 추천 결과를 어떻게 활용할 수 있는지 매출 상승 제안 메모를 작성한다.

### 완료 기준

- `recommendation` 테이블 스키마가 초안으로 작성되어 있다.
- API 초안 또는 query 예시가 문서화되어 있다.
- 개인화 제안 메모에 활용 사례, 한계, 다음 단계가 포함되어 있다.
- Week 1 학습 노트에 이후 시나리오로 재사용할 패턴이 정리되어 있다.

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
