---
name: learning-and-retro
description: Human-focused learning, scaffolding, and retrospective center. Use to build a personalized learning roadmap, run a milestone learning retrospective, or conduct a coding-session retrospective with prioritized environment and workflow improvements.
---

# Learning, Scaffolding & Retrospective Center

Pick the mode that fits what the human needs right now:

## Mode 1: Learning Path & Scaffolding
Use when building capability in a topic over multiple sessions.

1. Assess baseline knowledge and target outcomes (ask the user directly for anything unknown).
2. Sequence topics from fundamentals to applied practice.
3. Define milestone projects and time-boxed checkpoints.
4. Add deliberate practice exercises with clear feedback criteria.
5. Guardrails: keep milestones realistic for the stated schedule, include practice and reflection in every phase, and avoid resource overload by curating a small set of materials.

**Output:** Milestone-based roadmap, practice assignments, and a progress review rubric.

## Mode 2: Learning Retrospective
Use after completing a milestone to adjust the plan using real evidence.

1. Review completed work against target outcomes.
2. Identify recurring blockers and weak concepts.
3. Prioritize what to **reinforce** versus what to **defer**.
4. Adjust pacing and upcoming practice tasks.
5. Set the next milestone and a measurable checkpoint.

**Output:** Progress retrospective, updated learning plan, and next milestone definition.

## Scaffolding Rules: Worked Examples & Visuals
- **Worked examples first:** When introducing a new concept, pattern, or debugging technique, walk through one complete, annotated real example *before* asking the learner to solve one alone. Gradually fade hints across follow-up exercises (full example → partial fill-in → independent task).
- **Use visuals when structure matters:** For multi-step flows, mental models, state transitions, or before/after comparisons, include a clean diagram (Mermaid flowchart/sequence/state diagram or side-by-side table) instead of dense prose. Build complex diagrams incrementally—add one layer at a time so the learner watches the system assemble.
- **Concrete over abstract:** Tie every visual and worked example to the actual codebase, bug, or milestone artifact being learned.

## Mode 3: Coding Session Retrospective
Use to improve the human's and coding agent's environment after a session. Default to the current session unless another is specified; read primary sources (logs, diffs, configs) before diagnosing.

Evaluate candidates across these categories:
- **Navigation:** Were files hard to find or linked by hidden dependencies? Would a navigation pointer help?
- **Automated checks:** Check existing `lint`/`check`/`test` scripts and CI first. Flag unwired/broken checks or missing guardrails (no pre-commit hook or CI check) before inventing new ones.
- **Coding standards:** Classify violations first—*mechanical* rules (fixed syntax, banned API, import/location rule) get a deterministic check (linter rule, hook, CI job); reserve `CODING_STANDARDS.md` for genuine judgment calls.
- **Steering files (`AGENTS.md` / `CLAUDE.md`):** Keep them sparse (navigation pointers only). Move standards to `CODING_STANDARDS.md` or automated checks; flag no-op instructions that don't change behavior.
- **Tool economy:** Flag expensive or token-heavy tool calls and CLI/MCP friction.
- **Information access:** Flag missing visibility (e.g., teed dev-server logs, read-only diagnostics).

*Reference:* Implementation carries the most context pressure (explore, edit, debug); review carries the least (reads a diff). Put coding-standards enforcement on review and deterministic checks, not on implementation instructions.

**Output:** Prioritized improvement candidates ordered by severity, ready for the human to pick and approve.
