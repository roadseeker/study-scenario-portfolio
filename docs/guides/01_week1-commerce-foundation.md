# Week 1 - 해외 커머스 시나리오 기반 확립

## 목적

이 문서는 Scenario Pipeline Portfolio Build의 1주차 학습 가이드다. 목표는 6개 시나리오 전체에 반복 적용할 컨설팅형 실습 흐름을 만들고, 해외 커머스 데이터셋 2개에 먼저 적용하는 것이다.

- UCI Online Retail
- Instacart Market Basket Analysis

Week 1의 핵심은 mart나 모델을 하나 만드는 데서 끝나지 않는다. 거래 데이터와 장바구니 데이터를 고객 유지, 매출 증대, 개인화 추천, 운영 재사용이 가능한 컨설팅 산출물로 전환하는 훈련이다.

## 고객 요구사항으로 시작하기

Week 1 실습은 항상 고객 요구사항을 먼저 정의한 뒤 구현을 시작한다. 학습자는 코드를 작성하기 전에 "고객이 어떤 결정을 더 잘하고 싶어 하는가"를 한 문단으로 적고, 그 결정을 지원하는 데이터와 AI/ML 산출물을 설계한다.

| 고객 요구사항 | 해결 설계 |
|---------------|-----------|
| 어떤 고객에게 CRM 예산을 먼저 써야 할지 모르겠다 | 주문 데이터를 고객 단위로 정제하고 RFM, 재구매 가능성, 예상 매출 기여도를 결합해 CRM 우선순위 queue를 만든다. |
| 고객별 추천을 하고 싶지만 추천 결과를 어떻게 운영에 쓰는지 모르겠다 | 장바구니 데이터를 상품 affinity와 next-basket 후보로 변환하고, 추천 결과를 캠페인/앱 노출/쿠폰 실험으로 연결한다. |
| 경영진은 모델 점수보다 이번 주 무엇을 해야 하는지 알고 싶다 | 고객 유지, 업셀, 재활성화, 추천 캠페인을 하나의 management priority score로 정렬해 Top N 액션 리포트를 제공한다. |
| 운영자가 결과를 신뢰할 수 있게 개선하고 싶다 | 캠페인 실행 결과, 담당자 승인/거절, 고객 반응을 feedback table로 저장해 다음 scoring과 추천 규칙에 반영한다. |

예시 제안 문장:

> 주문과 장바구니 데이터를 단순 집계가 아니라 "이번 주 먼저 실행해야 할 CRM/추천 액션 Top N"으로 바꾸겠습니다. 고객별 재구매 가능성, 예상 매출 기여도, 추천 적합도, 운영 실행 가능성을 함께 점수화하고, 캠페인 결과와 담당자 피드백을 다시 적재해 다음 우선순위 산정에 반영하는 운영형 시스템으로 구성하겠습니다.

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
- `study-ml-pipeline`에서 학습한 scoring/recommendation 역량을 고객 운영 산출물로 연결한다.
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

## 고객 운영형 포트폴리오 실행 환경

Week 1은 고객 요구사항을 실제 운영 산출물로 완결하는 portfolio 구축이다. 학습자는 `study-data-pipeline`에서 익힌 수집, 정제, 적재 역량과 `study-ml-pipeline`에서 익힌 AI/ML 역량을 사용해 고객이 바로 검토할 수 있는 데이터 산출물, 우선순위 queue, feedback loop, 경영 리포트, proposal memo를 만든다.

실행 환경은 학습자가 막히지 않도록 로컬에서도 재현 가능하게 제공하지만, 산출물의 형태와 설계 관점은 고객 프로젝트를 전제로 한다. 모든 script는 실제 raw file이 있으면 원천 데이터를 처리하고, 원천 데이터가 없으면 portfolio 검증용 sample data를 생성해 end-to-end workflow가 끊기지 않게 한다.

중요한 원칙은 `projects/`를 미리 완성된 정답 폴더로 받는 것이 아니라, 학습자가 아래 가이드의 `.py`와 `.md` 소스를 직접 생성하며 포트폴리오를 만들어가는 것이다. 각 파일은 고객 요구사항을 해결하기 위한 산출물로 작성되어야 하며, 단순 예제 코드나 모델 실험 파일로 끝나면 안 된다.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install pandas numpy scikit-learn pyarrow openpyxl
```

권장 실행 순서는 아래와 같다. raw data는 `.gitignore`에 의해 제외되는 `projects/{scenario}/data/raw/` 아래에 둔다.

```powershell
python projects/online-retail/scripts/ingest_raw.py
python projects/online-retail/scripts/build_bronze.py
python projects/online-retail/scripts/build_silver.py
python projects/online-retail/scripts/build_gold.py
python projects/online-retail/scripts/build_features.py
python projects/online-retail/scripts/train_or_score_rebuy.py
python projects/online-retail/scripts/build_management_priority.py
python projects/online-retail/scripts/apply_feedback_loop.py

python projects/instacart-recommendation/scripts/ingest_raw.py
python projects/instacart-recommendation/scripts/build_bronze.py
python projects/instacart-recommendation/scripts/build_silver.py
python projects/instacart-recommendation/scripts/build_gold.py
python projects/instacart-recommendation/scripts/build_recommendations.py
python projects/instacart-recommendation/scripts/build_management_priority.py
python projects/instacart-recommendation/scripts/apply_feedback_loop.py
```

## 공통 구현 구조

Week 1 구현을 시작할 때는 아래 구조를 기준으로 생성한다. 실제 파일은 각 Day의 완료 기준을 만족할 때 추가한다.

```text
projects/
  online-retail/
    README.md
    requirements.txt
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
      build_management_priority.py
      generate_report_inputs.py
      apply_feedback_loop.py
    verify/
      verify_raw_profile.py
      verify_silver_quality.py
      verify_gold_marts.py
      verify_rebuy_outputs.py
      verify_priority_outputs.py
      verify_feedback_loop.py
    docs/
      data_quality_report.md
      crm_proposal_memo.md
      executive_priority_report.md
  instacart-recommendation/
    README.md
    requirements.txt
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
      build_management_priority.py
      draft_query_interface.py
      apply_feedback_loop.py
    verify/
      verify_raw_profile.py
      verify_key_integrity.py
      verify_basket_marts.py
      verify_recommendation_outputs.py
      verify_priority_outputs.py
      verify_feedback_loop.py
    docs/
      recommendation_design.md
      personalization_proposal_memo.md
      executive_priority_report.md
