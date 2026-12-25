---
name: plan
description: Turn a goal or feature request into a concise, grounded, executable implementation plan before editing code. Use when asked to "plan", "make a plan", "break this down", or before non-trivial multi-file changes.
---

# Plan

Produce a concrete, minimal plan grounded in the actual repo before modifying code.

## 1. Ground First (Read-Only)
- Inspect the relevant files, entry points, tests, and config before proposing changes. Never invent file paths, symbols, or APIs.
- Identify existing patterns/utilities to reuse rather than creating parallel abstractions.
- If the request is ambiguous or has high-impact unresolved decisions, ask the user (or invoke `grilling` / `align`) instead of silently guessing.

## 2. Scope & Shape
- State the **Goal** in 1–2 sentences.
- List explicit **Non-goals / Out of scope** to prevent creep.
- Pick the smallest change that cleanly solves the problem.

## 3. Write the Plan
Keep steps ordered by dependency (each step verifiable on its own):

1. **Summary** — approach and key tradeoff (why this way over the obvious alternative).
2. **Steps** — numbered, concrete steps referencing exact files/symbols to create, edit, or delete.
3. **Risks & Edge Cases** — only real risks (data loss, migrations, backwards compatibility, perf), with mitigations.
4. **Verification** — exact commands, tests, or manual checks that prove the plan succeeded.

## 4. Handoff
- If the user asked only for a plan, stop and present it for approval before editing.
- For large multi-ticket specs, hand off to `spec-workflow`; for tight pre-code decision convergence, use `align`.
