---
name: important-principles
description: Core engineering principles for designing, refactoring, debugging, measuring, testing, and verifying code, plus REST and GraphQL API design. Use when making architectural/type/boundary/API decisions, cutting complexity, tracing root causes, running benchmarks/evals, writing behavior tests, or proving work before declaring done.
---

# Important Engineering Principles

Synthesized from 16 core engineering principles into four operational phases.

## 1. Thinking, Design & Boundaries
- **Foundational Thinking (Data Before Logic):** Define core types early, trace every access pattern, and pick structures that match dominant paths. DRY the *structure*, not every line. Before sharing state between concurrent actors, ask what happens if another modifies it—if not "nothing," isolate. Scaffold shared enablers (CI, tests, types) first, after deleting dead code.
- **Model the Domain:** Encode rules in data structures instead of scattered conditionals so invalid states become unrepresentable. Prefer state machines over paired booleans, discriminated unions/registries over sprawling `if/else` chains, and reducers over ad hoc mutation. Keep boring code when the shape is clear and local.
- **Type System Discipline:** Make the compiler reject illegal states, mismatched primitives, and unhandled variants. Brand semantic primitives, parse all external data (JSON, RPC, CLI, config, env, DB rows) into typed models at the boundary, and derive types from authoritative schemas. (For TS syntax, see `typescript-pro`.)
- **Boundary Discipline:** Validate, narrow types, and handle errors strictly at system boundaries (CLI, config, external APIs, network). Inside, trust the types—no redundant re-validation or nil checks. Keep transport/framework types out of the public surface and extract pure business logic functions behind a thin shell.
- **API Design (REST & GraphQL):** Define consumers, use cases, and constraints before modeling resources or schema types. Specify consistent errors, versioning, pagination, and auth strategy upfront, and validate contracts with concrete examples. For detailed templates and checklists, see [`references/api-design/`](./references/api-design/) (`resources/implementation-playbook.md`, `references/rest-best-practices.md`, `references/graphql-schema-design.md`, `assets/api-design-checklist.md`, `assets/rest-api-template.py`).
- **Redesign From First Principles:** When integrating a new requirement, don't bolt it on—ask *"if we were writing this from scratch with this requirement, what would we build?"* Read all affected files, propagate changes through types/docs/examples, and deliver incrementally.
- **Exhaust the Design Space:** For novel UI interactions or architectural decisions with no precedent (or feel-dependent UX), build 2–3 competing prototypes and compare side by side before committing.

## 2. Simplicity, Readability & Reuse
- **Subtract Before You Add:** Remove dead code, redundant validators, and stub references *before* building. Cut before polishing. Design for observed usage, not speculative edge cases. Simplify prompts and delete reference stubs that add no novel content.
- **Laziness Protocol:** Consolidate repeated decisions behind one source of truth and pass a simple flag. Make the smallest diff that solves the problem—fewer lines beat "elegant" boilerplate.
- **Minimize Reader Load:** Guard both axes: (1) layers between question and answer, and (2) hidden/mutable state in the reader's head. Inline one-caller wrappers and pass-through adapters. Shrink state scope (returns > locals > fields > module > global); derive instead of sync. *Test:* can a new reader answer *"where does X come from?"* and *"what can change X?"* in under 30 seconds?
- **Encode Lessons in Structure:** When you repeat an instruction a second time or see a recurring correction, encode the rule as a lint, metadata flag, runtime check, or script instead of more prose. If judgment is required, make the instruction prominent with a concrete failure example.

## 3. Debugging & Operational Reliability
- **Fix Root Causes:** Reproduce first. Trace every symptom back to the *first* place the system did something wrong, instrument when stuck, and fix the pattern everywhere. Ask whether the triggering state is legitimate: if it should never exist, guards/retries/swallowed errors/clamped values hide the bug. Propose the cheap, always-on signal that would have surfaced it immediately.
- **Make Operations Idempotent:** Every state-changing command, lifecycle step, or loop must converge to the same end state across crashes, restarts, and retries. Derive steps from *current state* vs. goal, write to a temp path and rename atomically, and ensure leftovers (locks, temp files, half-written records, claimed jobs) are recognizable as stale. *Test:* what happens if it runs twice, or crashes at every possible point?

## 4. Verification, Testing & Numbers
- **Prove It Works:** Verify against the real artifact directly—run the feature, read the actual value, inspect the diff. Proxies (mtimes, self-reports, cached output, "it compiles") don't count. Suspect your observation method before the system when a check fails. Prefer a deterministic script over a one-time look.
- **Test Behavior, Not Implementation:** Assert what callers observe through the public interface (return values, error types callers branch on, readable state, external service effects)—never private helpers or internal call order. Judge each test against two edits:
  1. *Break the behavior* → test must **fail**.
  2. *Refactor internals preserving observables* → test must **pass**.
  Pair negative assertions ("never happens") with a positive case where it *does*.
- **Explain the Number:** Before measuring or reporting a speedup, latency, throughput, or eval result:
  - Write the decision and noise floor before running; stop if run-to-run spread exceeds the effect.
  - Ask *"why not double?"* and identify the limiter from a profile/counters (not a guess).
  - Rule out alternate causes (errors, skipped/cached work, unexecuted paths, untuned baselines, noise).
  - Always report **run count**, **spread**, and **limiter** with the number.
  For performance numbers, run [benchmark-checklist](../benchmark-checklist/SKILL.md). For evals, check task completion, cross-trial/model consistency, and scenario relevance.