```

데이터 원천 파일과 생성 산출물은 기본적으로 Git에 커밋하지 않는다. README와 report에는 데이터 입수 방법, 재현 명령, 품질 한계, 결과 해석을 남긴다.

## 학습자가 작성할 소스 원칙

이 가이드에 제시되는 `.py`와 `.md`는 학습자가 `projects/` 아래에 직접 작성할 소스다. 파일을 만들 때는 항상 아래 순서로 생각한다.

```text
고객 요구사항
-> 해결 설계
-> 데이터 계층
-> AI/ML 또는 추천 로직
-> 경영 우선순위 점수화
-> feedback loop
-> 리포트와 proposal
```

각 `.py`는 단순 변환 스크립트가 아니라 운영 산출물을 만드는 책임을 가진다. 예를 들어 `build_management_priority.py`는 모델 점수를 그대로 정렬하는 파일이 아니라, 고객사가 실행할 액션을 `management_priority_queue`로 만드는 파일이다. 각 `.md`는 기술 메모가 아니라 고객에게 제안 가능한 산출물이어야 한다.

## 공통 코드 골격

아래 코드는 Day별 소스를 작성할 때 반복해서 쓰는 참고용 helper다. 실제 `.py`와 `.md` 파일은 Day 1부터 Day 5까지의 진행 흐름 안에서 차례로 작성한다.

### 경로와 저장 함수

```python
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def read_csv(path: Path) -> pd.DataFrame:
    return pd.read_csv(path)

def read_excel(path: Path) -> pd.DataFrame:
    return pd.read_excel(path)

def write_parquet(df: pd.DataFrame, path: Path) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    df.to_parquet(path, index=False)

def write_csv(df: pd.DataFrame, path: Path) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    df.to_csv(path, index=False)
```

### Online Retail Silver 정제 예시

```python
import pandas as pd

def build_silver_orders(bronze: pd.DataFrame) -> pd.DataFrame:
    df = bronze.copy()
    df["InvoiceDate"] = pd.to_datetime(df["InvoiceDate"], errors="coerce")
    df["is_cancelled_invoice"] = df["InvoiceNo"].astype(str).str.startswith("C")
    df["line_revenue"] = df["Quantity"] * df["UnitPrice"]

    df = df[
        df["InvoiceDate"].notna()
        & df["CustomerID"].notna()
        & (df["Quantity"] > 0)
        & (df["UnitPrice"] > 0)
        & (~df["is_cancelled_invoice"])
    ].copy()

    return df.rename(
        columns={
            "InvoiceNo": "invoice_id",
            "StockCode": "product_id",
            "Description": "product_name",
            "Quantity": "quantity",
            "InvoiceDate": "invoice_ts",
            "UnitPrice": "unit_price",
            "CustomerID": "customer_id",
            "Country": "country",
        }
    )
```

### RFM, 재구매 점수, 경영 우선순위 예시

```python
import numpy as np
import pandas as pd

def build_rfm(silver: pd.DataFrame, as_of_date: str) -> pd.DataFrame:
    as_of = pd.Timestamp(as_of_date)
    customer = silver.groupby("customer_id").agg(
        last_order_ts=("invoice_ts", "max"),
        order_count=("invoice_id", "nunique"),
        total_revenue=("line_revenue", "sum"),
        product_diversity=("product_id", "nunique"),
    ).reset_index()
    customer["recency_days"] = (as_of - customer["last_order_ts"]).dt.days
    customer["frequency"] = customer["order_count"]
    customer["monetary"] = customer["total_revenue"]
    return customer

def minmax(series: pd.Series) -> pd.Series:
    if series.max() == series.min():
        return pd.Series(0.5, index=series.index)
    return (series - series.min()) / (series.max() - series.min())

def score_rebuy(rfm: pd.DataFrame) -> pd.DataFrame:
    df = rfm.copy()
    df["recency_score"] = 1 - minmax(df["recency_days"])
    df["frequency_score"] = minmax(df["frequency"])
    df["monetary_score"] = minmax(df["monetary"])
    df["ml_rebuy_score"] = (
        df["recency_score"] * 0.40
        + df["frequency_score"] * 0.30
        + df["monetary_score"] * 0.30
    )
    df["crm_segment"] = np.select(
        [
            df["ml_rebuy_score"] >= 0.75,
            df["ml_rebuy_score"].between(0.50, 0.75, inclusive="left"),
            df["ml_rebuy_score"] < 0.50,
        ],
        ["retain_and_upsell", "nurture", "reactivate"],
        default="monitor",
    )
    return df

def build_management_priority(rebuy: pd.DataFrame) -> pd.DataFrame:
    df = rebuy.copy()
    df["expected_value_score"] = minmax(df["monetary"])
    df["execution_readiness_score"] = np.where(df["crm_segment"] == "retain_and_upsell", 0.9, 0.6)
    df["risk_score"] = 1 - df["recency_score"]
    df["management_priority_score"] = (
        df["ml_rebuy_score"] * 0.35
        + df["expected_value_score"] * 0.30
        + df["risk_score"] * 0.20
        + df["execution_readiness_score"] * 0.15
    )
    df["priority_rank"] = df["management_priority_score"].rank(method="first", ascending=False).astype(int)
    df["recommended_action"] = np.select(
        [
            df["crm_segment"] == "retain_and_upsell",
            df["crm_segment"] == "nurture",
            df["crm_segment"] == "reactivate",
        ],
        ["VIP retention offer", "personalized cross-sell", "win-back coupon"],
        default="monitor only",
    )
    return df.sort_values("priority_rank")
