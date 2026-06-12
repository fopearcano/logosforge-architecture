# Prompt 06 — Set up `logosforge-web` (Whiteboard Web)

> Run this prompt inside `fopearcano/logosforge-web` **only**.
>
> **⛔ Phase gate — do not run early.** This repo is a **future scaffold**.
> Run this prompt only when the LogosForge roadmap
> (`fopearcano/logosforge-architecture` → `docs/ROADMAP.md`) has explicitly
> reached **Phase 6**, with `logosforge-whiteboard-shared-ui` and
> `logosforge-ui-contracts` real and mature. If the task does not state that
> Phase 6 has begun, stop and say the work is premature.

---

You are working in `fopearcano/logosforge-web` — **LogosForge Whiteboard
Web**, the future Free web app in the LogosForge ecosystem.

## Ecosystem context

LogosForge has one Python core (`fopearcano/storyplanner`), one shared
TypeScript contracts package (`fopearcano/logosforge-ui-contracts`), and two
product lines. THIS app is in the Free/Whiteboard line and renders its UI
from `fopearcano/logosforge-whiteboard-shared-ui` (simple writing UI,
Whiteboard shell, minimal outline, minimal PSYKE access, Free visual
identity) — the same package `fopearcano/logosforge-desktop` uses. The Pro
line (`logosforge-pro-shared-ui`, `logosforge-desktop-pro`,
`logosforge-web-pro`) is separate. The architecture/control repo is
`fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. This repo owns **Free web-specific behavior
  only**: the browser app shell, web routing, future auth/cloud storage for
  the Free line, web deployment, and browser platform adapters. Shared UI
  lives in the shared package — this app consumes it, never forks it.
- Dependency direction: this app depends on
  `logosforge-whiteboard-shared-ui`, `logosforge-ui-contracts`, and the
  `storyplanner` API. Forbidden: anything Electron/Node-specific, anything
  from the Pro line, copying shared UI source into this repo, redefining
  contract types locally.
- Edit only this repo. Work for other repos goes in a final **Follow-ups**
  list.

## Task

Scaffold the Free web app around the shared Whiteboard UI.

1. **Inspect first.** Adapt to anything already in the repo rather than
   overwriting it.
2. **App scaffolding.** A modern React + TypeScript web app (Vite or
   equivalent — match anything already chosen in this repo), strict
   `tsconfig`, dev/build scripts.
3. **Add dependencies** on `logosforge-whiteboard-shared-ui` and
   `logosforge-ui-contracts`.
4. **Web routing.** Minimal routes (e.g., home/project view) that mount the
   shared `WhiteboardShell` (or equivalent entry component).
5. **Implement the browser platform adapters** for the shared package's
   adapter interfaces: browser-appropriate persistence (e.g.,
   download/upload or local storage for now), navigation, and a typed client
   for the `storyplanner` API using the contracts.
6. **Future seams, not features.** Auth and cloud storage are late-stage
   concerns that arrive with or after this phase: leave clearly-marked
   seams/stubs (e.g., an interface with a no-op implementation), not real
   implementations, unless the task explicitly asks for them.
7. **Verification.** The app builds and runs in the browser, rendering the
   shared Whiteboard shell through the adapters.

## Guardrails

- No `electron`, no Node-only APIs, no desktop assumptions.
- No Pro-line features or dependencies.
- No shared UI components implemented locally — if a needed component is
  generic to the Free line, it's a follow-up for
  `logosforge-whiteboard-shared-ui`.
- No core behavior in the app — consume the `storyplanner` API.
- Do not build auth/cloud storage now.

## Done when

- The web app runs and renders the shared Whiteboard shell with browser
  adapters.
- No shared-UI source is duplicated in this repo.
- A **Follow-ups** list names: shared-UI needs, contract gaps, core/API
  needs, and the deferred auth/cloud-storage work.
