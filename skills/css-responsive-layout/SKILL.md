---
name: css-responsive-layout
description: Architect modern responsive CSS layouts using intrinsic sizing, @media (including @media print and @page), @container queries and units (cqi/cqb/cqw/cqh), dynamic viewport units (svh/dvh/lvh), CSS Grid (template areas, subgrid, breakout grids, RAM), aspect-ratio, text-wrap, and responsive background/media handling.
---

# Modern CSS Responsive & Layout Engineering

## 1. Layout Hierarchy (Default Order of Tools)
1. **Intrinsic CSS first** (`minmax()`, `fit-content()`, `clamp()`, `flex-wrap`, `auto-fit`)—let content negotiate space before writing breakpoints.
2. **`@container` queries** for reusable components/cards that move between sidebars, main columns, modals, and grids.
3. **`@media` queries** only for macro page shells, input/device capabilities, user preferences, and print pagination.
4. Use **logical properties** (`inline-size`, `block-size`, `padding-inline`, `margin-block`, `inset-inline-start`) so layouts adapt cleanly across LTR/RTL and writing modes.

## 2. Viewport Units (`svh`, `dvh`, `lvh`, `vi`, `vb`)
Legacy `100vh` ignores mobile browser chrome and clips content behind toolbars; `100vw` includes vertical scrollbar width and causes horizontal overflow.

| Unit | Behavior on Mobile Chrome | Use For |
| :--- | :--- | :--- |
| `svh` / `svi` | Small viewport (bars expanded) | Hero sections & CTAs that must fit completely on first load with zero jump |
| `dvh` / `dvi` | Dynamic viewport (tracks bar show/hide) | App shells, full-screen drawers, modal backdrops, split editors |
| `lvh` | Large viewport (bars collapsed) | Full-bleed decorative backdrops (`position: fixed`) |
| `100%` | Excludes scrollbar width | Full-width document wrappers (**prefer over `100vw`**) |

- Always pair fallback if targeting very old browsers: `min-height: 100vh; min-height: 100dvh;`.
- Avoid `100dvh` on content-scrolling marketing sections where bar resize triggers jarring text jumps—use `100svh` there instead.

## 3. `@container` Queries & Container Query Units
```css
.card-slot {
  container: card / inline-size; /* shorthand: container-name / container-type */
}
.card {
  display: grid;
  gap: clamp(0.75rem, 2.5cqi, 1.5rem);
}
.card__title {
  font-size: clamp(1rem, 3.2cqi + 0.35rem, 1.625rem);
}
@container card (inline-size >= 28rem) {
  .card { grid-template-columns: 12rem minmax(0, 1fr); align-items: center; }
}
```
- **Units:** `cqi` (1% container inline size—preferred for fluid spacing/type), `cqb` (block), `cqw` / `cqh` (physical), `cqmin` / `cqmax`.
- **Two critical traps:**
  1. Never set `container-type: size` unless the container has an explicit height/aspect-ratio—block size containment collapses intrinsic height to `0`. Use `inline-size` for almost all cards/sections.
  2. A container **cannot query itself**—put `container` on the parent wrapper and style its descendants.
- **Style queries** (`@container style(--variant: featured) { ... }`): treat as progressive enhancement; keep a class/data-attribute fallback for non-supporting engines.

## 4. `@media` Queries (Range Syntax, Capabilities & Preferences)
- Use modern **range syntax**: `@media (width >= 48rem)` and `@media (48rem <= width < 75rem)` (no `min-width`/`max-width` off-by-1px overlaps).
- **Input & capability queries** (never infer touch from screen width alone):
  - `@media (hover: hover) and (pointer: fine)` — gate hover reveals and tooltips here.
  - `@media (pointer: coarse)` — ensure hit targets are at least `44px × 44px` with visible affordances.
- **User preference queries:** `prefers-color-scheme`, `prefers-reduced-motion`, `prefers-contrast: more`, `forced-colors: active` (preserve borders/outlines in Windows High Contrast).

## 5. `@media print` & `@page` Pagination
```css
@page {
  size: A4 portrait;
  margin: 16mm 14mm;
  @bottom-right {
    content: "Page " counter(page) " of " counter(pages);
    font-size: 9pt;
  }
}
@page :first { margin-top: 24mm; }
@page landscape { size: A4 landscape; }

@media print {
  html, body { background: #fff !important; color: #111 !important; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
  nav, .no-print, [data-ui-chrome] { display: none !important; }
  h1, h2, h3 { break-after: avoid; page-break-after: avoid; }
  figure, table, pre, .card, tr { break-inside: avoid; page-break-inside: avoid; }
  p { orphans: 3; widows: 3; }
  .wide-table { page: landscape; }
  a[href^="http"]::after { content: " (" attr(href) ")"; font-size: 0.85em; }
}
```
- Use named pages (`page: landscape`) for wide tables/diagrams, and reset `overflow: hidden` / `height: 100dvh` on scroll shells so browsers do not truncate content after page 1.