```

### Instacart 추천과 feedback 반영 예시

```python
import pandas as pd

def build_product_affinity(order_products: pd.DataFrame) -> pd.DataFrame:
    pairs = order_products.merge(order_products, on="order_id", suffixes=("_a", "_b"))
    pairs = pairs[pairs["product_id_a"] != pairs["product_id_b"]]
    affinity = pairs.groupby(["product_id_a", "product_id_b"]).size().reset_index(name="co_purchase_count")
    affinity["rank"] = affinity.groupby("product_id_a")["co_purchase_count"].rank(method="first", ascending=False)
    return affinity.rename(columns={"product_id_a": "anchor_product_id", "product_id_b": "recommended_product_id"})

def build_recommendations(user_recent_products: pd.DataFrame, affinity: pd.DataFrame) -> pd.DataFrame:
    recs = user_recent_products.merge(
        affinity,
        left_on="product_id",
        right_on="anchor_product_id",
        how="inner",
    )
    recs = recs[recs["rank"] <= 10].copy()
    recs["reason"] = "Frequently bought with a product in the user's recent basket"
    return recs[["user_id", "recommended_product_id", "rank", "co_purchase_count", "reason"]]

def apply_feedback(priority: pd.DataFrame, feedback: pd.DataFrame) -> pd.DataFrame:
    if feedback.empty:
        priority["feedback_adjustment"] = 0.0
        return priority

    accepted = feedback.groupby("entity_id")["accepted"].mean().reset_index(name="acceptance_rate")
    df = priority.merge(accepted, left_on="customer_id", right_on="entity_id", how="left")
    df["acceptance_rate"] = df["acceptance_rate"].fillna(0.5)
    df["feedback_adjustment"] = (df["acceptance_rate"] - 0.5) * 0.10
    df["management_priority_score"] = (df["management_priority_score"] + df["feedback_adjustment"]).clip(0, 1)
    df["priority_rank"] = df["management_priority_score"].rank(method="first", ascending=False).astype(int)
    return df.sort_values("priority_rank")
```

## 운영형 산출물 설계

Week 1의 최종 산출물은 `rebuy_score`와 `recommendation`에서 끝나지 않는다. 경영진과 운영팀이 매주 실행할 수 있도록 우선순위 queue와 feedback loop를 만든다.

| 산출물 | 주요 컬럼 | 사용 주체 |
|--------|-----------|-----------|
| `customer_rfm_mart` | `customer_id`, `recency_days`, `frequency`, `monetary`, `product_diversity` | 마케팅 분석가 |
| `rebuy_score` | `customer_id`, `rebuy_score`, `crm_segment`, `score_reason` | CRM 운영팀 |
| `recommendation` | `user_id`, `recommended_product_id`, `rank`, `score`, `reason` | 개인화/앱 운영팀 |
| `management_priority_queue` | `entity_type`, `entity_id`, `priority_rank`, `management_priority_score`, `recommended_action`, `business_reason` | CMO, COO, CRM 리더 |
| `action_feedback` | `feedback_id`, `entity_type`, `entity_id`, `action_id`, `accepted`, `outcome_value`, `operator_note`, `created_at` | 운영 담당자 |
| `feedback_learning_log` | `run_id`, `feedback_count`, `accepted_rate`, `score_adjustment_rule`, `next_run_note` | 데이터/ML 담당자 |

경영 우선순위 점수는 처음에는 해석 가능한 weighted score로 시작한다.

```text
management_priority_score =
  rebuy_or_recommendation_score * 0.35
+ expected_revenue_or_basket_value * 0.30
+ churn_or_missed_opportunity_risk * 0.20
+ execution_readiness * 0.15
+ feedback_adjustment
```

feedback loop는 아래 순서로 운영한다.

```text
priority queue 생성
-> CRM/추천 액션 실행
-> 담당자 승인/거절과 고객 반응 수집
-> action_feedback 적재
-> feedback_adjustment 계산
-> 다음 run의 management_priority_score에 반영
-> executive_priority_report에 개선 결과 기록
```

최종 경영 리포트의 핵심 문장은 아래 형태를 따른다.

```text
이번 주 우선 실행 대상은 Top 100 고객과 Top 50 추천 캠페인입니다.
우선순위는 재구매 가능성, 예상 매출 기여도, 이탈/기회 손실 위험, 실행 가능성, 지난 캠페인 feedback을 결합해 산정했습니다.
운영팀은 priority_rank 순서로 캠페인을 실행하고, 승인/거절 및 성과를 action_feedback에 기록해 다음 주 점수 산정에 반영합니다.
```

## 문서 산출물 소스 템플릿

아래 Markdown은 참고용 축약 템플릿이다. 실제 문서 작성은 각 포트폴리오 Day의 `작성할 소스` 항목에서 고객 요구사항과 해결 설계를 먼저 적고, 본인이 생성한 table과 검증 결과로 내용을 채운다.

### `projects/online-retail/README.md`

```md
# Online Retail CRM Priority Portfolio

## Customer Requirement

고객은 어떤 고객에게 CRM 예산을 먼저 써야 하는지, 그리고 주문 이력을 어떻게 매주 실행 가능한 CRM queue로 바꿀 수 있는지 알고 싶어 한다.

## Proposed Solution

Online Retail 주문 데이터를 수집, 보존, 정제하고 고객 RFM mart와 재구매 점수를 생성한다. 이후 예상 매출 기여도, 이탈/기회 손실 위험, 실행 가능성, feedback adjustment를 결합해 `management_priority_queue`를 만든다.

## End-to-End Workflow

raw orders -> bronze_online_retail -> silver_order_lines -> customer_rfm_mart -> customer_features -> rebuy_score -> management_priority_queue -> action_feedback -> management_priority_queue_adjusted -> executive_priority_report

## Customer Value

산출물은 모델 점수표가 아니라 CRM 팀이 이번 주 바로 실행할 수 있는 우선순위 queue와 경영 리포트다.
```

### `projects/online-retail/docs/crm_proposal_memo.md`

```md
# CRM Proposal Memo

