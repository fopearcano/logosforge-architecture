# Prompt 02 — Set up `logosforge-whiteboard-shared-ui`

> Run this prompt inside `fopearcano/logosforge-whiteboard-shared-ui` **only**.
>
> **⛔ Phase gate — do not run early.** This repo is a **future scaffold**
> with no real code: the working Free Whiteboard UI currently lives inside
> `logosforge-desktop` (the Electron alpha). Run this prompt only when the
> LogosForge roadmap (`fopearcano/logosforge-architecture` →
> `docs/ROADMAP.md`) has explicitly reached **Phase 3**, after the Phase 2
> decision chose extraction. If the task does not state that Phase 3 has
> begun, stop and say the work is premature.

---

You are working in `fopearcano/logosforge-whiteboard-shared-ui`, the
**LogosForge Whiteboard Shared UI** package — the shared React UI for the
Free/Whiteboard product line (LogosForge Whiteboard).

## Ecosystem context

LogosForge has one Python core (`fopearcano/storyplanner` — real alpha), a
shared TypeScript contracts package (`fopearcano/logosforge-ui-contracts` —
API types, document models, command/event names; built in this same phase),
and two product lines over them. The Free line will be THIS package plus its
two consumers: `fopearcano/logosforge-desktop` (the existing Electron alpha,
**whose working Whiteboard UI lives in that app until this package is mature
and Phase 4 integration happens**) and `fopearcano/logosforge-web` (future
web app). The Pro line (`logosforge-pro-shared-ui`,
`logosforge-desktop-pro`, `logosforge-web-pro`) is separate, entirely
future, and must stay separate. The architecture/control repo is
`fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. This package owns all UI that **both** Free
  apps render — and nothing else.
- **Platform-neutral**: every component must run unchanged in an Electron
  renderer and in a plain browser. Forbidden: importing Electron-specific
  code or browser/cloud-specific code (no `electron`, no Node built-ins, no
  routing/auth/storage SDKs). Platform behavior is injected by the apps
  through adapter interfaces defined here.
- Allowed ecosystem dependency: `logosforge-ui-contracts` only. Forbidden:
  `Free UI importing Pro UI`.
- Whiteboard is deliberately simple, with its own Free visual identity —
  there is no shared design system with Pro/Studio.
- Edit only this repo. Work for other repos goes in a final **Follow-ups**
  list.

## Task

Set up the Whiteboard shared UI package.

1. **Inspect first.** Adapt to anything already in the repo rather than
   overwriting it.
2. **Package scaffolding.** React + TypeScript library (suggested name
   `@logosforge/whiteboard-shared-ui`), `react`/`react-dom` as **peer**
   dependencies, dependency on the contracts package, strict `tsconfig`,
   build emitting ESM + type declarations.
3. **Source layout** matching what this package owns:
   - `src/shell/` — the Whiteboard shell (top-level layout the apps mount)
   - `src/writing/` — the simple writing UI
   - `src/outline/` — the minimal outline
   - `src/psyke/` — minimal PSYKE access
   - `src/theme/` — the Free visual identity (tokens/styles for Whiteboard)
   - `src/platform/` — **adapter interfaces** the apps must implement
     (e.g., file open/save, persistence, navigation) — interfaces only, no
     implementations
   - `src/index.ts` — public exports
4. **First components.** Minimal but real: a `WhiteboardShell` that composes
   writing + outline + PSYKE access and accepts a platform adapter prop, with
   simple working stubs inside. Type all data with imports from the contracts
   package — never local redefinitions.
5. **Verification.** Package builds cleanly; components render in isolation
   (a tiny dev harness or test is enough).
6. **Docs.** Short README section: what this package owns, the
   platform-neutral rule, how apps inject platform behavior, and a pointer to
   `fopearcano/logosforge-architecture`.

## Guardrails

- No `electron`, no Node built-ins, no IPC, no native dialogs.
- No web routing, auth, cloud storage, or host-specific networking.
- No imports from the Pro line, ever.
- No contract types defined locally — import from the contracts package.
- Keep scope minimal: do not add Studio-grade features to Whiteboard.

## Done when

- The package builds and exports the shell, writing, outline, psyke, theme,
  and platform modules.
- All shared data shapes come from `logosforge-ui-contracts`.
- A **Follow-ups** list names integration work for `logosforge-desktop` /
  `logosforge-web` and any contract gaps found (to be fixed in
  `logosforge-ui-contracts`, not here).
