---
name: frontend-visual-qa
description: Mandatory visual and runtime verification gate after generating or editing HTML/CSS, responsive layouts, Web Components, slide decks, CSS 3D/motion, or Three.js scenes.
---

# Frontend Visual & Runtime QA Gate

Run these checks in a real headless browser (e.g., Playwright) before declaring visual work complete:

1. **Runtime Cleanliness:** Assert **0** uncaught console errors, **0** failed network/font requests, and **0** WebGL shader compile/link errors.
2. **Responsive, Container & Overflow Sweep (`css-responsive-layout` / Web UI):**
   - Capture screenshots at `1440×900`, `768×1024`, and `375×812`. Assert `document.documentElement.scrollWidth <= window.innerWidth` at every viewport (no `100vw` scrollbar overflow).
   - Verify sticky headers/sidebars still stick (no accidental `overflow: hidden` ancestor) and background images keep >= 4.5:1 text contrast with `object-fit`/`scrim`.
   - For printable documents/reports, emulate `media: 'print'` and inspect page breaks (`break-inside: avoid`, zero truncated scroll shells).
3. **Web Components Audit (`web-components`):**
   - Confirm custom elements upgrade cleanly (`customElements.get(tag)` defined, no FOUC).
   - Verify `:host` layout doesn't collapse to `inline`, slotted content renders properly, and focus/keyboard interaction crosses shadow boundaries as intended.
4. **Slide Deck Audit (`html-slides`):**
   - Wait for `await document.fonts.ready`.
   - Step through every slide (and final fragment state), verifying zero clipped headlines (`scrollHeight <= clientHeight` inside `.slide`), consistent safe margins, and legible contrast.
   - Emulate `media: 'print'` and inspect PDF output to confirm one slide per page with zero faint/unrevealed elements.
5. **3D CSS Integrity (`css-3d`):**
   - Query every `.preserve-3d` / intermediate 3D wrapper and assert `getComputedStyle(el).transformStyle === 'preserve-3d'` (catches silent flattening from `overflow`/`opacity`/`filter`).
   - Verify static outer hover wrapper and reduced-motion media emulation.
6. **WebGL Health (`threejs-webgl`):**
   - Confirm canvas non-blank (sample rendered frame), subject cleanly framed within viewport (not clipped or tiny), and zero console errors on resize + unmount/remount cycle.
7. **Design Critique Pass (Inspect Screenshots):** Look directly at the rendered images and fix the top 2 visual flaws (spacing imbalance, weak focal hierarchy, low contrast, cramped code blocks, flat lighting) before returning to the user.