## Customer Requirement

고객은 유지, 업셀, 재활성화 캠페인의 우선순위를 데이터 기반으로 정하고 싶어 한다.

## Proposed Design

RFM feature와 재구매 점수를 만들고, 이를 경영 우선순위 점수로 확장한다.

management_priority_score = ml_rebuy_score * 0.35 + expected_value_score * 0.30 + risk_score * 0.20 + execution_readiness * 0.15 + feedback_adjustment

## Recommended Actions

| Segment | Action | Owner |
|---|---|---|
| retain_and_upsell | VIP retention and cross-sell offer | CRM |
| nurture | Personalized nurture campaign | Marketing |
| reactivate | Win-back coupon | CRM |

## Feedback Loop

담당자는 실행 여부, 고객 반응, 매출 기여를 `action_feedback`에 기록한다. 다음 scoring run은 feedback adjustment를 반영해 우선순위를 갱신한다.
```

### `projects/instacart-recommendation/docs/personalization_proposal_memo.md`

```md
# Personalization Proposal Memo

## Customer Requirement

고객은 장바구니 이력을 활용해 개인화 추천을 제공하고, 추천 캠페인을 어떤 순서로 실행해야 하는지 알고 싶어 한다.

## Proposed Design

주문, 상품, 장바구니 데이터를 정제해 basket mart와 product affinity mart를 만들고, 추천 후보를 `recommendation` table로 저장한다. 추천 후보는 예상 장바구니 기여도와 실행 가능성을 기준으로 `management_priority_queue`에 정렬한다.

## Operating Use Cases

| Use Case | Action |
|---|---|
| Basket page | 현재 장바구니와 함께 자주 구매된 상품 노출 |
| CRM campaign | 반복 구매 가능성이 높은 사용자에게 추천 상품 발송 |
| Merchandising | affinity가 높은 상품 조합을 번들 또는 프로모션 후보로 검토 |

## Feedback Loop

노출, 클릭, 장바구니 추가, 구매 여부를 `action_feedback`에 기록하고 다음 추천 우선순위 산정에 반영한다.
```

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
  - management priority score와 feedback loop
  - stakeholder report 요약
  - consulting proposal 재사용 문구

### 구현 파일

- `projects/online-retail/README.md`
- `projects/instacart-recommendation/README.md`
- `projects/online-retail/requirements.txt`
- `projects/instacart-recommendation/requirements.txt`
- `projects/online-retail/docs/data_quality_report.md`
- `projects/instacart-recommendation/docs/recommendation_design.md`

### 작성할 소스

Day 1에서는 두 포트폴리오 각각에 고객 요구사항과 해결 설계를 먼저 작성한다. 같은 Week 1 안에 있어도 Online Retail과 Instacart는 서로 다른 고객 문제를 해결하는 별도 포트폴리오다.

#### `projects/online-retail/README.md`

```md
# Online Retail CRM Priority Portfolio

## Customer Requirement

리테일 고객사는 어떤 고객에게 CRM 예산을 먼저 써야 하는지, 어떤 고객을 유지/업셀/재활성화 대상으로 분리해야 하는지 알고 싶어 한다.

## Proposed Solution

UCI Online Retail 주문 데이터를 수집, 정제, 적재한 뒤 고객 RFM mart와 재구매 가능성 점수를 만든다. 이후 예상 매출 기여도, 이탈 위험, 실행 가능성, 운영 피드백을 결합해 `management_priority_queue`를 생성한다.

## End-to-End Workflow

raw order file -> bronze_online_retail -> silver_order_lines -> customer_rfm_mart -> customer_features -> rebuy_score -> management_priority_queue -> action_feedback -> executive_priority_report

## Business Decision

CRM 팀은 `priority_rank` 순서로 캠페인을 실행하고, 경영진은 Top N 고객군의 예상 매출 기여와 실행 리스크를 확인한다.
```

#### `projects/instacart-recommendation/README.md`

```md
# Instacart Recommendation Operating Portfolio

## Customer Requirement

커머스 고객사는 장바구니 이력을 활용해 개인화 추천을 제공하고, 어떤 추천 캠페인부터 실행해야 매출 상승 가능성이 높은지 알고 싶어 한다.

## Proposed Solution

Instacart 주문/상품/장바구니 데이터를 수집, 정제, 적재한 뒤 basket mart와 product affinity mart를 만든다. 추천 후보는 `recommendation` table에 저장하고, 예상 장바구니 기여도와 실행 가능성, feedback을 결합해 추천 캠페인 우선순위를 만든다.

## End-to-End Workflow

raw orders/products/order_products -> bronze tables -> silver facts/dimensions -> basket_mart -> product_affinity_mart -> recommendation -> management_priority_queue -> action_feedback -> personalization proposal

## Business Decision

마케팅/앱 운영팀은 추천 캠페인 우선순위에 따라 노출, 쿠폰, 번들 프로모션을 실행하고 반응 데이터를 다음 scoring에 반영한다.
```

#### `projects/online-retail/requirements.txt` 및 `projects/instacart-recommendation/requirements.txt`

```txt
pandas
numpy
scikit-learn
openpyxl
pyarrow
```

### 처리 흐름

1. 각 데이터셋의 공식 또는 공개 배포 위치를 확인한다.
2. raw data를 repository 외부 또는 ignored path에 저장하는 기준을 정한다.
3. raw, Bronze, Silver, Gold, feature, output table naming convention을 정의한다.
4. 두 시나리오의 고객 문제를 각각 1문단으로 작성한다.
5. Day 2-5에서 생성할 산출물이 어떤 business decision에 쓰이는지 연결한다.
6. management priority와 feedback table의 공통 컬럼을 정의한다.

### 검증 방법

- README에 데이터 입수 경로와 raw 저장 위치가 있는지 확인한다.
- 각 시나리오가 최소 하나의 business decision과 연결되어 있는지 확인한다.
- 파일 경로와 계층명이 이후 Day 2-5에서 반복 사용되는 이름과 일치하는지 확인한다.
- 고객 요구사항, 해결 설계, 산출물, proposal 문구가 README에서 같은 흐름으로 이어지는지 확인한다.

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

### 작성할 소스

#### `projects/online-retail/scripts/ingest_raw.py`

```python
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
    pd.DataFrame([{"raw_file": str(path), "row_count": len(df), "columns": ",".join(df.columns)}]).to_csv(out / "raw_profile.csv", index=False)

