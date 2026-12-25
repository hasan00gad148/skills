---
name: backend-database-engineering
description: Design and operate backend services, APIs, database architectures, SQL/OLAP queries, performance tuning, migrations, HA/DR, and event-sourced/CQRS systems. Use when architecting APIs or service boundaries, selecting databases, modeling schemas/indexes, tuning EXPLAIN plans, planning zero-downtime migrations, or designing event stores and sagas.
---

# Backend & Database Engineering

Consolidated from `backend-architect`, `database-architect`, `database-admin`, `database-optimizer`, `event-sourcing-architect`, and `sql-pro`.

## 1. Workflow & Safety Guardrails
1. Capture domain, access patterns, scale targets, consistency needs, and NFRs (latency, RPO/RTO, compliance) before picking tech or schemas.
2. Design **data layer → API contracts → resilience & observability → migration/rollout**.
3. **Hard safety rules:**
   - Never run destructive schema changes without verified backups, rollback plan, and staging validation.
   - Never run heavy exploratory queries on production primaries—use read replicas and explicit limits.
   - Never mutate or delete committed events in event-sourced stores; rebuild projections in staging first.

## 2. Service Architecture & API Design
- **Boundaries:** Decompose via DDD bounded contexts; prefer **database per service** over shared DBs. Keep services stateless for horizontal scaling.
- **Contract-first:** Define OpenAPI (REST), GraphQL schema, or Protobuf (gRPC) before implementation.
  - **REST:** Proper methods/status codes, versioning strategy, **cursor/keyset pagination** over large offsets, bulk/batch endpoints with explicit transactions.
  - **GraphQL:** Schema-first + **DataLoader** batching to prevent N+1; persisted queries/APQ for caching.
  - **Real-time / Async:** SSE for 1-way streams, WebSockets for bidirectional, webhooks with HMAC signature verification + idempotent retry + DLQ.
- **Inter-service & resilience:**
  - Sync (REST/gRPC) for queries/immediate invariants; async (queues/Kafka/NATS) for decoupled side effects and fan-out.
  - Build in **timeouts + deadline propagation**, **exponential backoff with jitter + retry budgets**, **circuit breakers**, **bulkheads**, **backpressure/load shedding**, and **idempotency keys** on mutating calls.
  - Add liveness/readiness/startup health checks and graceful degradation fallbacks.
- **Security baseline:** OAuth2/OIDC/JWT or mTLS (service-to-service), RBAC/ABAC, parameterized queries only, rate limiting (token bucket/sliding window), CORS/CSRF, secrets manager (no hardcoded creds), structured audit logs with correlation IDs.
- **Observability:** Structured logs + RED metrics (Rate, Errors, Duration) + OpenTelemetry distributed tracing.

## 3. Data Modeling & Technology Selection
- **Model selection:** Match access pattern & consistency—Relational (PostgreSQL/MySQL) for ACID/complex joins; Document/KV (DynamoDB/Redis/Mongo) for predictable key/doc lookups; Time-series/Columnar (TimescaleDB/ClickHouse) for append-heavy telemetry/OLAP; Search (OpenSearch/Typesense) for inverted full-text; NewSQL (Spanner/CockroachDB/TiDB) for global distributed ACID.
- **Modeling:**
  - Start normalized (3NF) for write integrity; denormalize selectively (materialized views, derived aggregates, star/snowflake schemas for OLAP) only when read profiles justify it.
  - Model hierarchies deliberately (adjacency list, materialized path, closure table) and multi-tenancy (shared schema + RLS vs. schema/DB per tenant) up front.
  - Enforce invariants in the DB (PK/FK, unique, `CHECK`, `NOT NULL`), plus row-level security, encryption at rest/in transit, and PII retention/masking.
- **Transactions & concurrency:** Pick the lowest isolation level that preserves invariants (Read Committed vs. Repeatable Read vs. Serializable); use optimistic locking (version column) or short pessimistic locks with consistent lock ordering to avoid deadlocks.

## 4. SQL, Indexing & Query Optimization
- **Measure first:** Profile with `EXPLAIN (ANALYZE, BUFFERS)`, `pg_stat_statements` / Performance Schema / DMVs, and active lock/blocking queries before editing indexes or schemas.
- **Indexing strategy:**
  - Match index type to predicate: B-tree (equality/range/sort), **composite** (equality columns first, range/sort after; covering `INCLUDE` for index-only scans), **partial** (filtered hot subsets), GIN (JSONB/arrays/FTS), GiST (spatial/ranges), BRIN (large physically ordered time-series).
  - Manage bloat, keep statistics fresh, and avoid indexing every column (every index taxes writes).
- **Query patterns:** Eliminate ORM **N+1** (eager loading / batching / DataLoader). Use window functions, recursive CTEs, semi/anti joins (`EXISTS`/`NOT EXISTS`), `UPSERT`/`MERGE`, and batch inserts. Inspect CTE materialization behavior on older engines.
- **Connection pooling:** Always pool app connections (PgBouncer/MySQL Router) and size pools to DB CPU/I/O, not web worker count.

## 5. Multi-Tier Caching & Scaling
- **Layers:** L1 in-process → L2 distributed (Redis/Memcached) → L3 DB buffer pool → CDN/HTTP (`ETag`, `Cache-Control`).
- **Patterns:** Cache-aside (default), read-through, write-through/write-behind; prevent stampedes with TTL jitter, single-flight/locking, or refresh-ahead. Invalidate via TTL or domain events.
- **Scaling path:** Optimize queries/indexes → pool + read replicas (with eventual consistency awareness) → **table partitioning** (range/hash/list for lifecycle/pruning) → **sharding** (only after single-node limits; pick high-cardinality shard key avoiding hot partitions and cross-shard joins).

## 6. Zero-Downtime Migrations & DB Operations (HA/DR)
- **Expand-and-contract migrations:** Add nullable column/new table → dual-write/backfill in chunks → switch reads → drop old structure in a later deploy. Version with Flyway/Liquibase/Alembic/Prisma and test cutover + rollback in staging.
- **HA & DR:** Configure automated failover without split-brain, multi-region replication aligned to explicit **RPO/RTO**, automated full + incremental backups with **PITR** (WAL/binlog archiving), and **regularly test restores**—untested backups don't exist.
- **Routine hygiene:** Automate vacuum/analyze, index maintenance, lag/lock/connection/CPU/IO alerting, IaC provisioning (Terraform/GitOps), and FinOps right-sizing/storage tiering.

## 7. Event Sourcing, CQRS & Sagas
Use **only** when the domain needs complete audit trails, temporal ("as-of") queries, undo/time-travel, or decoupled read/write scaling—**not** for simple CRUD.
1. Define aggregate boundaries and immutable, focused event streams; **version event schemas from day one**.
2. Append events atomically with correlation/causation IDs; never rewrite history (append compensating/correcting events instead).
3. Build **idempotent** projections/read models with a repeatable rebuild path and snapshots for long-lived aggregates.
4. Coordinate cross-aggregate workflows with **sagas/process managers** (choreography for simple flows, orchestration for complex ones) and explicit compensating actions.

## Key Companion Skills
- Engine-specific Postgres/SQL tuning: `postgresql`, `sql-optimization-patterns`
- Deep event-sourcing/messaging/saga details: `event-store-design`, `projection-patterns`, `saga-orchestration`, `microservices-patterns`
- Auth & API specifics: `auth-implementation-patterns`, `api-design-principles`
