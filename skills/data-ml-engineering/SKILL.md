---
name: data-ml-engineering
description: Design and operate data pipelines, lakehouses, statistical experiments, A/B tests, production ML/MLOps systems, and vector search infrastructure. Use for ETL/ELT, streaming, dbt/Spark/Airflow, EDA/causal inference, feature stores, model training/serving/drift monitoring, or RAG/vector DB architecture.
---

# Data, ML & Vector Engineering

Consolidated from `data-engineer`, `data-scientist`, `data-engineering-data-driven-feature`, `data-engineering-data-pipeline`, `ml-engineer`, `machine-learning-ops-ml-pipeline`, and `vector-database-engineer`.

## 1. Safety & Foundations
- Define **sources, SLAs, data contracts, privacy/PII boundaries**, and **success + guardrail metrics** before writing pipelines or models.
- Validate data *before* writing to production sinks; enforce least-privilege access, encryption, and masking/anonymization for PII.
- Version everything for reproducibility: code, schemas, datasets (DVC/lakeFS), experiments/models (MLflow/W&B), and infra (IaC).

## 2. Data Pipelines, Lakehouses & Storage
- **Pattern selection:** ELT (default for cloud warehouses) | ETL (strict pre-load compliance/transform) | Lambda (batch + speed layers) | Kappa (stream-only) | Lakehouse (Delta Lake / Apache Iceberg / Hudi with ACID transactions + time travel).
- **Ingestion:**
  - *Batch:* Incremental loading via watermark columns, exponential backoff retries, schema validation, invalid records routed to a **DLQ**, lineage columns (`_extracted_at`, `_source`).
  - *Streaming:* Kafka/Pulsar/Kinesis/PubSub with CDC, manual offset commits inside transactions (or idempotent upserts), explicit windowing for late/out-of-order events, and replay support.
- **Orchestration & transforms:** Airflow/Prefect/Dagster with idempotent tasks and SLA alerts. dbt layers: `staging` (dedup, incremental, freshness) → `marts` (dimensional star/snowflake, OBT, or Data Vault + SCDs).
- **Data quality gates:** Automated Great Expectations / dbt tests (`unique`, `not_null`, `relationships`, `accepted_values`, row/freshness/anomaly checks) halting bad promotions.
- **Storage & cost hygiene:** Keep Parquet files ~512MB–1GB, avoid over-partitioning (keep partitions > 1GB), run compaction (`OPTIMIZE`/Z-order/binpack) + vacuum/snapshot expiration, tier hot → warm → cold, and use spot compute for batch.

## 3. Data Science, EDA & Experimentation
- **EDA first:** Profile missing values, outliers, distributions, correlations, cohorts, and baseline funnels before modeling.
- **Experiment design:**
  - Write hypothesis, primary metric, **guardrail metrics**, and minimum detectable effect (MDE) before launch.
  - Run power analysis for sample size; verify proper randomization and check for **sample ratio mismatch (SRM)**.
  - Control for multiple testing (FDR/Bonferroni) and early-stopping bias (or use sequential/Bayesian methods).
- **Causal & statistical rigor:** Distinguish statistical vs. practical significance (report CIs + effect sizes). Use DiD, propensity matching, IV, or synthetic control when RCTs aren't possible.
- **Classical vs. deep:** Start with simple explainable baselines (linear/logistic, GBDTs: XGBoost/LightGBM/CatBoost) before deep learning; validate with temporal splits on time-series data to prevent leakage.

## 4. Data-Driven Feature Delivery Loop
1. **Analyze & hypothesize** (EDA → RICE/ICE-scored hypothesis → experiment design).
2. **Architect & instrument** (feature flags + event taxonomy + control/treatment isolation + kill switch).
3. **Validate in staging** (tracking coverage, funnel definitions, pipeline E2E tests).
4. **Progressive rollout** (dogfood → 1–5% → ramp while watching error rates, p95 latency, and guardrails; auto-rollback on anomalies).
5. **Analyze & decide** (go / iterate / rollback using both primary and guardrail metrics + long-term cohort effects).

## 5. Production ML & MLOps Lifecycle
- **Features:** Centralize online/offline feature parity in a feature store (Feast/Tecton) to prevent training-serving skew.
- **Training & registry:** Modular reproducible pipelines, Optuna/Ray Tune HPO, mixed precision / DDP / FSDP for scale, MLflow/W&B tracking, and gated promotion (`dev → staging → prod`) with instant rollback.
- **Serving & optimization:** Match latency tier—real-time REST/gRPC (FastAPI, TorchServe, Triton, KServe, BentoML), streaming (Kafka + Redis), or batch (Spark/Ray/Dask). Optimize with batching, quantization, pruning, distillation, ONNX Runtime, and warm-up caching. Use canary/shadow/blue-green rollouts + fallback models/circuit breakers.
- **Testing & governance:** Unit tests for transforms, integration tests, **invariance/directional model tests**, fairness/bias checks (demographic parity/equalized odds), and interpretability (SHAP/LIME).
- **Monitoring & drift:** Track prediction quality, latency/throughput, business KPI correlation, and **data/concept drift** (KS test, PSI) with automated retraining triggers and cost attribution.

## 6. Vector Databases & Semantic Retrieval
- **Engine choice:** `pgvector` (simple, keeps ACID/joins with existing Postgres) | Qdrant/Weaviate/Milvus/Pinecone (dedicated high-scale ANN + rich filtering).
- **Pipeline:** Pick embedding model/dimensions by recall vs. cost (384–1536), chunk with overlap preserving semantic boundaries, attach metadata for **pre-filtering** to shrink search space.
- **Indexing & search:** Tune HNSW / IVF / PQ for recall-vs-latency tradeoffs; combine **hybrid search** (dense vector + BM25/keyword) with reranking when precision matters.
- **Operations:** Cache hot queries, monitor embedding drift, and plan blue/green **index rebuilds** when changing embedding models.

## Key Companion Skills
- Vector/RAG deep dives: `rag-implementation`, `similarity-search-patterns`, `vector-index-tuning`
- LLM evaluation & benchmarking: `llm-evaluation`, `benchmark-checklist`