if __name__ == "__main__":
    main()
```

#### `projects/online-retail/scripts/build_silver.py`

```python
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    bronze = pd.read_csv(DATA_DIR / "bronze" / "bronze_online_retail.csv")
    bronze["InvoiceDate"] = pd.to_datetime(bronze["InvoiceDate"], errors="coerce")
    bronze["is_cancelled_invoice"] = bronze["InvoiceNo"].astype(str).str.startswith("C")
    bronze["line_revenue"] = bronze["Quantity"] * bronze["UnitPrice"]

    silver = bronze[
        bronze["InvoiceDate"].notna()
        & bronze["CustomerID"].notna()
        & (bronze["Quantity"] > 0)
        & (bronze["UnitPrice"] > 0)
        & (~bronze["is_cancelled_invoice"])
    ].copy()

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

    (DATA_DIR / "silver").mkdir(parents=True, exist_ok=True)
    silver.to_csv(DATA_DIR / "silver" / "silver_order_lines.csv", index=False)

if __name__ == "__main__":
    main()
```

#### `projects/online-retail/scripts/build_gold.py`

```python
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    silver = pd.read_csv(DATA_DIR / "silver" / "silver_order_lines.csv", parse_dates=["invoice_ts"])
    as_of = silver["invoice_ts"].max() + pd.Timedelta(days=1)

    rfm = silver.groupby("customer_id").agg(
        last_order_ts=("invoice_ts", "max"),
        frequency=("invoice_id", "nunique"),
        monetary=("line_revenue", "sum"),
        product_diversity=("product_id", "nunique"),
    ).reset_index()
    rfm["recency_days"] = (as_of - rfm["last_order_ts"]).dt.days

    gold = DATA_DIR / "gold"
    gold.mkdir(parents=True, exist_ok=True)
    rfm.to_csv(gold / "customer_rfm_mart.csv", index=False)

if __name__ == "__main__":
    main()
```

#### `projects/online-retail/docs/data_quality_report.md`

```md
# Online Retail Data Quality Report

## Customer Requirement

CRM 우선순위가 왜곡되지 않도록 취소 주문, 고객 ID 누락, 비정상 수량/가격을 통제해야 한다.

## Proposed Quality Design

Bronze는 원천을 보존하고, Silver는 CRM 분석에 사용할 수 있는 정상 주문 라인만 남긴다. Gold RFM mart는 Silver 매출 합계와 reconciliation되어야 한다.

## Quality Rules

| Rule | Business Impact |
|---|---|
| Cancelled invoice exclusion | 취소/반품을 매출 기여로 오인하지 않는다 |
| Missing customer exclusion | 고객 단위 CRM score 누락을 방지한다 |
| Positive quantity and price | 비정상 거래가 monetary score를 왜곡하지 않게 한다 |
| Revenue reconciliation | 경영 리포트 수치가 주문 라인 합계와 연결된다 |
```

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
- `study-ml-pipeline`에서 학습한 scoring 방식을 고객 CRM 운영 목적에 맞게 구현한다.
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
- `projects/online-retail/scripts/build_management_priority.py`
- `projects/online-retail/scripts/generate_report_inputs.py`
- `projects/online-retail/scripts/apply_feedback_loop.py`
- `projects/online-retail/verify/verify_rebuy_outputs.py`
- `projects/online-retail/verify/verify_priority_outputs.py`
- `projects/online-retail/verify/verify_feedback_loop.py`
- `projects/online-retail/docs/crm_proposal_memo.md`
- `projects/online-retail/docs/executive_priority_report.md`

### 작성할 소스

#### `projects/online-retail/scripts/train_or_score_rebuy.py`

```python
from pathlib import Path
import numpy as np
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def minmax(s: pd.Series) -> pd.Series:
    return pd.Series(0.5, index=s.index) if s.max() == s.min() else (s - s.min()) / (s.max() - s.min())

def main() -> None:
    rfm = pd.read_csv(DATA_DIR / "gold" / "customer_rfm_mart.csv")
    rfm["recency_score"] = 1 - minmax(rfm["recency_days"])
    rfm["frequency_score"] = minmax(rfm["frequency"])
    rfm["monetary_score"] = minmax(rfm["monetary"])
    rfm["ml_rebuy_score"] = (rfm["recency_score"] * 0.35 + rfm["frequency_score"] * 0.25 + rfm["monetary_score"] * 0.40).round(4)
    rfm["crm_segment"] = np.select(
        [rfm["ml_rebuy_score"] >= 0.75, rfm["ml_rebuy_score"] >= 0.50],
        ["retain_and_upsell", "nurture"],
        default="reactivate",
    )
    rfm["score_reason"] = "RFM score from recency, frequency, and monetary value"

    out = DATA_DIR / "outputs"
    out.mkdir(parents=True, exist_ok=True)
    rfm[["customer_id", "ml_rebuy_score", "crm_segment", "score_reason", "monetary", "recency_days"]].to_csv(out / "rebuy_score.csv", index=False)

if __name__ == "__main__":
    main()
```

#### `projects/online-retail/scripts/build_management_priority.py`

```python
from pathlib import Path
import numpy as np
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def minmax(s: pd.Series) -> pd.Series:
    return pd.Series(0.5, index=s.index) if s.max() == s.min() else (s - s.min()) / (s.max() - s.min())

