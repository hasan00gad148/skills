---
name: architecture-engineering
description: Design, review, apply patterns to, and deepen software architecture. Covers pre-code shape sketching, Clean/Hexagonal/DDD/EDA design reviews (C4, ADRs, quality attributes), and codebase deepening scans that output visual HTML reports.
---

# Architecture Engineering

Consolidated from `architect`, `architect-review`, `architecture-patterns`, and `improve-codebase-architecture`.

## Choose Mode
1. **Sketch (before coding):** Trace touched systems, sketch **two competing shapes** (types, signatures, module boundaries), pick the one where each state has one owner, each task has one way to do it, and callers know least. Redesign instead of patching repeated workarounds. *(For large/contested designs, invoke `arena`.)*
2. **Review (system/PR design):** Evaluate context, quality attributes (reliability, scalability, security, maintainability, testability, observability, cost), and pattern fit:
   - Check bounded contexts/DDD, Clean/Hexagonal dependency direction (inner layers don't depend on outer), SOLID, distributed resilience (circuit breakers, bulkheads, timeouts, idempotency, sagas/outbox), data ownership, and Zero-Trust boundaries.
   - Rate impact (`High`/`Medium`/`Low`), list violations & tradeoffs, document with C4 diagrams / OpenAPI / ADRs (`architecture-decision-records`), and require validation plans for high-risk changes.
3. **Patterns:** Apply Clean Architecture, Hexagonal (Ports & Adapters), and DDD incrementally based on real domain complexity—don't over-abstract simple CRUD. Open `resources/implementation-playbook.md` for full checklists and templates.
4. **Deepen Codebase (visual audit):**
   - Scope via user focus or `git log --oneline` hot spots; read `GLOSSARY.md` and relevant ADRs first.
   - Use `codebase-design` vocabulary strictly (**module**, **interface**, **depth**, **seam**, **adapter**, **leverage**, **locality**; apply the **deletion test**: would deleting it concentrate complexity or just move it?).
   - Explore with a fresh sub-agent for shallow modules, bounced comprehension, broken locality, leaky seams, and hard-to-test surfaces.
   - Write a self-contained temp HTML report (Tailwind + Mermaid CDN + before/after diagrams + `Strong` / `Worth exploring` / `Speculative` badges + top recommendation) following [`HTML-REPORT.md`](HTML-REPORT.md). Open it for the user and ask which candidate to explore.
   - When picked, run `grilling` + `domain-modeling` inline (update `GLOSSARY.md`; offer an ADR when a candidate is rejected for a load-bearing reason).

## Bundled Resources (Preserved Intact)
- `resources/implementation-playbook.md` — Clean/Hexagonal/DDD patterns & checklists (from `architecture-patterns`).
- `HTML-REPORT.md` — HTML scaffold, diagram patterns, and styling guide (from `improve-codebase-architecture`).
