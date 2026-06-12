# Prompt 07 — Set up `logosforge-web-pro` (Studio Web)

> Run this prompt inside `fopearcano/logosforge-web-pro` **only**.
>
> **⛔ Phase gate — do not run early.** This repo is a **future scaffold**
> and the Pro line ships desktop-first. Run this prompt only when the
> LogosForge roadmap (`fopearcano/logosforge-architecture` →
> `docs/ROADMAP.md`) has explicitly reached **Phase 6**, with
> `logosforge-pro-shared-ui` and `logosforge-ui-contracts` real and mature.
> If the task does not state that Phase 6 has begun, stop and say the work
> is premature.

---

You are working in `fopearcano/logosforge-web-pro` — **LogosForge Studio
Web**, the future Pro web app in the LogosForge ecosystem.

## Ecosystem context

LogosForge has one Python core (`fopearcano/storyplanner`), one shared
TypeScript contracts package (`fopearcano/logosforge-ui-contracts`), and two
product lines. THIS app is in the Pro/Studio line and renders its UI from
`fopearcano/logosforge-pro-shared-ui` (advanced Studio UI, dockable
workspace, advanced PSYKE, graph/mind-map panels, timeline panels, Pro
visual identity) — the same package `fopearcano/logosforge-desktop-pro`
uses. The Free line (`logosforge-whiteboard-shared-ui`, `logosforge-desktop`,
`logosforge-web`) is separate. The architecture/control repo is
`fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. This repo owns **Pro web-specific behavior
  only**: the browser app shell, web routing, future auth/cloud sync, remote
  AI services integration, web deployment, and browser platform adapters.
  Shared UI lives in the shared package; behavior lives in the core.
- Dependency direction: this app depends on `logosforge-pro-shared-ui`,
  `logosforge-ui-contracts`, and the `storyplanner` API. Forbidden: anything
  Electron/Node-specific (local AI and Whisper buffering belong to
  `logosforge-desktop-pro`), anything from the Free line, copying shared UI
  source into this repo, redefining contract types locally.
- Edit only this repo. Work for other repos goes in a final **Follow-ups**
  list.

## Task

Scaffold the Pro web app around the shared Studio UI.

1. **Inspect first.** Adapt to anything already in the repo rather than
   overwriting it.
2. **App scaffolding.** A modern React + TypeScript web app (Vite or
   equivalent — match anything already chosen in this repo), strict
   `tsconfig`, dev/build scripts.
3. **Add dependencies** on `logosforge-pro-shared-ui` and
   `logosforge-ui-contracts`.
4. **Web routing.** Minimal routes that mount the shared `StudioWorkspace`
   (or equivalent entry component).
5. **Implement the browser platform adapters** for the shared package's
   adapter interfaces: browser-appropriate persistence, navigation, a typed
   client for the `storyplanner` API using the contracts, and the AI adapter
   backed by **remote AI services** (this is the web counterpart of the
   desktop app's local AI).
6. **Future seams, not features.** Auth and cloud sync are late-stage
   concerns that arrive with or after this phase: leave clearly-marked
   seams/stubs (interfaces with no-op implementations) unless the task
   explicitly asks for them. The remote-AI adapter may also start as a
   clearly-marked stub if no service endpoint exists yet.
7. **Verification.** The app builds and runs in the browser, rendering the
   shared Studio workspace through the adapters.

## Guardrails

- No `electron`, no Node-only APIs, no local-hardware assumptions (no local
  Whisper — that is desktop-pro territory).
- No Free-line features or dependencies.
- No shared UI components implemented locally — generic Pro UI is a
  follow-up for `logosforge-pro-shared-ui`.
- No core behavior in the app — consume the `storyplanner` API.
- Do not build auth/cloud sync now.

## Done when

- The web app runs and renders the shared Studio workspace with browser
  adapters, with a remote-AI adapter seam in place.
- No shared-UI source is duplicated in this repo.
- A **Follow-ups** list names: shared-UI needs, contract gaps, core/API
  needs, and the deferred auth/cloud-sync/remote-AI work.
