# Prompt 01 — Set up `logosforge-ui-contracts`

> Run this prompt inside `fopearcano/logosforge-ui-contracts` **only**.

---

You are working in `fopearcano/logosforge-ui-contracts`, the **LogosForge
Shared Contracts** package — part of the LogosForge multi-repo ecosystem.

## Ecosystem context

LogosForge has one Python core (`fopearcano/storyplanner` — project logic,
data models, PSYKE logic, assistant logic, import/export, API layer), THIS
contracts package as the shared language, two platform-neutral shared React
UI packages (`logosforge-whiteboard-shared-ui` for the Free/Whiteboard line,
`logosforge-pro-shared-ui` for the Pro/Studio line), and four apps
(`logosforge-desktop`, `logosforge-web` — Free; `logosforge-desktop-pro`,
`logosforge-web-pro` — Pro). The architecture/control repo is
`fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. A change belongs to the lowest shared layer
  that needs it.
- This package is consumed by **every** frontend: both shared UI packages and
  all four apps. It mirrors the `storyplanner` API; it never leads it.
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
