---
name: css-3d
description: Build true 3D CSS geometry, perspective stages, interactive tilt cards, isometric planes, 3D carousels/prisms, and layered parallax with realistic lighting illusions and zero flattening bugs.
---

# 3D CSS Architecture & Geometry

## 1. Coordinate System & Perspective Rules
- CSS 3D uses a **right-handed system** where `+X` goes right, `+Y` goes **down**, and `+Z` comes **toward the viewer**.
- **Shared vanishing point (default for scenes, carousels, cubes):** Put `perspective: 900px–1400px` and `perspective-origin: 50% 50%` on the **parent stage**. Lower values (`500px`) create dramatic wide-angle distortion; higher values (`1600px+`) flatten toward isometric.
- **Independent vanishing points (cards in a grid):** Put `transform: perspective(1000px) rotateX(...) rotateY(...)` directly on each card so grid items at screen edges do not warp awkwardly.
- **Transform order is non-commutative** (evaluated right-to-left mathematically, applied conceptually in written order on local axes):
  - `rotateY(60deg) translateZ(200px)` -> rotates facing angle first, then pushes outward along the *new* forward axis (orbit/cylinder).
  - `translateZ(200px) rotateY(60deg)` -> moves toward camera first, then spins around its own center.
- Every intermediate DOM wrapper between the `perspective` stage and 3D children **must** declare `transform-style: preserve-3d`.

## 2. Exact 3D Geometry Formulas
- **N-Panel 3D Carousel / Prism:** Given `N` panels of width `W`, place panel `i` at angle `theta = i * (360 / N) deg` and push outward by the apothem `r`:
  ```js
  const apothem = (panelWidth / 2) / Math.tan(Math.PI / count);
  // Add +12..24px to apothem for clean breathing gaps between panels
  panel.style.transform = `rotateY(${i * (360 / count)}deg) translateZ(${apothem + gap}px)`;
  ```
- **3D Cube / Box (`W × H × D`):** Center all 6 faces (`position: absolute; inset: 0; margin: auto;`), then translate each face along its outward normal by half the matching dimension (`front: translateZ(D/2)`, `back: rotateY(180deg) translateZ(D/2)`, `right: rotateY(90deg) translateZ(W/2)`, `left: rotateY(-90deg) translateZ(W/2)`, `top: rotateX(90deg) translateZ(H/2)`, `bottom: rotateX(-90deg) translateZ(H/2)`).
- **Isometric / Axonometric Planes:** Use a classic projection (`transform: rotateX(55deg) rotateZ(-45deg)`), then lift floating layers cleanly with `translateZ(24px)`, `translateZ(48px)` and offset shadows beneath.
- **Parallax Depth Scale Compensation:** Translating a background layer by `tz` inside `perspective: P` shrinks it visually. Restore exact 1:1 visual scale using:
  ```css
  /* For perspective: P (e.g. 1000px) and translateZ: tz (e.g. -200px) */
  /* scale = (P - tz) / P = 1 - (tz / P) -> 1.2 */
  transform: translateZ(-200px) scale(1.2);
  ```

## 3. Lighting & Physical Depth Illusions
Pure CSS 3D has no built-in light engine—depth looks flat unless you fake light response:
- Drive pointer-tracked tilt via CSS custom properties (`--rx`, `--ry`, `--mx`, `--my`) updated inside a **single `requestAnimationFrame` callback** (clamped to `±10deg–16deg`). Never mutate layout inside raw `pointermove`.
- Add a **moving specular sheen** overlay inside the leaf face:
  ```css
  .card-sheen {
    position: absolute; inset: 0; pointer-events: none;
    background: radial-gradient(
      circle at var(--mx, 50%) var(--my, 50%),
      oklch(100% 0 0 / 0.22) 0%,
      transparent 55%
    );
    mix-blend-mode: soft-light;
  }
  ```
- Shift the cast shadow opposite the tilt direction (`translate3d(calc(var(--ry) * -1.2px), calc(var(--rx) * 1.2px), -20px)`) and lift foreground badges/text off the card surface with `translateZ(24px–40px)`.

## 4. Complete `preserve-3d` Flattening Trap Audit
Any of the following CSS properties placed on a `transform-style: preserve-3d` container **silently forces its used value to `flat`**, collapsing all nested 3D children into 2D:
- `overflow` anything other than `visible` (`hidden`, `clip`, `auto`, `scroll`)
- `opacity` strictly less than `1`
- `filter` or `backdrop-filter` other than `none`
- `clip-path` or `mask` / `mask-image` other than `none`
- `mix-blend-mode` other than `normal`
- `isolation: isolate` or `contain: paint` / `contain: strict` / `contain: content`

**Rule:** Put `overflow: hidden`, `border-radius`, `opacity`, `backdrop-filter`, and `mix-blend-mode` strictly on the **innermost leaf faces** (below `preserve-3d`) or on the **outermost scene viewport** (above `perspective`), never on intermediate `preserve-3d` wrappers.

## 5. Browser Quirks & Flicker Prevention
- **Hover-edge jitter:** Never attach `:hover` directly to the rotated element—tilting moves the edge out from under the cursor and causes rapid flicker. Attach `:hover` / `pointermove` to a **static, untransformed `.scene` wrapper** and transform the child `.object`.
- **Safari / WebKit Quirks:**
  - Always declare both `-webkit-backface-visibility: hidden;` and `backface-visibility: hidden;` on card faces.
  - Give coplanar stacked layers distinct `translateZ()` separations (`1px–2px`)—Safari ignores `z-index` when planes intersect in 3D space and renders harsh z-fighting flicker without Z separation.
  - Avoid combining `overflow: hidden` + `border-radius` on a parent of a 3D plane; round each face directly.
- **Reduced Motion:** Disable pointer tilt and continuous 3D rotation under `prefers-reduced-motion: reduce`; keep flips as clean opacity/state crossfades.
