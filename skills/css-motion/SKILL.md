---
name: css-motion
description: Engineer smooth, physically grounded CSS animations, springs, micro-interactions, dialog/popover transitions, and scroll-driven animations without layout thrash or accessibility regressions.
---

# CSS Animation & Motion Engineering

## 1. Compositor Performance Law
- **Animate only compositor properties:** `transform` (`translate`, `scale`, `rotate`), `opacity`, and sparing `clip-path`.
- **Never animate layout/paint triggers:** `width`, `height`, `top/left/right/bottom`, `margin`, `padding`, `border-width`, `font-size`, or `box-shadow` directly on every frame.
  - *Shadow hover trick:* Put the elevated shadow on a `::after` pseudo-element at `opacity: 0` and transition its `opacity` to `1`.
  - *Accordion height trick:* Transition `grid-template-rows: 0fr` -> `1fr` on a grid wrapper whose inner child has `overflow: hidden; min-height: 0;`.
  - *Layout reorder / shared-element move:* Use **FLIP** (First -> Last -> Invert via `transform` -> Play back to `none`).
- **GPU Memory Discipline:** Never scatter `will-change: transform` globally. Apply it only to elements actively animating (or toggle via class/JS), and avoid animating large `filter: blur()` or full-viewport `backdrop-filter` layers.

## 2. Motion Tokens, Timing & Real CSS Springs
Duration scales with **distance and surface area**, never one arbitrary speed for everything:
- **Micro feedback** (press, switch, checkbox, hover): `110ms–170ms`
- **Component transitions** (dropdown, popover, tab indicator, tooltip): `180ms–280ms`
- **Large surfaces** (modal, drawer, sheet, page section): `300ms–480ms`
- **Exit asymmetry:** Exits should be **20–30% faster** than enters—users want dismissed UI out of the way immediately.

```css
:root {
  /* Decelerate smoothly into rest (enters & moves) */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);
  /* Crisp exit */
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
  /* Subtle physical spring (~5% overshoot) via CSS linear() */
  --ease-spring-snappy: linear(
    0, 0.012 1.5%, 0.05 3.1%, 0.21 6.7%, 0.64 14.2%, 0.89 20.5%,
    1.01 26.8%, 1.05 32.5%, 1.04 39%, 1.01 49%, 0.995 60%, 1 75%, 1
  );
}
```
- Reserve `linear` strictly for continuous loops (spinners, marquees, scrubbed scroll progress).
- Never use browser default `ease` for signature hero/UI motion—it feels sluggish on the tail.

## 3. Modern CSS Motion APIs
- **Animating `display: none` / `<dialog>` / Popovers** (progressive enhancement):
  ```css
  dialog[open] {
    opacity: 1;
    transform: translateY(0) scale(1);
    transition:
      opacity 220ms var(--ease-out-quart),
      transform 260ms var(--ease-out-expo),
      display 220ms allow-discrete,
      overlay 220ms allow-discrete;
  }
  @starting-style {
    dialog[open] { opacity: 0; transform: translateY(10px) scale(0.98); }
  }
  dialog:not([open]) { opacity: 0; transform: translateY(6px) scale(0.98); }
  ```
- **Scroll-Driven Animations (zero-JS, compositor-thread):** Wrap in `@supports (animation-timeline: view())` so unsupported browsers render the final crisp state without breaking:
  ```css
  @supports (animation-timeline: view()) {
    .reveal-on-scroll {
      animation: rise linear both;
      animation-timeline: view();
      animation-range: entry 10% cover 32%;
    }
  }
  ```
- **Masked Line Reveals:** Wrap headline lines in `overflow: hidden` clips and animate `transform: translateY(110%)` -> `0%`—far sharper than fading whole blocks.
- **SVG Line Drawing:** Set `pathLength="1"` on `<path>` (normalizes dash math to `0..1`), then animate `stroke-dasharray: 1; stroke-dashoffset: 1 -> 0;`.

## 4. Choreography & Tactile Craft
- **Stagger discipline:** `30ms–55ms` per sibling with a **hard total sequence cap around `350ms–450ms`**. Waiting 1.2s for the 8th card to appear feels broken.
- **Directional continuity:** Menus open *from* their trigger (`transform-origin: top left` / `top right`), tabs slide a shared indicator pill horizontally along the track, buttons compress slightly on press (`:active { transform: scale(0.97); }`).
- **Fail-safe visibility:** Never ship critical above-the-fold content stuck at `opacity: 0` waiting on an IntersectionObserver that might fail or lag. Only animate elements below the fold or triggered via progressive enhancement.

## 5. Accessibility (`prefers-reduced-motion`)
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 120ms !important;
    scroll-behavior: auto !important;
  }
}
```
Replace spatial glides, marquees, bounces, and parallax with short `opacity` crossfades or instant state swaps. Keep essential state feedback (like loading spinners) calm rather than removing feedback completely.
