---
name: html-slides
description: Design and engineer presentation-grade HTML/CSS slide decks with fixed aspect ratio scaling, Swiss grid composition, incremental step reveals, keyboard/overview navigation, and zero-defect PDF export.
---

# HTML Slide Deck Engineering & Design

## 1. Stage Architecture (Non-Negotiable)
- Default to a **Fixed Logical Canvas** (`1920×1080` or `1280×720`, `16:9`) centered inside a `100dvw × 100dvh` letterboxed stage. Compute uniform scale via `ResizeObserver`:
  ```js
  const scale = Math.min(stage.clientWidth / W, stage.clientHeight / H);
  deck.style.transform = `translate(-50%, -50%) scale(${scale})`;
  ```
  *Why:* Text wraps identically on a 13" laptop, 4K monitor, projector, and PDF export—zero reflow surprises.
- Only use `scroll-snap-type: y mandatory` vertical decks if the user explicitly asks for a scrollable narrative deck. Never mix both models.
- Maintain generous outer safe margins (`64px–80px` on `1280×720`, `96px–120px` on `1920×1080`) and anchor a quiet persistent chrome bar (section eyebrow top-left, slide counter `04 / 16` bottom-right).

## 2. Projector-Grade Typography & Density Budgets
Projectors wash out low contrast and shrink perceived legibility. Enforce hard floors (values for `1280×720`; multiply by `1.5×` for `1920×1080`):
- **Hero / Cover Title:** `56px–84px` (`line-height: 1.02`, tracking `-0.03em`)
- **Slide Headline (Takeaway):** `34px–44px` (`line-height: 1.12`)
- **Body / Bullets:** `20px–26px` (`line-height: 1.4`) — never below `18px` for core content
- **Code Blocks:** `16px–19px` monospace, max `10–14` lines; dim non-relevant lines (`opacity: 0.35`) and highlight active lines with a subtle left accent bar
- **Footnotes / Sources:** `12px–14px` strictly in bottom chrome
- **Density Rule:** One thesis per slide. Aim for <= 40–50 words of body copy, max 3–5 bullets (<= 2 lines each), and >= 35% open whitespace. If content spills, **split into two slides**—never shrink fonts to cram.
- **Headline Craft:** Write **assertion headlines** ("Caching cuts p99 latency by 68%"), not passive topic labels ("Caching Results").

## 3. Slide Grid & Archetype Rotation
Build slides on an explicit **12-column CSS Grid** with consistent vertical rhythm. Never repeat the same slide layout more than twice consecutively. Rotate across archetypes:
1. **Title / Cover:** Bold headline, 1-line subtitle, author/date metadata, subtle geometric or SVG motif.
2. **Chapter Divider:** High-contrast inverted or accent canvas signaling a major topic transition (`02` oversized numeral + title).
3. **Hero Metric / Thesis:** Single oversized stat (`120px–160px`, `tabular-nums`) + sharp 1-line implication.
4. **Asymmetric Split (60/40 or 55/45):** Visual/diagram/code on the dominant side, 2–3 synthesized points on the other.
5. **Bento Evidence Grid:** 3–4 cleanly proportioned metric/feature tiles with clear hierarchy (1 focal tile larger than others).
6. **Architecture / Flow Diagram:** Clean inline `<svg>` with uniform stroke weights (`2px`), crisp `<marker>` arrowheads, generous node padding, and semantic accent fills (avoid messy ASCII art or cramped boxes).
7. **Comparison Matrix:** Side-by-side "Before vs. After" or compact table (<= 4 columns, <= 5 rows) with one highlighted winning column/row.
8. **Quote / Pullout:** Minimal typographic focus with attribution and generous negative space.

## 4. Navigation, Fragments & Presenter Ergonomics
- **Keyboard Controls:**
  - `ArrowRight` / `Space` / `PageDown`: advance next fragment (`data-step`), or next slide when fragments finish
  - `ArrowLeft` / `PageUp`: previous fragment or slide
  - `Home` / `End`: jump to first / last slide
  - `G`: toggle **Overview Grid** (scaled thumbnail wall for jumping to any slide)
  - `N`: toggle **Speaker Notes** drawer (read from `<aside class="notes">`, hidden by default)
  - `F`: toggle Fullscreen API
- **Never hijack browser shortcuts:** Ignore keydowns when `e.metaKey || e.ctrlKey || e.altKey` is true (`Cmd/Ctrl+P`, `R`, `F`, `L`, `C` must work normally).
- **URL Hash Sync:** Reflect active slide in `location.hash` (`#slide-4`) and initialize from hash on load so refreshes and deep links work.
- Add a slim top/bottom progress bar (`transform: scaleX(progress)`, `transform-origin: left`) and subtle edge click/swipe zones.

## 5. Transitions & Zero-Defect PDF/Print Export
- Keep slide transitions crisp (`220ms–320ms`, `opacity`/`transform` only). Disable spatial transitions under `prefers-reduced-motion: reduce`.
- **Mandatory `@media print` Block** (tested for Chrome "Save as PDF" with Background Graphics enabled; see `css-responsive-layout` for advanced `@page` margin boxes and named landscape/portrait pages):
  ```css
  @media print {
    @page { size: 1280px 720px; margin: 0; } /* Match logical canvas W x H */
    html, body {
      width: 1280px; height: auto; margin: 0; padding: 0;
      overflow: visible !important; background: transparent !important;
      print-color-adjust: exact; -webkit-print-color-adjust: exact;
    }
    .stage, .deck {
      position: static !important; transform: none !important;
      width: 1280px !important; height: auto !important;
    }
    .slide {
      position: relative !important; display: grid !important;
      width: 1280px !important; height: 720px !important;
      opacity: 1 !important; visibility: visible !important; transform: none !important;
      break-after: page; page-break-after: always; overflow: hidden !important;
    }
    [data-step], .reveal { opacity: 1 !important; transform: none !important; }
    .hud, .notes, .overview, .progress { display: none !important; }
  }
  ```
