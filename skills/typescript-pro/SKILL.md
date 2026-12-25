---
name: typescript-pro
description: Master TypeScript strictness, architecture, best practices, and advanced type-level programming (discriminated unions, branded types, generics, conditional/mapped/template-literal types, narrowing, schema inference). Use when authoring or reviewing .ts/.tsx files or designing shared types.
paths: ["**/*.ts", "**/*.tsx"]
---

# TypeScript Pro: Best Practices & Advanced Types

Consolidated from `typescript-best-practices`, `typescript-pro`, and `typescript-advanced-types`. Pairs with `important-principles` (Type System & Boundary Discipline).

## 1. Core Safety Rules
| Rule | Guideline |
| :--- | :--- |
| **Discriminated unions** | Model variants with a `kind` literal discriminant so illegal states can't be represented. No optional-field bags. |
| **Branded types** | Brand primitives (`& { readonly __brand: "X" }`) so IDs/units can't be mixed. Create via verifying type guard (`input is AgentId`), never `as`. |
| **Constructive modeling** | Shape types so invalid values can't be built: `[T, ...T[]]` (non-empty), `start + duration` (range). Keep plain `T[]` while operations stay total. |
| **`unknown` over `any`** | All external data enters as `unknown` and stops at a boundary parse returning a named domain type. |
| **Schemas before guards** | Use the repo's runtime schema library (e.g., Zod `z.infer`) before hand-writing property-by-property guards. |
| **No `as` casts** | Cast only after validation. Prefer `satisfies` (validates without widening literal types). |
| **Narrowing hierarchy** | Discriminant `switch` > `in` > `typeof`/`instanceof` > honest `isX`/`hasX` guard > `as`. |
| **Exhaustiveness** | Put `const _exhaustive: never = x;` in `default` arms so new variants fail compile time. |
| **Schema-derived types** | Reach for `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` before declaring parallel interfaces. |
| **Object args** | Pass options objects for self-documenting call sites (skip on hot per-frame/parser loops). |
| **Real tests & logs** | Test real primitives with leak/disposable checks; mock only what can't run locally. Use structured logging—no `console.log` in shipped code. |

## 2. Advanced Type-Level & Project Engineering
- **Type-level tools:** Constrained generics, conditional types (`T extends U ? X : Y`, `infer`), mapped types (key remapping with `as`), and template literal types for routes, events, and config keys.
- **Compiler hygiene:** Run `strict: true` (plus `noUncheckedIndexedAccess` / `exactOptionalPropertyTypes` where feasible), incremental compilation / project references for fast builds, and clean ESM `.d.ts` exports.
- **Error handling & docs:** Model expected failures explicitly (Result/discriminated unions or typed errors); write concise TSDoc on public library surfaces.
- **Type testing:** Assert type contracts in Vitest/Jest (`expectTypeOf` / compile-time checks) alongside runtime tests.

## Bundled References (Preserved Intact)
- `references/patterns.md` — practical TypeScript best-practice patterns (from `typescript-best-practices`).
- `resources/implementation-playbook.md` — deep generic, conditional, mapped, and template-literal recipes (from `typescript-advanced-types`).