def main() -> None:
    score = pd.read_csv(DATA_DIR / "outputs" / "rebuy_score.csv")
    score["entity_type"] = "customer"
    score["entity_id"] = score["customer_id"]
    score["expected_value_score"] = minmax(score["monetary"])
    score["risk_score"] = minmax(score["recency_days"])
    score["execution_readiness"] = np.where(score["crm_segment"] == "retain_and_upsell", 0.90, 0.65)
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
    score["business_reason"] = "Priority combines rebuy likelihood, expected value, churn risk, execution readiness, and feedback."
    score = score.sort_values("management_priority_score", ascending=False)
    score["priority_rank"] = range(1, len(score) + 1)
    score.to_csv(DATA_DIR / "outputs" / "management_priority_queue.csv", index=False)

if __name__ == "__main__":
    main()
```

#### `projects/online-retail/scripts/apply_feedback_loop.py`

```python
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    queue = pd.read_csv(DATA_DIR / "outputs" / "management_priority_queue.csv")
    feedback_path = DATA_DIR / "outputs" / "action_feedback.csv"
    if feedback_path.exists():
        feedback = pd.read_csv(feedback_path)
    else:
        feedback = queue.head(3)[["entity_type", "entity_id"]].copy()
        feedback["action_id"] = ["crm_1", "crm_2", "crm_3"]
        feedback["accepted"] = [1, 1, 0]
        feedback["outcome_value"] = [100.0, 50.0, 0.0]

    feedback.to_csv(feedback_path, index=False)
    accept = feedback.groupby(["entity_type", "entity_id"], as_index=False)["accepted"].mean().rename(columns={"accepted": "acceptance_rate"})
    adjusted = queue.merge(accept, on=["entity_type", "entity_id"], how="left")
    adjusted["acceptance_rate"] = adjusted["acceptance_rate"].fillna(0.5)
    adjusted["feedback_adjustment"] = (adjusted["acceptance_rate"] - 0.5) * 0.10
    adjusted["management_priority_score"] = (adjusted["management_priority_score"] + adjusted["feedback_adjustment"]).clip(0, 1)
    adjusted = adjusted.sort_values("management_priority_score", ascending=False)
    adjusted["priority_rank"] = range(1, len(adjusted) + 1)
    adjusted.to_csv(DATA_DIR / "outputs" / "management_priority_queue_adjusted.csv", index=False)

if __name__ == "__main__":
    main()
```

#### `projects/online-retail/docs/crm_proposal_memo.md`

```md
# CRM Proposal Memo

## Customer Requirement

고객은 유지, 업셀, 재활성화 캠페인 대상을 감이 아니라 데이터 기반 우선순위로 정하고 싶어 한다.

## Proposed Design

RFM mart에서 `ml_rebuy_score`를 만들고, 예상 매출 기여도와 이탈 위험, 실행 가능성, feedback adjustment를 결합해 `management_priority_queue`를 생성한다.

## Management Priority Formula

management_priority_score = ml_rebuy_score * 0.35 + expected_value_score * 0.30 + risk_score * 0.20 + execution_readiness * 0.15 + feedback_adjustment

## Feedback Loop

CRM 담당자는 실행 여부와 고객 반응을 `action_feedback`에 기록한다. 다음 run은 acceptance_rate를 반영해 priority score를 조정한다.
```

### 처리 흐름

1. Gold RFM mart를 기준으로 customer-level feature dataset을 만든다.
2. 학습 또는 scoring 기준일을 정의해 future leakage를 막는다.
3. 재구매 가능성 점수는 `study-ml-pipeline`에서 학습한 scoring 접근을 사용하되, 고객 담당자가 설명 가능한 feature와 score_reason을 함께 남긴다.
4. `rebuy_score` table에 customer_id, score, segment, recommended_action, score_reason을 저장한다.
5. `management_priority_queue`에 customer_id, priority_rank, management_priority_score, business_reason을 저장한다.
6. score distribution과 segment별 고객 수를 report input으로 저장한다.
7. `action_feedback`이 있으면 feedback adjustment를 계산해 다음 priority score에 반영한다.
8. CRM proposal memo에 유지, 재활성화, 업셀, 모니터링 action을 쓴다.
9. executive priority report에 이번 주 Top N 실행 대상과 기대 효과를 작성한다.

### 검증 방법

- feature 기준일 이후의 주문 정보가 feature에 섞이지 않았는지 확인한다.
- `rebuy_score`의 customer_id가 RFM mart의 customer_id와 연결되는지 확인한다.
- score와 segment가 null 없이 생성되는지 확인한다.
- `management_priority_queue`의 priority_rank가 중복되지 않고 score 내림차순과 일치하는지 확인한다.
- `action_feedback`이 같은 customer_id 또는 action_id로 priority queue와 연결되는지 확인한다.
- proposal memo가 실제 segment와 recommended_action을 근거로 작성되었는지 확인한다.

### 완료 기준

- feature 목록과 target 또는 scoring policy가 문서화되어 있다.
- scoring 평가와 고객 운영 활용 기준이 정의되어 있다.
- `rebuy_score` 테이블이 report와 proposal의 근거로 사용할 수 있게 생성되어 있다.
- `management_priority_queue`와 `action_feedback` 구조가 만들어져 운영 feedback loop가 설명되어 있다.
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

### 작성할 소스

#### `projects/instacart-recommendation/docs/recommendation_design.md`

```md
# Recommendation Design

## Customer Requirement

고객은 장바구니 이력을 활용해 개인화 추천을 만들고, 추천이 어떤 데이터 근거로 생성되는지 운영자가 이해할 수 있기를 원한다.

## Proposed Design

orders, products, order_products를 fact/dimension 구조로 정리하고, basket mart와 product affinity mart를 만든다. 추천 결과는 단순 상품 목록이 아니라 캠페인 실행 후보로 관리한다.

## Data Model

