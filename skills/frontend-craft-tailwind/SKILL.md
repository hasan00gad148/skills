---
name: frontend-craft-tailwind
description: Build high-craft, distinctive, accessible HTML, modern CSS, and Tailwind interfaces. Use for web apps, landing pages, dashboards, and UI components (not fixed-canvas slide decks, Shadow DOM Web Components internals, or WebGL internals). Pair with `css-responsive-layout` for container/media/print/grid architecture and `web-components` for Custom Elements.
---

# Frontend Craft: HTML, Modern CSS & Tailwind

## 1. Preflight (Always Run First)
1. Inspect `package.json` and the entry stylesheet before authoring classes:
   - **Tailwind v4+**: CSS-first (`@import "tailwindcss";` and `@theme { ... }`). Do not create `tailwind.config.js` unless the repo already uses `@config`.
   - **Tailwind v3**: JS config (`tailwind.config.*` + `@tailwind base/components/utilities;`).
2. Audit existing design tokens, CSS variables, and component primitives. Extend the existing system before inventing new colors or radii.

## 2. Aesthetic Direction & Anti-Slop Rules
Commit to **one** clear visual grammar before writing markup (e.g., Swiss Editorial, Linear-style Precision Dark, Warm Paper Minimal, Tactile Brutalist-Light). Never blend incompatible styles.

| Default AI Slop (Avoid) | Craft Replacement |
| :--- | :--- |
| Unmotivated purple/indigo-to-cyan gradients everywhere | 90% calibrated neutral surface ramp + 1 purposeful accent + subtle tonal tinting |
| Flat pure `#000000` dark mode or pure `#ffffff` flat cards | Tinted near-blacks (`oklch(14% 0.01 260)`) + 3–4 stepped surface elevations |
| Heavy blurry `box-shadow` on every card | Layered hairline border (`1px solid color-mix(...)`) + crisp dual-layer shadow (tight ambient + soft key) |
| Generic `Inter` + default `16px` / `24px` sizing everywhere | Deliberate pairing (e.g., geometric/editorial display + crisp UI sans + tabular mono) with tight display tracking |
| Identical 3-column icon-title-paragraph card grids | Asymmetric Bento grids, strong typographic hierarchy, real visual anchors (diagrams, UI mockups, data) |
| Neon glow borders around ordinary inputs/cards | 1px top inner highlight (`inset 0 1px 0 oklch(100% 0 0 / 0.08)`) in dark mode for realistic bevel depth |

## 3. Color System & Surface Elevation (`oklch`)
- Define semantic tokens in `oklch()` (perceptually uniform lightness across hues) and map them into Tailwind (`@theme` in v4 or CSS vars in v3):
  ```css
  :root {
    --bg: oklch(98.5% 0.004 260);
    --surface-1: oklch(100% 0 0);
    --surface-2: oklch(96.5% 0.006 260);
    --ink: oklch(18% 0.015 260);
    --ink-muted: oklch(46% 0.015 260);
    --border: oklch(18% 0.015 260 / 0.10);
    --accent: oklch(56% 0.19 255);
    --accent-ink: oklch(99% 0.005 255);
  }
  ```
- Derive hover, active, and translucent tints dynamically with `color-mix(in oklch, var(--accent) 14%, transparent)` rather than scattering hardcoded hex shades.
- **Contrast floors (WCAG AA minimum):** >= 4.5:1 for body text, >= 3:1 for display text (>= 24px or bold >= 19px) and interactive borders/icons. Never communicate status by color alone.

## 4. Typography & Optical Polish
- **Display headings:** Tighten letter-spacing proportionally to size (`-0.025em` to `-0.04em`), tight leading (`1.05–1.18`), `text-wrap: balance`, and fluid sizing via `clamp(2rem, 1.2rem + 3vw, 4.25rem)`.
- **Body prose:** Leading `1.55–1.65`, line measure capped at `max-width: 65ch`, `text-wrap: pretty`.
- **Micro-labels / Eyebrows / Table headers:** `11px–12px`, uppercase or small-caps, positive tracking (`+0.06em` to `+0.1em`), muted contrast.
- **Data & numbers:** Always set `font-variant-numeric: tabular-nums` on tables, KPIs, pricing, timestamps, and progress counters so digits never jitter horizontally.
- **Optical alignment:** Align icons with text using `inline-flex items-center gap-2` and subtle `0.5px–1px` vertical nudge if needed; match nested radii mathematically (`innerRadius = outerRadius - padding`).

## 5. Depth, Borders & Shadows
- Build shadows in **two layers** (never one muddy blur):
  ```css
  --shadow-card:
    0 1px 2px oklch(15% 0.02 260 / 0.06),
    0 8px 24px -4px oklch(15% 0.02 260 / 0.08);
  ```
- In dark mode, shadows lose contrast against dark canvases—communicate elevation via **lighter surface steps** (+3% to +5% L in `oklch`) and **directional top hairline highlights** (`inset 0 1px 0 oklch(100% 0 0 / 0.07)`).

## 6. Modern CSS Layout & Responsiveness
- **Grid for 2D structure, Flex for 1D alignment.** Space siblings with `gap`—never margin chains.
- Use **Container Queries** (`container-type: inline-size` / Tailwind `@container`) for reusable cards/widgets that appear in both sidebars and wide grids.
- Use `subgrid` (`grid-template-rows: subgrid`) to keep headings, descriptions, and footers horizontally aligned across uneven neighbor cards.
- **Defensive layout guards:**
  - `min-width: 0` on flex/grid children holding long strings, code, or truncated text.
  - `100dvh` (not `100vh`) for full-height shells on mobile browsers.
  - `scrollbar-gutter: stable` on scrollable panels to prevent horizontal layout jumps.
  - `overscroll-behavior: contain` on drawers, modals, and inner scroll containers.
  - Explicit `aspect-ratio` or `width`/`height` on media to eliminate Cumulative Layout Shift (CLS).
- Check at **375px** (no horizontal overflow), **768px** (clean grid reflow), and **1440px–1920px** (max container width, e.g., `max-w-7xl`, so content never stretches into unreadable ribbons).

## 7. Semantic HTML & Complete Interaction States
- Use native elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<button>`, `<a href>`, `<dialog>`) with strict heading order (`h1` -> `h2` -> `h3`).
- Style **every** state on interactive elements: default, `:hover`, `:active` (tactile press), `:focus-visible` (high-contrast ring with `outline-offset: 2px`), `:disabled`, plus UI states (**loading skeleton**, **empty state**, **error state**).
- Never disable `:focus-visible` outlines without supplying an equally visible custom ring.
