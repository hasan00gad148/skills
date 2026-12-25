---
name: web-components
description: Build native, encapsulated, accessible Web Components with Custom Elements, Shadow DOM, Declarative Shadow DOM, templates/slots, constructable stylesheets, CSS parts/tokens, and Form-Associated ElementInternals. Use for reusable browser-native UI components, design-system primitives, and framework-agnostic widgets (not full-canvas slide decks).
---

# Web Components: Custom Elements & Shadow DOM

## 1. Preflight & Registration Hygiene
1. Inspect existing custom element prefixes and build tooling (vanilla JS/TS, Lit, Vite). Match repo conventions—do not introduce Lit or a wrapper library unasked.
2. Every custom element tag name **must** contain a hyphen (`my-card`, never `card`).
3. Guard registration for HMR / double-import safety:
   ```js
   if (!customElements.get('ui-card')) {
     customElements.define('ui-card', UiCard);
   }
   ```
4. Prevent FOUC before upgrade by hiding undefined elements that render critical layout: `ui-card:not(:defined) { visibility: hidden; }` (or ship Declarative Shadow DOM for instant SSR paint).

## 2. Shadow DOM vs. Light DOM vs. Declarative Shadow DOM
- **Shadow DOM (`attachShadow({ mode: 'open' })`):** Default for reusable design-system widgets, embeds, and isolated styles/markup. Use `'open'` unless a hard security boundary requires `'closed'`.
- **Light DOM (no shadow root):** Prefer for progressive enhancement wrappers, layout primitives, or form controls that must inherit page-wide utility CSS (e.g., Tailwind) and native label/form associations with zero boundary friction.
- **Declarative Shadow DOM (SSR / HTML-first):** Zero-JS initial paint with no layout shift:
  ```html
  <ui-badge>
    <template shadowrootmode="open">
      <style>:host { display: inline-flex; }</style>
      <slot></slot>
    </template>
    New
  </ui-badge>
  ```
  In `connectedCallback()`, check `if (!this.shadowRoot)` before calling `attachShadow()` so SSR markup is adopted instead of overwritten.

## 3. Styling Across the Shadow Boundary
- **Always style `:host` explicitly** (custom elements default to `display: inline`!):
  ```css
  :host { display: block; box-sizing: border-box; contain: content; }
  :host([hidden]) { display: none; }
  :host([disabled]) { opacity: 0.55; pointer-events: none; }
  ```
  Wrap `:host` display/layout defaults in low specificity (`:host { ... }`) so consumer classes (`display: none`, `flex`, `grid`) can override them cleanly.
- **Share CSS across instances with Constructable Stylesheets** (zero duplicate `<style>` parsing):
  ```js
  const sheet = new CSSStyleSheet();
  sheet.replaceSync(`:host { display: block; }`);
  // Inside constructor after attachShadow:
  this.shadowRoot.adoptedStyleSheets = [sheet];
  ```
- **Public styling contract (expose intentionally):**
  1. **CSS Custom Properties** (inherit through Shadow DOM automatically) for tokens: `color: var(--ui-card-ink, var(--ink, CanvasText));`.
  2. **`part="header"` / `exportparts="icon: card-icon"`** so consumers can style internal primitives via `ui-card::part(header)` without breaking encapsulation.
  3. **`::slotted(selector)`** matches *only* top-level assigned light DOM nodes (never nested descendants) and cannot override consumer-authored styles outside `!important`.
- **`@host-context()` caution:** Avoid relying on `:host-context()` (weak cross-browser support, notably Safari). Drive theme/density via CSS custom properties or reflected attributes (`[theme="dark"]`).

## 4. Templates & Slot Composition
- Create `<template>` **once at module scope** and clone with `template.content.cloneNode(true)`—never re-parse `innerHTML` per instance.
- Use named `<slot name="media">` + default `<slot>` with sensible fallback content.
- Listen to `slotchange` to react when light DOM children change, and read actual rendered nodes via `slot.assignedElements({ flatten: true })` (handles nested forwarded slots).

## 5. Lifecycle, State & Memory Safety
- **`constructor()`:** Call `super()`, attach shadow root, clone template, initialize state/bindings. **Never** read attributes, inspect child nodes, or perform network/DOM mutations here.
- **`connectedCallback()` / `disconnectedCallback()` symmetry:**
  - Attach external listeners (window/document/resize/slot) using a fresh `this.#abort = new AbortController()` and pass `{ signal: this.#abort.signal }`.
  - In `disconnectedCallback()`, call `this.#abort?.abort()` and disconnect any `ResizeObserver` / `MutationObserver`. Components can be moved/reconnected—always re-arm listeners cleanly.
- **Observed attributes & property reflection:**
  - Keep `static observedAttributes = ['open', 'disabled', 'variant'];` minimal.
  - Handle the **upgrade property trap**: if a caller sets `el.value = 'x'` *before* `customElements.define()`, delete the own property and re-assign via the prototype setter in `connectedCallback()`.
  - Avoid infinite attribute <-> property loops by guarding `if (this.getAttribute(name) === next) return;`.

## 6. Events, Forms & Accessibility
- **Events:** Dispatch native `CustomEvent('ui-change', { detail, bubbles: true, composed: true })` only when the event should cross shadow boundaries; keep internal events `composed: false`.
- **Focus management:** Use `attachShadow({ mode: 'open', delegatesFocus: true })` for single-control inputs/buttons so clicking the host or calling `el.focus()` focuses the inner control and activates `:host(:focus)`.
- **Form-Associated Custom Elements:** Declare `static formAssociated = true;` and call `this.#internals = this.attachInternals();` to participate natively in `<form>`, validation, `FormData`, reset, and disabled state (`setFormValue()`, `setValidity()`, `formResetCallback()`, `formDisabledCallback()`).
- **ARIA across boundaries:** ID references (`for=`, `aria-labelledby=`, `aria-controls=`) **do not cross shadow boundaries**. Keep triggering controls and referenced targets inside the same root (shadow or light), or reflect label text into an internal `aria-label` / hidden label.
- Support native keyboard interaction (`Enter`/`Space` on buttons, `Escape` to close popovers/dialogs, Arrow keys for roving `tabindex` in tabs/menus).
