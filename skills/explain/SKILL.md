---
name: explain
description: Explain how code works, why a decision was made, or re-pitch a confusing explanation simply. Use for "how does X work" walkthroughs, ownership/layering questions, "why does X work this way" / design rationale / postmortems, and "wait what" resets.
---

# Explain

Pick the mode that matches the user's question:

## Mode 1: How (Runtime & Architecture)
Use for "how does X work?", code walkthroughs before changing something, and placement/ownership/layering questions ("where should this live?", "which package owns this?").

1. If the scope is ambiguous, state your interpretation and explore; the user can redirect.
2. Spawn one read-only subagent to explore and explain in one pass with this brief:
   > You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.
3. Present the explanation with light edits for clarity or conversation context. Do not substantially rewrite it.

## Mode 2: Why (Decisions & History)
Use for "why does X work this way?", "why we picked Y", design rationale, regressions, postmortems, or data-backed thresholds.

- Answer from the **record**, not just the current code: read the commits and PR discussions that introduced the target and each later change, plus other sources if the trail is thin.
- Cite what the authors wrote.
- Mark your own inferences explicitly as inferences.
- State clearly what the record does not answer.

## Mode 3: Wait What (Re-Pitch Clearly)
Use when the last message did not land ("wait what", "I don't understand", "re-pitch that").

- Give a little bit of context first.
- Write in plain, direct Simplified Technical English (short sentences, active voice, one idea per sentence).
- Use the ubiquitous language from `GLOSSARY.md` (follow `GLOSSARY-MAP.md` to the right one if the repo has more than one).
