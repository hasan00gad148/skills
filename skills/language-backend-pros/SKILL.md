---
name: language-backend-pros
description: Idiomatic modern patterns, concurrency, typing, testing, and profiling for Python 3.12+ (uv/ruff/pyright/pytest), FastAPI (Pydantic V2, async SQLAlchemy 2.0), Temporal Python SDK, Go 1.21+ (goroutines/channels/slog/pprof), and modern JavaScript (ES6+/Node.js/event loop).
---

# Language & Backend Runtime Mastery

Consolidated from `python-pro`, `fastapi-pro`, `temporal-python-pro`, `golang-pro`, and `javascript-pro`.

## 1. Python 3.12+ Ecosystem
- **Tooling:** `uv` (deps/lock/venvs), `ruff` (lint + format), `mypy`/`pyright` (strict type checking), `pyproject.toml`, `pytest` (+ `pytest-asyncio`, Hypothesis property tests, `pytest-benchmark`).
- **Patterns:** Use full type hints (`Protocol`, generics, `match`, `@dataclass`), context managers for resources, generators/`itertools` for streaming memory efficiency, and custom domain exceptions.
- **Concurrency:** `asyncio` for I/O-bound work; `ProcessPoolExecutor` / `multiprocessing` for CPU-bound work. **Never** block the event loop with sync I/O or heavy CPU.
- **Profiling:** Measure with `cProfile`, `py-spy`, and `memory_profiler` before optimizing. Prefer stdlib over new dependencies.

## 2. FastAPI + Pydantic V2 + Async SQLAlchemy 2.0
- **Contracts & DI:** Design request/response schemas with **Pydantic V2** first; use `Annotated` types and `Depends` for clean dependency injection. Use `lifespan` context managers (not deprecated startup/shutdown events) and `pydantic-settings` for config.
- **Async data access:** SQLAlchemy 2.0 async (`asyncpg`/`aiomysql`) + Alembic migrations + pooled sessions. Prevent N+1 with eager loading (`selectinload`/`joinedload`); use cursor pagination, Redis caching, and `httpx.AsyncClient` (pooled).
- **Security & ops:** OAuth2/JWT (`pyjwt`), RBAC, explicit CORS, rate limiting, structured logging (`structlog`/`loguru`), OpenTelemetry + Prometheus metrics, `/health` checks, Uvicorn/Gunicorn tuning, and `TestClient`/`AsyncClient` + `pytest-mock` tests.

## 3. Temporal Python SDK (Durable Workflows)
- **Strict split:** **Workflows** (`@workflow.defn`, `@workflow.run`) = deterministic orchestration only; **Activities** (`@activity.defn`) = all external I/O, retries, and side effects.
- **Determinism laws (workflows):**
  - Use `workflow.now()` (not `datetime.now()`) and `workflow.random()` (not `random.random()`).
  - Zero threading, locks, global mutable state, or direct network/DB calls.
  - Evolve live workflows safely with `workflow.get_version()` and CI **replay tests** against production histories.
- **Activity execution models:** Async (`asyncio`) for non-blocking I/O | Sync multithreaded (`ThreadPoolExecutor`) for blocking I/O | Sync multiprocess (`ProcessPoolExecutor`) for CPU-heavy work. **Never block the async loop.**
- **Reliability:** Make every activity **idempotent**; set explicit `start_to_close_timeout`, `schedule_to_close_timeout`, and `heartbeat_timeout` (with heartbeats for long tasks). Tune `RetryPolicy` and raise `ApplicationError(..., non_retryable=True)` for permanent failures. Keep payloads under **2 MB**.
- **Signals, queries & tests:** `@workflow.signal` for external events (validate & dedup), `@workflow.query` for read-only snapshots. Test with `WorkflowEnvironment` **time-skipping** (runs month-long sleeps instantly) + `ActivityEnvironment` unit tests. Deploy workers with graceful shutdown.

## 4. Go 1.21+
- **Idioms:** Simplicity and composition over inheritance, small consumer-defined interfaces, explicit error handling with `fmt.Errorf("...: %w", err)` (no `panic`/`recover` for control flow), structured logging with `slog`.
- **Concurrency:** Always tie goroutine lifetimes to `context.Context` cancellation and timeouts. Use worker pools, fan-in/fan-out, and `select` with backpressure; guard shared state with `sync` primitives or channels and run `go test -race`.
- **APIs, testing & profiling:** `net/http` / `chi` / `gin` / gRPC; table-driven tests + `testify` + `t.Parallel()` + `testing.B` benchmarks; `golangci-lint` / `staticcheck`; profile CPU/heap/goroutine leaks with `pprof` and `go tool trace`.

## 5. Modern JavaScript (ES6+ / Browser & Node.js)
- **Async & event loop:** Prefer `async`/`await` over promise chains; avoid accidental sequential `await` (use `Promise.all` / `Promise.allSettled` for independent work). Understand microtask vs. macrotask ordering and prevent race conditions (`AbortController` for stale fetches).
- **Boundaries & craft:** Handle errors explicitly at module/IO boundaries, use ESM cleanly, document public APIs with JSDoc, watch browser bundle size, and write async unit tests (Vitest/Jest).

## Key Companion Skills
- Deeper async/packaging/testing: `async-python-patterns`, `uv-package-manager`, `python-packaging`, `temporal-python-testing`, `go-concurrency-patterns`, `javascript-testing-patterns`, `nodejs-backend-patterns`
