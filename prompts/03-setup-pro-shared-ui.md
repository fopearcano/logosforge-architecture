# Prompt 03 — Set up `logosforge-pro-shared-ui`

> Run this prompt inside `fopearcano/logosforge-pro-shared-ui` **only**.
>
> **⛔ Phase gate — do not run early.** This repo is a **future scaffold**
> and the Pro line is entirely future — no Pro code exists anywhere. Run
> this prompt only when the LogosForge roadmap
> (`fopearcano/logosforge-architecture` → `docs/ROADMAP.md`) has explicitly
> reached **Phase 5**. If the task does not state that Phase 5 has begun,
> stop and say the work is premature.

---

You are working in `fopearcano/logosforge-pro-shared-ui`, the **LogosForge
Pro Shared UI** package — the shared React UI for the Pro/Studio product line
(LogosForge Studio).

## Ecosystem context

LogosForge has one Python core (`fopearcano/storyplanner`), one shared
TypeScript contracts package (`fopearcano/logosforge-ui-contracts` — API
types, document models, command/event names), and two product lines over
them. The Pro line will be THIS package plus its two consumers:
`fopearcano/logosforge-desktop-pro` (future Pro Electron app, to be built
over the Python core; local AI, local Whisper buffering) and
`fopearcano/logosforge-web-pro` (future Pro web app; future auth/cloud sync,
remote AI services). The Free line (`logosforge-desktop` — the real
Electron alpha — plus the future `logosforge-whiteboard-shared-ui` and
`logosforge-web`) is separate and must stay separate. The
architecture/control repo is `fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. This package owns all UI that **both** Pro
  apps render — and nothing else.
- **Platform-neutral**: every component must run unchanged in an Electron
  renderer and in a plain browser. Forbidden: Electron-specific code and
  browser auth/cloud storage. Platform behavior (local AI, Whisper audio,
  file access, auth, sync) is injected by the apps through adapter interfaces
  defined here.
- Allowed ecosystem dependency: `logosforge-ui-contracts` only — **all**
  shared types, commands, and events come from there. Forbidden:
  `Pro UI importing Free UI`, importing the Python core.
- Studio's visual identity is its own: rich, dockable, cinematic/HUD-like,
  graph-based is welcome. There is no shared design system with Whiteboard.
- Edit only this repo. Work for other repos goes in a final **Follow-ups**
  list.

## Task

Set up the Pro shared UI package.

1. **Inspect first.** Adapt to anything already in the repo rather than
   overwriting it.
2. **Package scaffolding.** React + TypeScript library (suggested name
   `@logosforge/pro-shared-ui`), `react`/`react-dom` as **peer**
   dependencies, dependency on the contracts package, strict `tsconfig`,
   build emitting ESM + type declarations.
3. **Source layout** matching what this package owns:
   - `src/workspace/` — the dockable Studio workspace (panel docking,
     layout persistence model)
   - `src/psyke/` — advanced PSYKE UI
   - `src/graph/` — graph/mind-map panels
   - `src/timeline/` — timeline panels
   - `src/theme/` — the Pro visual identity (Studio tokens/styles)
   - `src/platform/` — **adapter interfaces** the apps must implement
     (e.g., file access, AI services, audio/transcription, persistence) —
     interfaces only, no implementations
   - `src/index.ts` — public exports
4. **First components.** Minimal but real: a `StudioWorkspace` that hosts
   dockable panels and accepts a platform adapter prop, plus placeholder
   panels for PSYKE, graph, and timeline wired into the docking system. Type
   all data with imports from the contracts package — never local
   redefinitions.
5. **Verification.** Package builds cleanly; the workspace renders with
   placeholder panels in isolation (a tiny dev harness or test is enough).
6. **Docs.** Short README section: what this package owns, the
   platform-neutral rule, how apps inject platform behavior (including local
   vs remote AI), and a pointer to `fopearcano/logosforge-architecture`.

## Guardrails

- No `electron`, no Node built-ins, no IPC, no native dialogs.
- No auth flows, cloud storage, or sync SDKs.
- No imports from the Free line, ever.
- No core behavior in components — the UI renders what the core decides.
- No contract types defined locally — import from the contracts package.

## Done when

- The package builds and exports workspace, psyke, graph, timeline, theme,
  and platform modules.
- All shared data shapes come from `logosforge-ui-contracts`.
- A **Follow-ups** list names integration work for `logosforge-desktop-pro` /
  `logosforge-web-pro` and any contract gaps found (to be fixed in
  `logosforge-ui-contracts`, not here).
