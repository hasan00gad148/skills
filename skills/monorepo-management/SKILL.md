---
name: monorepo-management
description: Design and operate monorepos using Turborepo, Nx, pnpm workspaces, Bazel, or Lerna. Covers workspace structure, dependency boundaries, local/remote build caching, affected CI pipelines, shared packages, and versioning/publishing.
---

# Monorepo Management & Architecture

Consolidated from `monorepo-management` and `monorepo-architect`.

## 1. Workflow
1. Assess repo size, language mix, and team topology before choosing tooling:
   - **JS/TS focused:** `pnpm workspaces` + **Turborepo** (minimal config, fast caching) or **Nx** (rich generators, dependency graph constraints, affected CI).
   - **Polyglot / massive scale:** **Bazel** (hermetic builds, strict action graph).
2. Define clear **workspace layout** (`apps/` vs. `packages/` / `libs/`) with strict naming conventions and focused, cohesive shared libraries.
3. Configure **task pipelines** (topological build dependencies) and enable **local + remote caching** early so CI never rebuilds unchanged packages.
4. Wire **affected/changed detection** in CI to test, lint, and build only impacted projects.
5. Enforce **dependency boundaries** with project tags/ESLint module-boundary rules so apps don't reach into private internals or create cycles.
6. Set up **CODEOWNERS**, automated dependency updates, and package versioning/publishing (Changesets / semantic release).

## 2. Best Practices
- Share tooling configs (`tsconfig`, ESLint, formatter, test runner) from internal config packages.
- Keep shared packages small—avoid a giant dumping-ground `utils` package that invalidates the entire cache on every edit.
- Document the dependency graph and onboarding workflow.

## Resources
- Open `resources/implementation-playbook.md` for detailed Turborepo, Nx, and pnpm workspace patterns and examples.
