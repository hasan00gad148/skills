---
name: create-verification-skill
description: Generate a project-local verification skill — either an app-driving behavioral verification skill (UI/CLI/TUI/API with Launch, Doctor, Drive, Evidence, Cleanup, feature map) or a formal verification skill (TLA+/SMT/model-checking for races, retries, state machines, parsers, unsafe code).
---

# Create a Verification Skill

Consolidated from `create-verification-skill` and `create-formal-verification-skill`. Write the generated skill for the next agent reading it cold, mid-change—zero placeholders, grounded in real repo commands and names.

## Choose Mode
- **Mode A — App / Behavioral Verification** (default): Prove user-facing behavior by launching, driving, and capturing evidence from the real app.
- **Mode B — Formal Verification**: When concurrency, retries, state machines, parsers, or unsafe code need guarantees beyond example tests ("model-check this race", "prove this invariant").

---

## Mode A: Behavioral Verification Skill
1. **Interview the repo, not the user:** Determine primary **Surface** (UI/CLI/TUI/API/desktop), **Run** command + readiness signal + seed/auth, **Drive** harness (prefer existing Playwright/Cypress/expect/PTY/curl before adding one), **Observe** evidence types, and **Isolate** (parallel ports/dirs or warn against double-driving). Fix broken startup before generating.
2. **Generate `.cursor/skills/verify-<app>/SKILL.md`** with YAML frontmatter (`name: verify-<app>`, `description`) and these sections:
   - **Launch:** Exact start command from empty data dir (migrations/seed included) and true *usable* readiness signal (not just port open). For CLIs/TUIs, build once and start isolated PTY/tmux sessions.
   - **Doctor:** One read-only check verifying process, right build/version, port ownership, and auth.
   - **Drive:** Real selectors/commands (prefer ARIA labels, `data-*`, routes, prompt strings over coordinates/tab order).
   - **Evidence:** Exercise real user paths; capture action + resulting state + side effects (files/rows/messages). Verify what dry-runs actually skip.
   - **Cleanup:** Kill only PIDs started by this run (never by process name). Delete scratch state, **never the proof artifacts**.
   - **Helpers:** Executable scripts with exact invocation examples shown in `SKILL.md`.
3. **Seed Feature Map:** Create `features/README.md` + top 3–5 user-facing feature docs following [`references/feature-map-example/`](references/feature-map-example/). Each uses the four H2s: `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>`, and `Gotchas`. Never weaken a journey to bypass missing seed data.
4. **Prove End-to-End Before Hand-off:** Run Launch → Doctor → drive **one** mapped feature → Evidence → Cleanup, confirm evidence survives cleanup, and clean up after failed attempts too. Disclose any stand-in steps (e.g., local container vs. target VM).

---

## Mode B: Formal Verification Skill
1. **Pick the highest-value target** where a bug costs the most and tests reach the least (not the easiest property).
2. **Let the question choose the tool:**
   - Event ordering / races / distributed protocols → **model checker** (**TLA+** default in any language).
   - Code-level safety / overflow / data-structure invariants → SMT/code verifier (or property-based testing on real code if none exists).
   - Unbounded size guarantees → proof assistant.
   - Prefer tools the repo's team can install and run cheaply.
3. **Quality Laws:**
   - **True to the code:** Every model step maps to an actual file/function/atomic step using repo nouns.
   - **Able to fail:** Demonstrate each property catching a real broken variant (removed check / reordered step).
   - **Findings stay findings:** Report counterexamples plainly; never weaken properties or touch product code unasked.
   - **Honest scope:** State bounds, assumptions, and what is *not* covered.
   - **Cheap & synced:** One reproducible command; record covered files/functions and the **sync commit**.
4. **Generate the project-local skill** (frontmatter + run/diagnose/update steps + coverage record + sync commit). If TLA+, reference [`/statechart`](../statechart/SKILL.md) **by name only** (don't copy its CLI flags/paths).
5. **Prove Before Hand-off:** Introduce a scratch break in real code, confirm the generated skill catches it, revert the scratch break, and report tool, bounds, plain-language findings, and limitations.
