# AGENTS.md - Data-to-AI Consulting Portfolio Lab

This file provides repository guidance for Codex-style coding agents working in `C:\Users\roadseeker\study\study-scenario-portfolio`.

## Project Purpose

This repository is a portfolio-grade **data-to-AI consulting capability lab**.

The purpose of this project is to learn and demonstrate the complete workflow from data pipeline engineering to AI/ML delivery using six real-world datasets and business scenarios.

This is not a project for simply "building something that works." The deeper goal is to develop consulting-grade capability: diagnosing a customer's business problem, designing the data and ML workflow, implementing the pipeline, validating data and model quality, interpreting operational impact, and packaging the result into stakeholder-ready reports, demos, and proposal language.

The project follows the plan defined in:

- `docs/plan/04_scenario_pipeline_portfolio_plan_2026.md`

Each scenario should practice the full consulting workflow:

`customer problem framing -> source data understanding -> data collection -> data quality validation -> Bronze/Silver/Gold modeling -> feature generation -> model training or analytical method -> prediction/result storage -> API or dashboard serving -> operational report -> proposal-ready business interpretation`

The final outcome should prove that the practitioner can help real customers solve business problems with data pipelines and AI/ML systems, not merely write isolated code.

## Repository Root and Reference Projects

- This project's root folder is `study-scenario-portfolio`.
- The local root path is `C:\Users\roadseeker\study\study-scenario-portfolio`.
- Interpret relative paths such as `projects/`, `docs/`, and `templates/` from this root.
- Reference data pipeline project: `C:\Users\roadseeker\study\study-data-pipeline`.
- Reference ML pipeline project: `C:\Users\roadseeker\study\study-ml-pipeline`.

The core consulting learning thesis is: **good AI/ML requires a reliable data pipeline first**.

Therefore, every portfolio scenario should treat the `study-data-pipeline` infrastructure as the default data foundation, not an optional later-stage add-on. Kafka, Flink, NiFi, Spark, Delta Lake, Airflow, PostgreSQL, and Redis are the standard reference infrastructure for data collection, cleaning, transformation, loading, validation, orchestration, and serving support.

Default data-to-AI flow:

`source data -> NiFi ingest/routing -> Kafka topic/replay -> Flink streaming validation/enrichment -> Spark/Delta Bronze/Silver/Gold -> feature dataset -> AI/ML model -> prediction/recommendation/forecast/sentiment output -> API/report/dashboard`

`study-scenario-portfolio` owns scenario code, docs, reports, proposal language, and stakeholder-facing deliverables. `study-data-pipeline` provides the reusable infrastructure environment. `study-ml-pipeline` provides reference patterns for training, evaluation, model artifacts, scoring, and serving.

## Current Working Context

- Current learning and build phase: **Scenario Pipeline Portfolio Build**
- Primary planning document: `docs/plan/04_scenario_pipeline_portfolio_plan_2026.md`
- Supporting planning documents:
  - `docs/plan/01_capability_building_plan_2026.md`
  - `docs/plan/02_data_pipeline_capability_plan_2026.md`
  - `docs/plan/03_ml_pipeline_capability_plan_2026.md`
- Current project focus: converting data pipeline and ML pipeline learning into repeatable consulting portfolio scenarios.

## Scenario Portfolio Scope

The six portfolio scenarios are:

| Order | Topic | Candidate Dataset | Main Business Output |
|-------|-------|-------------------|----------------------|
| Overseas 1 | Ecommerce customer/revenue analysis | UCI Online Retail | RFM mart, rebuy score table, CRM proposal report |
| Overseas 2 | Basket recommendation/personalization | Instacart Market Basket Analysis | recommendation table, personalization API draft, revenue uplift memo |
| Overseas 3 | Logistics/demand forecasting | NYC TLC Trip Record Data | zone-hour demand mart, forecast table, workforce planning report |
| Domestic 1 | Regional parcel volume forecasting | Korea Post parcel volume data | regional delivery forecast, logistics resource planning report |
| Domestic 2 | Commercial district revenue/foot traffic analysis | Seoul commercial district data | commercial district mart, revenue driver report, location recommendation scenario |
| Domestic 3 | Product review/VOC sentiment analysis + RAG | AI Hub product review data | sentiment result table, VOC issue summary, RAG Q&A demo |

Do not collapse these into a single Nexus Pay-only project. Nexus Pay may be used as background learning context from earlier planning, but this repository's primary focus is scenario-based portfolio repetition across multiple datasets and business domains.

## Repository Structure

Current structure:

- `AGENTS.md`: Codex-style agent guidance for this repository
- `CLAUDE.md`: Claude-style agent guidance, kept aligned with AGENTS when relevant
- `docs/plan/`: master planning documents for the 3-month learning and portfolio build

Expected future structure, when implementation begins:

- `projects/`: scenario-specific implementation folders
  - `online-retail/`
  - `instacart-recommendation/`
  - `nyc-tlc-demand/`
  - `korea-post-parcel/`
  - `seoul-commercial-district/`
  - `voc-sentiment-rag/`