| Layer | Output |
|---|---|
| Bronze | 원천 orders/products/order_products 보존 |
| Silver | key integrity가 검증된 주문, 상품, 주문상품 fact |
| Gold | `basket_mart`, `product_affinity_mart` |
| Output | `recommendation`, `management_priority_queue`, `action_feedback` |
```

#### `projects/instacart-recommendation/scripts/build_gold.py`

```python
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def main() -> None:
    orders = pd.read_csv(DATA_DIR / "silver" / "silver_orders.csv")
    lines = pd.read_csv(DATA_DIR / "silver" / "silver_order_products.csv")

    basket = lines.groupby("order_id", as_index=False).agg(
        item_count=("product_id", "count"),
        reordered_count=("reordered", "sum"),
    ).merge(orders, on="order_id", how="left")

    pairs = lines.merge(lines, on="order_id", suffixes=("_anchor", "_recommended"))
    pairs = pairs[pairs["product_id_anchor"] != pairs["product_id_recommended"]]
    affinity = pairs.groupby(["product_id_anchor", "product_id_recommended"], as_index=False).size()
    affinity = affinity.rename(columns={"size": "co_purchase_count"})
    affinity["affinity_rank"] = affinity.groupby("product_id_anchor")["co_purchase_count"].rank(method="first", ascending=False)

    gold = DATA_DIR / "gold"
    gold.mkdir(parents=True, exist_ok=True)
    basket.to_csv(gold / "basket_mart.csv", index=False)
    affinity.to_csv(gold / "product_affinity_mart.csv", index=False)

if __name__ == "__main__":
    main()
```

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

- Day 4의 basket/product mart를 입력으로 고객 개인화 운영에 사용할 recommendation workflow를 구현한다.
- 포트폴리오 산출물에 적합한 추천 방법을 선택한다.
  - co-occurrence rule
  - product affinity ranking
  - repeat purchase likelihood
  - next basket recommendation
- recommendation output table을 생성한다.
- 개인화 결과를 조회할 API 또는 query interface 초안을 작성한다.
- 고객사가 추천 결과를 어떻게 활용할 수 있는지 매출 상승 제안 메모를 작성한다.

### 구현 파일

- `projects/instacart-recommendation/scripts/build_recommendations.py`
- `projects/instacart-recommendation/scripts/build_management_priority.py`
- `projects/instacart-recommendation/scripts/draft_query_interface.py`
- `projects/instacart-recommendation/scripts/apply_feedback_loop.py`
- `projects/instacart-recommendation/verify/verify_recommendation_outputs.py`
- `projects/instacart-recommendation/verify/verify_priority_outputs.py`
- `projects/instacart-recommendation/verify/verify_feedback_loop.py`
- `projects/instacart-recommendation/docs/personalization_proposal_memo.md`
- `projects/instacart-recommendation/docs/executive_priority_report.md`

### 작성할 소스

#### `projects/instacart-recommendation/scripts/build_recommendations.py`

```python
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def minmax(s: pd.Series) -> pd.Series:
    return pd.Series(0.5, index=s.index) if s.max() == s.min() else (s - s.min()) / (s.max() - s.min())

def main() -> None:
    orders = pd.read_csv(DATA_DIR / "silver" / "silver_orders.csv")
    lines = pd.read_csv(DATA_DIR / "silver" / "silver_order_products.csv")
    affinity = pd.read_csv(DATA_DIR / "gold" / "product_affinity_mart.csv")

    latest_orders = orders.sort_values("order_number").groupby("user_id").tail(1)
    recent_products = latest_orders[["user_id", "order_id"]].merge(lines[["order_id", "product_id"]], on="order_id")
    recs = recent_products.merge(affinity, left_on="product_id", right_on="product_id_anchor")
    recs = recs.rename(columns={"product_id_recommended": "recommended_product_id"})
    recs["recommendation_score"] = minmax(recs["co_purchase_count"])
    recs["reason"] = "Frequently bought with a product in the user's latest basket"
    recs = recs.sort_values(["user_id", "recommendation_score"], ascending=[True, False])
    recs["rank"] = recs.groupby("user_id").cumcount() + 1

    out = DATA_DIR / "outputs"
    out.mkdir(parents=True, exist_ok=True)
    recs[["user_id", "recommended_product_id", "rank", "recommendation_score", "reason"]].to_csv(out / "recommendation.csv", index=False)

if __name__ == "__main__":
    main()
```

#### `projects/instacart-recommendation/scripts/build_management_priority.py`

```python
from pathlib import Path
import pandas as pd

PROJECT_DIR = Path(__file__).resolve().parents[1]
DATA_DIR = PROJECT_DIR / "data"

def minmax(s: pd.Series) -> pd.Series:
    return pd.Series(0.5, index=s.index) if s.max() == s.min() else (s - s.min()) / (s.max() - s.min())

def main() -> None:
    recs = pd.read_csv(DATA_DIR / "outputs" / "recommendation.csv")
    recs["entity_type"] = "recommendation_campaign"
    recs["entity_id"] = recs["user_id"].astype(str) + "_" + recs["recommended_product_id"].astype(str)
    recs["expected_basket_value_score"] = minmax(recs["recommendation_score"])
    recs["missed_opportunity_risk"] = 1 - minmax(recs["rank"])
    recs["execution_readiness"] = 0.80
    recs["feedback_adjustment"] = 0.0
    recs["management_priority_score"] = (
        recs["recommendation_score"] * 0.35
        + recs["expected_basket_value_score"] * 0.30
        + recs["missed_opportunity_risk"] * 0.20
        + recs["execution_readiness"] * 0.15
    ).clip(0, 1)
    recs["recommended_action"] = "Expose recommendation in basket page or CRM campaign"
    recs["business_reason"] = "Priority combines recommendation relevance, basket opportunity, missed opportunity risk, and execution readiness."
    recs = recs.sort_values("management_priority_score", ascending=False)
    recs["priority_rank"] = range(1, len(recs) + 1)
    recs.to_csv(DATA_DIR / "outputs" / "management_priority_queue.csv", index=False)

if __name__ == "__main__":
    main()
```

#### `projects/instacart-recommendation/docs/personalization_proposal_memo.md`

```md
# Personalization Proposal Memo

## Customer Requirement

고객은 개인화 추천을 통해 장바구니 크기와 반복 구매를 늘리고 싶어 한다. 동시에 어떤 추천 캠페인부터 운영해야 하는지 우선순위가 필요하다.

## Proposed Design

