---
name: grilling
description: Stress-test a plan, decision, change, or idea. Use Mode 1 (Grill) for interactive design-tree interviews with the user, or Mode 2 (Interrogate) for adversarial multi-reviewer challenges where only findings proven by a real run survive.
---

# Grilling & Adversarial Interrogation

Choose the mode that matches the request:

## Mode 1: Grill (Interactive Design-Tree Interview)
Use to stress-test the user's thinking on a plan, decision, or idea until shared understanding is reached.

Map the problem as a **design tree**: every decision branches into the decisions that hang off it. Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled—the questions you can ask *now* without guessing at answers you haven't heard yet. Ask the whole frontier in one round, numbered, with a recommended answer, then wait for the user's answers before the next round.

Format each round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

- Word each question so "yes" accepts your recommended answer.
- Each round's answers reshape the tree and push the frontier outward. Dependent questions belong in a *later* round.
- Finding *facts* is your job, never the user's. Dispatch a read-only subagent to look up anything discoverable in the codebase or environment; put only *decisions* to the user.
- Done when the frontier is empty. Do not act until the user confirms shared understanding.

## Mode 2: Interrogate (Adversarial Proof-Based Review)
Use for "interrogate", "adversarial review", "multi-model review", "challenge this", "stress test this code", "find blind spots", or "tear this apart". Adversaries try to break a change or design; a finding survives **only when a run proves it**. Report findings—do not apply fixes.

1. **Frame:** Scope is what the user names; otherwise the branch diff from its merge base through the working tree. Restate the intent from the user's message, commits, and PR description. Ask if unclear.
2. **Fan out:** Spawn independent adversaries (following `arena` worktree setup if running in parallel, substituting `interrogate reviewers` for `arena runners`, and copying uncommitted changes into each worktree). Give each adversary the scope, intent, and this brief:
   > Break this change. Prove each finding with a run against the real code (failing test, repro script, or command output showing wrong behavior). For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, exact command, actual output, and required output. Leave out anything you did not run (style, naming, structure, or hypothetical future risks). No findings is a valid result.
3. **Verify:** Rerun each finding's command (`arena` verification step). Keep only findings whose output reproduces the failure and breaks the intent. Drop the rest. Merge findings sharing a root cause. Keep every verified finding across all adversaries.
4. **Output:**
   - **Intent:** the restatement.
   - **Findings:** for each verified finding — command, output, how it breaks intent, and which adversaries found it (or "no verified findings").
   - **Dropped:** per adversary, count of dropped findings and why.