- `templates/`: reusable scenario README, report, schema, data quality checklist, and proposal templates
- `docs/reports/`: portfolio-level stakeholder reports and summary deliverables
- `docs/architecture/`: common architecture notes and reusable pipeline patterns
- `docs/quality/`: shared data quality and validation guidance

Do not create these folders preemptively unless the user asks to begin implementation or template setup.

## Artifact Placement Rules

- Planning documents belong under `docs/plan/`.
- Scenario-specific executable code should belong under `projects/{scenario-name}/`.
- Scenario-specific documentation should stay close to its project unless it is a portfolio-level summary.
- Portfolio-level templates should belong under `templates/`.
- Stakeholder-facing summary documents may belong under `docs/reports/`.
- Architecture patterns reused across scenarios may belong under `docs/architecture/`.
- Data quality standards reused across scenarios may belong under `docs/quality/`.

When moving or creating documents, first present the proposed change, reason, and target path, then ask for confirmation.

## Working Rules

- Use `docs/plan/04_scenario_pipeline_portfolio_plan_2026.md` as the primary source of truth for scenario order, scope, datasets, and deliverables.
- Keep the project oriented around repeatable consulting capability, not one-off toy examples.
- Preserve the six-scenario structure unless the user explicitly changes the plan.
- Treat each scenario as a customer problem-solving exercise: problem framing, data pipeline, AI/ML or analytics, serving, reporting, and proposal interpretation should connect.
- Prefer focused, incremental additions that help one scenario or one reusable template become demonstrable.
- Keep data engineering, ML modeling, serving, and reporting synchronized in each scenario.
- Treat docs as first-class deliverables.
- Maintain consistency between plans, READMEs, schemas, scripts, reports, demos, and proposal language.
- Avoid introducing later-stage complexity before the scenario needs it.
- Do not assume Docker, Airflow, MLflow, FastAPI, vector DB, dashboard, or RAG assets already exist inside this repository unless the repository state shows they have been implemented. For data pipeline infrastructure, prefer reusing or referencing `study-data-pipeline` rather than duplicating it here.
- Preserve the Apache open-source and Python-first positioning unless the user explicitly chooses another stack.

## Company Knowledge and Memory Lookup

- Use Neo4j `codex-memory` first when organization, role, policy, procedure, document-location, Git/DevOps, Slack/Confluence, or shared operating context is needed.
- Use the smallest useful memory lookup first. Prefer exact anchor, role, policy, or document entity lookups when the entity name is known.
- Avoid broad keyword searches or full graph reads at the initial lookup stage; expand to relations, source paths, Markdown, Confluence, or Qdrant only when the narrow result is insufficient or conflicting.
- Summarize only the needed observations and source paths instead of carrying long raw memory output forward.

## Documentation Standards

Write documentation in a professional consulting style.

When creating scenario docs, explain:

- business problem
- customer stakeholder and decision context
- dataset source and assumptions
- pipeline architecture
- Bronze/Silver/Gold data model
- data quality checks
- feature generation
- model approach or analytical method, if applicable
- prediction, recommendation, forecast, or analytical output
- serving method, if applicable
- operational report
- stakeholder interpretation
- risks, limitations, and next steps
- proposal reuse angle

Each scenario should be understandable to both technical reviewers and business stakeholders. Technical detail should support the business narrative instead of replacing it.

## Implementation Standards

- Python is the default language for data preparation, validation, feature generation, modeling, and reporting.
- Use SQL where it clarifies data modeling, marts, lineage, or validation.
- Every scenario should have a data-pipeline-first target architecture using NiFi, Kafka, Flink, Spark/Delta, Airflow, PostgreSQL, and Redis from `study-data-pipeline`.
- Use NiFi as the default pattern for source collection, file/API polling, routing, provenance, and ingestion audit.
- Use Kafka as the default event backbone for replayable ingestion, decoupling, lineage, and scenario-specific topics.
- Use Flink as the default streaming layer for validation, cleansing, enrichment, near-real-time aggregates, and stream-derived features.
- Use Spark/Delta as the default batch/lakehouse layer for Bronze/Silver/Gold modeling, historical feature generation, and large-scale transformations.
- Use Airflow as the default orchestration layer for scenario pipelines, including data collection, transformation, validation, model scoring, and report generation.
- Use PostgreSQL/Redis as serving support when marts, feature cache, API lookup, or dashboard query patterns are needed.
- Pandas/CSV scripts are allowed as quick local fallback or unit-level learning aids, but the portfolio-grade completion path should connect to the data pipeline infrastructure.
- Use scikit-learn-compatible patterns for baseline ML unless a scenario explicitly calls for another framework.
- Use FastAPI or Streamlit only when API or dashboard serving is part of the scenario deliverable.
- Use RAG tooling only for the VOC sentiment + RAG scenario or when explicitly introduced by the user.
- Keep sample data fictional or publicly sourced and avoid sensitive personal data.
- Keep verification assets discoverable with names like `verify_*.py`, `verify_*.sh`, or `test_*.py`.
- Prefer production-style naming and realistic business examples over toy examples.

