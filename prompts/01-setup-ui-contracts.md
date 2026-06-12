# Prompt 01 — Set up `logosforge-ui-contracts`

> Run this prompt inside `fopearcano/logosforge-ui-contracts` **only**.
>
> **⛔ Phase gate — do not run early.** This repo is a **future scaffold**
> with no real code. Run this prompt only when the LogosForge roadmap
> (`fopearcano/logosforge-architecture` → `docs/ROADMAP.md`) has explicitly
> reached **Phase 3**, after the Phase 2 decision chose extracting a shared
> UI. If the task does not state that Phase 3 has begun, stop and say the
> work is premature.

---

You are working in `fopearcano/logosforge-ui-contracts`, the **LogosForge
Shared Contracts** package — part of the LogosForge multi-repo ecosystem.

## Ecosystem context

LogosForge has one Python core (`fopearcano/storyplanner` — **real alpha**:
project logic, data models, PSYKE logic, assistant logic, import/export,
API/backend logic), one real app (`fopearcano/logosforge-desktop` — the
Free Whiteboard Electron alpha, **real alpha**, which owns its own working
UI today), THIS contracts package as the future shared language, and further
future repos: two platform-neutral shared React UI packages
(`logosforge-whiteboard-shared-ui` for the Free/Whiteboard line,
`logosforge-pro-shared-ui` for the Pro/Studio line) and three more apps
(`logosforge-web` — Free; `logosforge-desktop-pro`, `logosforge-web-pro` —
Pro). The architecture/control repo is
`fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. A change belongs to the lowest shared layer
  that needs it.
- Today only `storyplanner` (Python core + app) and `logosforge-desktop`
  (Free Whiteboard Electron alpha, which owns its own working UI) contain
  real code; the other product repos are future scaffolds.
- This package will be consumed by **every** frontend: the shared UI
  packages and all apps, as they become real. It mirrors the `storyplanner`
  API; it never leads it.
- Dependency direction: `shared UI -> contracts`, `app -> contracts`.
  Forbidden: `contracts importing app code` — this package imports nothing
  from the ecosystem and has **zero runtime dependencies**.
- Types and declarative constants only. No UI, no Python, no network clients,
  no business logic.
- Edit only this repo. Work for other repos goes in a final **Follow-ups**
  list.

## Task

Set up the contracts package so it can be consumed by all LogosForge
frontends.

1. **Inspect first.** Look at what already exists in this repo and adapt —
   extend rather than overwrite anything already in use.
2. **Package scaffolding.** TypeScript package (suggested name
   `@logosforge/ui-contracts`), strict `tsconfig`, a build that emits ESM
   plus `.d.ts` type declarations, and a clean `exports` map in
   `package.json`. Zero runtime dependencies — dev tooling only.
3. **Source layout.** Create modules that match the contract domains:
   - `src/api/` — request/response types for the `storyplanner` API
   - `src/documents/` — project/document models
   - `src/psyke/` — scene/outline/PSYKE types
   - `src/commands/` — command names (as const objects/union types) and their
     payload types
   - `src/events/` — event names (same pattern) and their payload types
   - `src/index.ts` — the public surface, re-exporting all of the above
4. **Honest placeholders.** Where the real `storyplanner` API surface is not
   yet known, create minimal, clearly-marked placeholder types with `TODO`
   comments naming what must be confirmed against the core — do **not**
   invent detailed shapes the core does not implement.
5. **Verification.** The package must build cleanly (`tsc`/build script) and
   a consumer-style import of every module from the package root must
   type-check.
6. **Docs.** Short README section: what this package is, the rule that it
   mirrors the core, how to consume it, and a pointer to
   `fopearcano/logosforge-architecture`.

## Guardrails

- No React, no components, no hooks, no styling.
- No runtime dependencies in `package.json`.
- No fetch/HTTP clients — consumers implement transport themselves.
- No Free-only or Pro-only visual concepts; this package serves both lines
  neutrally.
- Do not edit any other repo or invent contracts ahead of the core.

## Done when

- The package builds and exports typed modules for api, documents, psyke,
  commands, and events.
- A consumer can `import` from the package root and get full types.
- A **Follow-ups** list names anything that must be confirmed or changed in
  `storyplanner` (API surface questions) and notes that the shared UI
  packages can now depend on this package.
