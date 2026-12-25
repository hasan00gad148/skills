---
name: prompt-engineering-patterns
description: Design, optimize, and test production prompts for LLMs and multi-agent systems. Covers CoT/self-consistency, few-shot selection, Constitutional critique-revise, structured templates, XML/JSON formatting, RAG grounding, red-teaming, and token/latency optimization.
---

# Prompt Engineering Patterns

Consolidated from `prompt-engineering-patterns` and `prompt-engineer`.

## 1. Golden Output Rule
When creating or rewriting a prompt, **always display the complete, copy-pasteable prompt text** in a dedicated code block—never just describe it. Pair it with brief implementation notes (techniques, target model settings), test cases/failure modes, and usage variables.

## 2. Progressive Complexity Ladder
Start simple; add complexity only when evals show the simpler prompt fails:
1. **Direct instruction** → unambiguous task verb + target output.
2. **Constraints & format** → scope limits, tone, strict output schema.
3. **Reasoning elicitation** → zero-shot/few-shot CoT, least-to-most decomposition, tree-of-thought, or self-consistency sampling.
4. **Few-shot examples** → 2–5 diverse, semantically matched input→output pairs (avoid example pollution or context bloat).
5. **Critique & revise (Constitutional)** → self-verification pass against explicit criteria before emitting the final answer.

**Canonical Instruction Hierarchy:**
`[System Context & Constraints] → [Task Instruction] → [Examples] → [Input Data] → [Output Format & Verification]`

## 3. Production Prompt Patterns
- **RAG grounding:** Quote/answer *solely* from provided context, require source citations, and instruct the model to state explicitly when context is insufficient.
- **Error recovery & uncertainty:** Request confidence/missing-info flags and define fallback behavior rather than forcing guesses.
- **Model-specific formatting:**
  - *Claude:* XML tags to separate instructions, context, examples, and inputs cleanly; tool-use clarity.
  - *OpenAI:* Structured outputs / JSON mode / function schemas; tune temperature low for extraction/code.
  - *Open-weight (Llama/Qwen/Mixtral):* Match exact chat template/special tokens; tighten length and instructions for smaller parameter counts.
- **Multi-agent & chaining:** Keep each role sharply scoped with explicit input/output contracts, sequential/parallel branches, and failure escalation.

## 4. Testing, Safety & Cost Optimization
- **Version prompts like code** and evaluate on representative inputs + edge cases + **adversarial/jailbreak red-teaming**.
- **Track KPIs:** accuracy, consistency across runs, valid-format rate, latency (p50/p95/p99), and average token cost.
- **Token & latency hygiene:** Move stable instructions to the system prompt (enables prefix caching), cut redundant adjectives, and batch similar calls.

## Bundled Resources (Preserved Intact)
- `references/few-shot-learning.md`, `references/chain-of-thought.md`, `references/prompt-optimization.md`, `references/prompt-templates.md`, `references/system-prompts.md`
- `assets/prompt-template-library.md`, `assets/few-shot-examples.json`
- `scripts/optimize-prompt.py`
