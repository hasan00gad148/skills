---
name: spec-workflow
description: End-to-end spec and execution workflow covering async discovery questionnaires, spec synthesis from context, single-ticket implementation, and multi-ticket parallel spec orchestration.
---

# Spec & Implementation Workflow

Pick the mode matching the current stage of work:

| Stage / Need | Mode |
| :--- | :--- |
| Decision blocked on knowledge held by someone else | **1. Discovery Questionnaire** (`to-questionnaire`) |
| Turn existing conversation + repo context into a published spec | **2. Spec Synthesis** (`to-spec`) |
| Implement one ticket or small spec on the current branch | **3. Single-Item Implementation** (`implement`) |
| Implement an entire spec with a multi-ticket task graph | **4. Multi-Ticket Spec Orchestration** (`implement-spec`) |

## 1. Discovery Questionnaire (`to-questionnaire`)

Turn an unresolved decision into an async Markdown questionnaire. **Grill the send, not the subject**—only ask the user what they can answer:
1. **Who is it going to?** Role, expertise, relationship, and what they know that the user doesn't.
2. **What do you need back?** Concrete decisions or facts required to move forward.
3. **Write `to-questionnaire-<slug>.md`:** Frame as a discovery questionnaire, most-important-first, grouped under `##` themes, one idea per question with a `>` answer stub and optional one-line *_Why this matters:_* note. Include: Title, Purpose, From/To/How used, Context (1 paragraph), How to answer (deadline, effort, flag uncertainty), Theme sections, and `## Anything else?`. Report the path.

## 2. Spec Synthesis (`to-spec`)

Synthesize what is already discussed—**do not interview the user**.
*(If an issue tracker and triage vocabulary are required and unconfigured, prompt the user to set them up.)*
1. **Explore repo:** Match domain glossary vocabulary and respect existing ADRs.
2. **Propose test seams & confirm:** Prefer existing seams and the highest, fewest seams possible (ideal: one). Confirm seams with the user before publishing.
3. **Publish spec** (apply `ready-for-agent` triage label) using:
   - `## Problem Statement` (user perspective)
   - `## Solution` (user perspective)
   - `## User Stories` (extensive numbered list: *"As an `<actor>`, I want `<feature>`, so that `<benefit>`"*)
   - `## Implementation Decisions` (modules, interfaces, architectural/schema/API decisions; avoid brittle file paths or code snippets—exception: trimmed decision-rich prototype snippets like state machines/schemas)
   - `## Testing Decisions` (external behavior only, modules tested, prior art)
   - `## Out of Scope`
   - `## Further Notes`

## 3. Single-Item Implementation (`implement`)

1. If a ticket reference is given, fetch it (and its spec) and state its title; ask if ambiguous.
2. Invoke `tdd` where possible at pre-agreed seams.
3. Run typechecking and targeted tests regularly; run the full test suite once at the end.
4. Commit to the current branch.
5. Invoke `code-review` on all commits made in this session and commit any fixes on top.

## 4. Multi-Ticket Spec Orchestration (`implement-spec`)

Goal: entire spec implemented on a single **integration branch** with every ticket closed cleanly. Treat tickets as a **task graph** with blocking edges and always work the ready **frontier**.

Delegate hands-on work and debugging to **fresh-context subagents**. Keep messages sparse using **context pointers** (spec, tickets, notes, commits) rather than duplicating text.

1. Read the spec and tickets to map the task graph.
2. *(Optional)* Run an **exploration subagent** saving shared Markdown notes outside the repo for implementers.
3. Create the **integration branch**. (Open a draft PR after the first merge if the tracker closes work via PRs or requested.)
4. Spawn parallel background **implementer subagents** (one per ready frontier ticket, each in its own worktree/branch):
   - Confirm base matches the integration branch (reset onto it if not).
   - Build the ticket using `tdd`.
   - Merge the integration branch tip into its branch before reporting done.
5. Merge each completed ticket into the integration branch via a **merger subagent**.
6. Launch new implementer subagents as the frontier opens.
7. Once all tickets are merged, run `code-review` on the integration branch and fix findings in a single fresh implementer subagent.
8. Finalize draft PR (rewrite body keeping closing refs, comment review report, mark ready) or resolve tickets and report the integration branch.
9. Clean up all implementer worktrees.
