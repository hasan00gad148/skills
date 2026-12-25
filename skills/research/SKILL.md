---
name: research
description: Investigate topics, verify primary sources, run multi-source web searches, ingest shared artifacts (/checkit) without unnecessary ask-back, or orchestrate multi-dimensional deep-dive research reports.
---

# Research & Synthesis

Route to the lightest mode that satisfies the request. All modes share the same provenance rules below.

## Mode Routing

| Request shape | Mode |
| :--- | :--- |
| Specific question, API/doc fact, or repo lookup to delegate | **1. Primary-Source Background Research** |
| Web fact-checking, trend scan, or multi-source comparison | **2. Search & Verification** |
| Terse directive + artifact (`check this out`, `wdyt`, `look into this`, `/checkit` + URL/repo/paper/file/video/thread) | **3. Artifact Ingest (`checkit`)** |
| Comprehensive company/market/product/tech/investment dossier | **4. Deep-Dive Orchestrator** |

## Shared Provenance Rules (All Modes)

- **Primary sources verbatim:** Summaries and search snippets are *discovery*, not citation sources. Read the owning doc, spec, README, source file, or paper section verbatim before claiming `[HIGH]` confidence.
- **Confidence tagging:** Tag claims `[HIGH]` (read verbatim in primary source), `[MED]` (secondary summary / single credible source), or `[LOW]` (unverified / inferred).
- **Verify every URL:** Never fabricate links; note research date, data freshness, contradictions, and explicit information gaps.
- **Quote load-bearing facts:** Include direct quotes for key claims when accuracy matters.

## 1. Primary-Source Background Research

Spin up a **background agent** with a fresh context window so main work can continue in parallel:
1. Investigate against primary sources (official docs, source code, specs, first-party APIs).
2. Capture findings in a single Markdown file, citing each claim's source.
3. Save where the repo already keeps research notes (otherwise pick a sensible location and report the path).

## 2. Search & Verification

1. Clarify the research objective and craft **3–5 query variations** (exact phrases in quotes, negative keywords to prune noise, timeframe qualifiers).
2. Apply domain filtering (prioritize official/authoritative/academic domains; exclude low-trust aggregators).
3. Search broadly first, then fetch promising pages verbatim and follow citation trails.
4. Cross-reference key facts across multiple independent sources; record consensus, contradictions, and source credibility.
5. Output: queries/methodology, curated findings with URLs and direct quotes, structured tables, gaps, and recommended follow-ups.

## 3. Artifact Ingest (`checkit`)

For underspecified asks paired with an artifact, **do not bounce back a clarifying question** for cheap, reversible read/research steps. Infer intent, declare it in one line, and execute. Defer costly/irreversible steps (large multi-agent fan-out, mutating existing notes, filing tickets) as ranked next steps.

Pipeline:
1. **Declare inferred intent:** *"Reading this as: <ask> (artifact type: X; relevant to: <active work>)."* Default for builders: *evaluate against our stack*, not neutral summary.
2. **Contextualize first:** Snapshot active work and search existing repo notes before going external.
3. **Traverse to primitives:**
   - **Repo:** walk the file tree and read canonical files (`SPEC.md`, `README`, core sources).
   - **Docs site:** follow the relevant doc tree, not one landing page.
   - **Paper:** read mechanism/results sections, not just the abstract.
   - **Video / image thread:** inspect both transcript/text *and* visual frames/images (e.g., adaptive scene-change sampling or browser image fetch) rather than dropping visual context.
4. **Analyze:** Extract the core mechanism/claims; tag `[HIGH]` / `[MED]` / `[LOW]`.
5. **Connect:** Link explicitly to ≥1 existing note, decision, or active workstream.
6. **File proactively:** Write the Markdown finding without asking permission; report the path in one line.
7. **Rank next steps:** Build-vs-reuse, follow-up thread, ticket, or spec/ADR tied to active work.

Full contract, artifact-type taxonomy, and self-test: [`references/checkit-lens.md`](references/checkit-lens.md) (eval prompts: [`evals/prompts.json`](evals/prompts.json)).

## 4. Deep-Dive Orchestrator

For multi-dimensional research packages (executive summary + deep-dive files + methodology + citations):
1. **Plan:** Define scope (`lightweight` / `standard` / `comprehensive`), focus (`investment` / `competitive` / `market` / `technical` / `partnership`), format, and key questions.
2. **Deploy specialists in parallel:** Coordinate focused roles—financial/funding, competitive/strategic, product/market, and governance/quality auditor.
3. **Verify & cross-reference:** Target **3+ verified sources per major claim**, track data freshness, and flag gaps explicitly.
4. **Synthesize:** Produce an executive summary, per-dimension deep dives, source citations, and limitations.
5. **Audit:** Confirm source attribution, consistency across sections, and decision-readiness.

Specialist prompts, methodology, and example briefs are preserved in [`references/deep-dive/`](references/deep-dive/METHODOLOGY.md) (agents under `references/deep-dive/.claude/agents/`, examples in `references/deep-dive/examples/RESEARCH_REQUESTS.md`).
