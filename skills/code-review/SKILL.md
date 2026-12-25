---
name: code-review
description: Review changes since a fixed point (commit, branch, tag, merge-base) along two parallel axes — Standards (repo rules + Fowler smells) and Spec (requirements vs. diff) — with optional Security, Performance, Static Analysis, and multi-agent routing lenses for large or high-risk PRs.
---

# Code Review (Two-Axis + Specialized Lenses)

Consolidated from `code-review`, `performance-testing-review-ai-review`, and `performance-testing-review-multi-agent-review`.

## 1. Two-Axis Core Process (Parallel Sub-Agents)
1. **Pin fixed point:** Confirm `git rev-parse <ref>` resolves and diff is non-empty (`git diff --merge-base <ref>` + `git ls-files --others --exclude-standard` + `git log <ref>..HEAD --oneline`).
2. **Locate Spec source:** Issue refs in commits → user-supplied path → matching file under `docs/`, `specs/`, `.scratch/` → ask user (skip Spec axis if none).
3. **Locate Standards sources:** `CODING_STANDARDS.md`, `CONTRIBUTING.md`, etc. Always append the **smell baseline** below *(repo standards override baseline; baseline smells are always judgement calls; skip anything tooling enforces)*:
   - **Mysterious Name** (name hides intent → rename) · **Duplicated Code** (repeated logic → extract) · **Feature Envy** (reaches into other object's data → move method) · **Data Clumps** (fields always travel together → bundle type) · **Primitive Obsession** (raw string/number for domain concept → small type) · **Repeated Switches** (same branch cascade → polymorphism/map) · **Shotgun Surgery** (one change hits many files → gather) · **Divergent Change** (one file changes for unrelated reasons → split) · **Speculative Generality** (unused hook/abstraction → delete) · **Message Chains** (`a.b().c().d()` → hide walk) · **Middle Man** (mostly delegates → cut) · **Refused Bequest** (ignores inherited API → compose).
4. **Spawn Standards & Spec sub-agents in parallel** with fresh context windows:
   - *Standards:* Cite file + rule for hard violations; name + quote hunk for judgement-call smells.
   - *Spec:* Report (a) missing/partial requirements, (b) unrequested scope creep, (c) likely wrong implementations—quoting spec lines for each.
5. **Aggregate separately** under `## Standards` and `## Spec` (do **not** merge or rerank across axes—passing one can mask failing the other). End with counts and worst issue *per axis*.

## 2. Optional Specialized Lenses (Large / Security-Sensitive / Perf-Critical PRs)
Add parallel specialist sub-agents or CI static checks based on PR risk:
- **Static analysis & secrets:** Pair with CodeQL (injection/XSS/auth), Semgrep (org rules), SonarQube (complexity/dups), Snyk/Dependabot (CVEs), and TruffleHog/GitGuardian (secrets).
- **Security (OWASP):** Access control/IDOR, crypto/RNG, injection, JWT/session flaws, missing rate limits/audit logs, SSRF; include CWE when applicable.
- **Performance:** N+1 queries in loops, missing indexes, sync external I/O, unbounded in-memory collections, missing pagination/pooling, benchmark regressions.
- **PR sizing & triage:** Deep review `< 200` lines; route `> 1000` lines / `> 50` files for human-led decomposition. Structure specialist findings with `{file, line, severity: CRITICAL|HIGH|MEDIUM|LOW, category, title, description, fixExample}` and resolve conflicting recommendations explicitly before reporting.