장바구니 동시 구매 패턴으로 `recommendation` table을 만들고, 추천 점수, 예상 장바구니 기여, 기회 손실 위험, 실행 가능성, feedback adjustment를 결합해 `management_priority_queue`를 만든다.

## Feedback Loop

추천 노출, 클릭, 장바구니 추가, 구매 여부를 `action_feedback`에 저장한다. 다음 run은 성과가 높은 추천 사유와 상품 조합의 우선순위를 높인다.
```

### 처리 흐름

1. co-occurrence 또는 product affinity recommendation 방식을 선택하고 선택 이유를 문서화한다.
2. product-pair 또는 user-product 후보를 만들고 score를 계산한다.
3. `recommendation` table에 user_id 또는 basket_context, product_id, rank, score, reason을 저장한다.
4. `management_priority_queue`에 추천 캠페인 후보, 예상 장바구니 기여, 실행 채널, 우선순위 점수를 저장한다.
5. query interface 초안에 입력값과 반환 schema를 정의한다.
6. recommendation quality를 최소 검증한다.
   - 같은 상품 중복 추천 방지
   - 이미 장바구니에 있는 상품 제외 정책
   - 품절/비활성 상품 제외 가능성
   - rank 중복 방지
7. 추천 노출, 클릭, 장바구니 추가, 구매 여부를 `action_feedback`으로 저장하는 운영 기준을 정의한다.
8. personalization proposal memo에 활용 사례, 예상 효과, 운영 한계, 다음 단계를 작성한다.
9. executive priority report에 어떤 추천 캠페인을 먼저 실행할지 정리한다.

### 검증 방법

- recommendation table의 product_id가 product dimension과 연결되는지 확인한다.
- 동일 context 안에서 rank가 중복되지 않는지 확인한다.
- 추천 reason이 비즈니스 사용자가 이해할 수 있는 언어로 생성되는지 확인한다.
- management priority score가 recommendation score, 예상 장바구니 기여, 실행 가능성, feedback을 결합하는지 확인한다.
- feedback 결과가 다음 추천 우선순위에 반영되는 규칙이 문서화되어 있는지 확인한다.
- proposal memo가 recommendation table, query interface, business KPI를 함께 참조하는지 확인한다.

### 완료 기준

- `recommendation` 테이블이 개인화 query interface의 입력으로 사용할 수 있게 생성되어 있다.
- API 초안 또는 query 예시가 문서화되어 있다.
- 추천 캠페인 priority queue와 feedback loop가 운영 산출물로 정의되어 있다.
- 개인화 제안 메모에 활용 사례, 한계, 다음 단계가 포함되어 있다.
- Week 1 학습 노트에 이후 시나리오로 재사용할 패턴이 정리되어 있다.

## 최종 산출물 예시

학습자는 Week 1 종료 시 아래 산출물이 실제 파일 또는 Markdown report 형태로 있어야 한다.

| 산출물 | 최소 내용 |
|--------|-----------|
| `data_quality_report.md` | raw/Bronze/Silver/Gold row count, 제외 정책, 품질 이슈의 매출/CRM 영향 |
| `crm_proposal_memo.md` | 고객 요구사항, scoring 설계, 세그먼트별 CRM 액션, 한계, 다음 단계 |
| `personalization_proposal_memo.md` | 추천 설계, 추천 table schema, 운영 채널, KPI, 실험 계획 |
| `executive_priority_report.md` | 이번 주 Top N 실행 대상, 기대 효과, 실행 부서, feedback 반영 계획 |
| `management_priority_queue` | 경영 우선순위 점수와 추천 액션이 포함된 실행 queue |
| `action_feedback` | 담당자 판단과 고객 반응을 다음 scoring에 연결하는 feedback table |

`executive_priority_report.md` 예시 문단:

```md
## 이번 주 실행 우선순위

이번 주 CRM 우선 실행 대상은 `management_priority_score` 기준 상위 100명입니다.
상위 그룹은 평균 재구매 점수와 예상 매출 기여도가 높고, 최근 구매 간격이 늘어나 이탈 위험도 함께 존재합니다.
추천 캠페인은 장바구니 affinity가 높은 상품 조합 중 실행 가능성이 높은 Top 50 후보부터 적용합니다.

## 운영 피드백 계획

CRM 담당자는 각 action에 대해 실행 여부, 고객 반응, 매출 또는 장바구니 추가 여부를 `action_feedback`에 기록합니다.
다음 주 scoring run에서는 승인률과 성과가 낮은 action의 score를 낮추고, 성과가 높은 segment와 추천 사유의 score를 높입니다.
```

## 최종 정합성 검증

Week 1의 정합성은 개별 스크립트 실행 성공만으로 판단하지 않는다. 데이터 계층, AI/ML output, report, proposal이 같은 근거를 공유해야 한다.

| 검증 영역 | 확인 질문 | 기대 상태 |
|-----------|-----------|-----------|
| 데이터 계층 | raw, Bronze, Silver, Gold의 책임이 분리되어 있는가 | 원천 보존, 정제, 분석 mart가 서로 다른 역할을 가진다 |
| lineage | output table이 어떤 Gold mart와 feature에서 생성되었는가 | README 또는 design 문서에서 추적 가능하다 |
| key integrity | customer_id, order_id, product_id가 계층 간 유지되는가 | output table이 mart와 join 가능하다 |
| leakage control | scoring 또는 추천 기준 시점 이후 정보가 feature에 섞이지 않았는가 | 기준일과 train/evaluation policy가 문서화되어 있다 |
| quality to business | 품질 이슈가 단순 오류가 아니라 business risk로 설명되는가 | report에 매출, CRM, 추천 신뢰도 영향이 적혀 있다 |
| priority scoring | 경영 우선순위 점수가 모델 점수, 예상 가치, 위험, 실행 가능성을 결합하는가 | `management_priority_queue`에서 산식과 rank를 확인할 수 있다 |
| feedback loop | 운영 feedback이 다음 scoring에 반영되는가 | `action_feedback`과 `feedback_learning_log`가 존재하고 adjustment rule이 문서화되어 있다 |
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