## 6. CSS Grid Magic (`grid-template-areas`, Breakout, RAM, `subgrid`)
- **Named `grid-template-areas`** (clean macro shells that reshuffle without changing DOM order):
  ```css
  .app-shell {
    display: grid;
    grid-template:
      "header" auto
      "main"   minmax(0, 1fr)
      "nav"    auto / minmax(0, 1fr);
  }
  @media (width >= 60rem) {
    .app-shell {
      grid-template:
        "header header" auto
        "nav    main"   minmax(0, 1fr) / 16rem minmax(0, 1fr);
    }
  }
  .site-header { grid-area: header; }
  .site-nav    { grid-area: nav; }
  .site-main   { grid-area: main; min-width: 0; }
  ```
- **RAM pattern (no breakpoints needed):** `grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));`. Use `auto-fit` to stretch items across sparse rows; use `auto-fill` to preserve empty track slots for uniform card widths.
- **Full-bleed editorial breakout grid:**
  ```css
  .prose-grid {
    display: grid;
    grid-template-columns:
      [full-start] minmax(1rem, 1fr)
      [wide-start] minmax(0, 8rem)
      [content-start] min(100% - 2rem, 65ch) [content-end]
      minmax(0, 8rem) [wide-end]
      minmax(1rem, 1fr) [full-end];
  }
  .prose-grid > *        { grid-column: content; }
  .prose-grid > .wide    { grid-column: wide; }
  .prose-grid > .full    { grid-column: full; }
  ```
- **`subgrid` alignment** (keeps titles, descriptions, and footers flush across sibling cards):
  ```css
  .card-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr)); gap: 1.5rem; }
  .card-grid > .card {
    display: grid;
    grid-row: span 3; /* title, body, footer */
    grid-template-rows: subgrid;
    gap: 0.75rem;
  }
  ```
- **Gotchas:** Use `minmax(0, 1fr)` instead of bare `1fr` so long code/URLs don't blow out tracks. Use `grid-auto-flow: dense` only on non-interactive/visual mosaics (it scrambles DOM vs. visual tab/reading order).

## 7. `aspect-ratio` & `text-wrap` Polish
- **`aspect-ratio`:** Set explicit ratio (`aspect-ratio: 16 / 9;`) on media frames, embeds, and skeletons to eliminate CLS. Inside flex/grid containers, add `align-self: start;` (or `min-height: 0;`) when cross-axis stretching distorts the computed ratio.
- **`text-wrap`:**
  - `text-wrap: balance;` on headings/pullquotes (balances line lengths; browsers typically cap balancing at ~6 lines).
  - `text-wrap: pretty;` on body prose/captions/cards (prevents single-word orphan lines).
  - `text-wrap: stable;` on editable regions (`contenteditable`) so lines above the caret don't reflow while typing.
  - Pair with `max-width: 65ch;` for prose readability and `overflow-wrap: anywhere;` for long tokens/URLs.

## 8. Background Images & Responsive Media Handling
- **CSS Backgrounds:**
  - Pair `background-size: cover;` with intentional focal `background-position: 50% 30%;` (faces/subjects aren't always centered) and `background-repeat: no-repeat;`.
  - Use `image-set()` to serve next-gen formats & DPR variants:
    ```css
    background-image:
      linear-gradient(to top, oklch(12% 0.01 260 / 0.85), transparent 60%),
      image-set(
        url("hero.avif") type("image/avif") 1x,
        url("hero@2x.avif") type("image/avif") 2x,
        url("hero.jpg") type("image/jpeg") 1x
      );
    ```
  - **Never** use `background-attachment: fixed` on mobile/iOS Safari (it janks or zooms wildly). Emulate fixed backdrops with a `position: fixed; inset: 0; z-index: -1;` layer or compositor transform.
  - Always place a directional gradient scrim between background photography and foreground text to guarantee >= 4.5:1 contrast.
- **Content Images (`<img>` / `<picture>`):** Prefer real `<img>` over CSS `background-image` for meaningful/LCP content. Set `width`/`height` + `aspect-ratio`, `object-fit: cover; object-position: ...;`, `decoding="async"`, `loading="lazy"` below the fold, and `fetchpriority="high"` (never `lazy`) on the LCP hero image.

## 9. Defensive Responsive Guards
- `overflow-x: clip;` on `html`/`body` or page shells (unlike `overflow-x: hidden`, `clip` does **not** break `position: sticky`).
- `min-width: 0;` on flex/grid children holding truncated text, tables, or code blocks.
- `scrollbar-gutter: stable;` on scrollable panels to prevent layout shift when scrollbars appear.
- `overscroll-behavior: contain;` on modals, drawers, and sidebars so wheel/touch scroll doesn't chain to the page.