## Data and Environment Safety

- Do not commit secrets, credentials, private API keys, or private customer data.
- Do not store raw sensitive personal data in the repository.
- Treat downloaded raw datasets, generated artifacts, logs, checkpoints, local database volumes, and runtime files as disposable unless the user explicitly wants them versioned.
- Prefer documenting download steps over committing large raw datasets.
- Avoid destructive cleanup beyond the requested scope.
- Keep public dataset usage, license assumptions, and data limitations visible in scenario documentation.

## Architecture Conventions

Each scenario should distinguish:

- raw source data
- Bronze retained source data
- Silver cleaned and standardized data
- Gold analytical marts or model-ready tables
- feature datasets
- model artifacts, when applicable
- prediction, recommendation, forecast, sentiment, or retrieval outputs
- API, dashboard, report, or proposal outputs

For data pipeline work:

- document source systems, ingestion method, schema assumptions, validation rules, and retry or backfill expectations
- distinguish full load, incremental load, CDC, and batch refresh patterns when relevant
- make data quality checks explicit and business-readable
- define the scenario's NiFi flow, Kafka topic contract, Flink validation/enrichment responsibility, Spark/Delta Bronze/Silver/Gold tables, Airflow DAG boundary, and serving storage target

For ML scenarios:

- use time-aware splits where time matters
- prevent leakage from future timestamps and target-derived fields
- document feature columns and target definitions
- store model metrics and stakeholder interpretation
- include false positive, false negative, or operational cost discussion when classification is involved

For recommendation, forecasting, segmentation, and RAG scenarios, document the business decision supported by the output and how a customer team would use it.

## Tech Stack Notes

Use the data-pipeline-first stack as the default architecture for every scenario. Individual implementation steps may start with a local fallback for learning speed, but the consulting-grade target should show how the scenario runs on the shared pipeline infrastructure.

| Layer | Preferred Tools |
|-------|-----------------|
| Source collection | NiFi for file/API/DB ingestion, routing, provenance, and audit |
| Event backbone | Kafka topics for replayable ingestion, decoupling, and lineage |
| Streaming processing | Flink for validation, enrichment, stream aggregates, and near-real-time features |
| Batch/lakehouse processing | Spark, Python, SQL, Delta Lake for Bronze/Silver/Gold and historical features |
| Storage and marts | Delta-style lakehouse layouts, PostgreSQL, local CSV/parquet for fallback |
| Pipeline orchestration | Airflow DAGs as the standard scenario orchestration target; scripts for local fallback |
| Data quality | explicit validation scripts, schema checks, quality reports |
| ML and analytics | scikit-learn baselines, task-appropriate forecasting/recommendation methods |
| Experiment tracking | MLflow when model lineage is part of the scenario |
| Serving | FastAPI for APIs, Streamlit for dashboards, static reports when enough |
| RAG and embeddings | vector DB and embedding workflow for the VOC sentiment + RAG scenario |
| Reporting | Markdown reports, proposal memos, stakeholder-ready summaries |

## Business Context

This project is a portfolio vehicle for building a real consulting business.

The goal is to become capable of handling a full customer engagement, from problem discovery to technical delivery to executive communication. Code, data pipelines, models, dashboards, APIs, reports, and proposal narratives are all treated as parts of the same consulting deliverable.

Each scenario should answer:

- What customer problem is being solved?
- Why does this problem matter operationally or financially?
- What data is required, and what quality risks must be controlled?
- What pipeline, model, or AI workflow should be built?
- How will the output be served or used by the customer?
- What business decision does the result support?
- What risks, limitations, and next steps should be communicated?
- How could this scenario become a paid consulting engagement?

The work should be strong enough to show to CTO, COO, CFO, CMO, and business-owner audiences. Technical correctness matters, but it is not enough; every scenario must connect implementation to customer value.

## Agent Behavior

- Before making broad changes, identify which scenario or shared portfolio asset the task belongs to.
- If a request is ambiguous, prefer the interpretation most consistent with `docs/plan/04_scenario_pipeline_portfolio_plan_2026.md`.
- Do not rewrite unrelated planning documents for style alone.
- Do not move or rename stakeholder-facing deliverables casually.
- If a change affects docs and implementation together, keep them synchronized.
- When adding new files, keep them in the directory structure implied by the scenario portfolio design.
- Before creating or modifying documents, guides, AGENTS instructions, Codex instructions, Claude instructions, repository-structure assets, path corrections, file moves, or stakeholder-facing deliverables, first present the proposed change, reason, and target path, then ask whether the user wants the file created or modified.

## Commit Message Convention

- When suggesting or writing a git commit command, use a single `-m` option with a multi-line message body.
- Format commit messages as: first line summary, blank line, then flat `- ` bullets describing the main changes.
- Keep the summary concise and scoped to the actual change set.
- Write commit messages in Korean by default unless the user explicitly requests another language.
