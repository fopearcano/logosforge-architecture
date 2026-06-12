# Prompt 05 — Build/integrate `logosforge-desktop-pro` over the core

> Run this prompt inside `fopearcano/logosforge-desktop-pro` **only**.
>
> **⛔ Phase gate — do not run early.** This repo is a **future scaffold**
> and the Pro line is entirely future. Run this prompt only when the
> LogosForge roadmap (`fopearcano/logosforge-architecture` →
> `docs/ROADMAP.md`) has explicitly reached **Phase 5**, with
> `logosforge-pro-shared-ui` and `logosforge-ui-contracts` real and usable.
> If the task does not state that Phase 5 has begun, stop and say the work
> is premature.

---

You are working in `fopearcano/logosforge-desktop-pro` — **LogosForge Studio
Desktop**, the Pro Electron desktop app of the LogosForge ecosystem, to be
built over the Python core.

## Ecosystem context

LogosForge has one Python core (`fopearcano/storyplanner` — project logic,
data models, PSYKE logic, assistant logic, import/export, API layer), one
shared TypeScript contracts package (`fopearcano/logosforge-ui-contracts`),
and two product lines. THIS app is in the Pro/Studio line and renders its UI
from `fopearcano/logosforge-pro-shared-ui` (advanced Studio UI, dockable
workspace, advanced PSYKE, graph/mind-map panels, timeline panels, Pro
visual identity) — the same package the future `fopearcano/logosforge-web-pro`
app will use. The Free line (`logosforge-desktop` — the real Electron
alpha — plus the future `logosforge-whiteboard-shared-ui` and
`logosforge-web`) is separate. The architecture/control repo is
`fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. This repo owns **Pro desktop-specific
  behavior only**: Electron wiring, local AI integration, local Whisper
  buffering, native menus, packaging, core process/API lifecycle, and
  platform adapters. Shared UI lives in the shared package; behavior lives
  in the core.
- Dependency direction: this app depends on `logosforge-pro-shared-ui`,
  `logosforge-ui-contracts`, and the `storyplanner` **API** (never core
  internals). The shared UI must never learn about Electron or local
  hardware — those capabilities are injected through the adapter interfaces
  the shared package defines.
- Forbidden: anything from the Free line; copying shared UI source into this
  repo; reimplementing core behavior in the app; redefining contract types
  locally.
- Edit only this repo. Work for other repos goes in a final **Follow-ups**
  list.

## Task

Stand up the Pro desktop app over the core and the shared Pro UI.

1. **Inspect first.** Adapt to anything already in the repo rather than
   overwriting it.
2. **Electron scaffolding** (if not present): main/preload/renderer with a
   secure IPC surface, plus build/packaging scripts consistent with how
   `logosforge-desktop` is built where reasonable.
3. **Core connection.** Implement lifecycle management for the local
   `storyplanner` core: start/connect to its API, health-check it, surface
   errors. All data flows through the API using types from
   `logosforge-ui-contracts`.
4. **Add dependencies** on `logosforge-pro-shared-ui` and
   `logosforge-ui-contracts`, and **mount the shared Studio workspace**
   (dockable workspace entry component), passing platform adapters.
5. **Implement the platform adapters** for desktop: file access, persistence,
   and the AI-related adapters:
   - **Local AI integration** — bridge to local models on the user's
     machine behind the shared package's AI adapter interface.
   - **Local Whisper buffering** — microphone capture and audio buffering
     feeding local Whisper transcription, exposed to the UI only through the
     adapter/events from the contracts.
6. **Native menus** wired to shared-UI actions via commands from the
   contracts.
7. **Verification.** The app builds and launches, reaches the core API,
   renders the Studio workspace, and the adapter seams for local AI/Whisper
   are in place (real model wiring may be stubbed if models are unavailable
   in this environment — say so explicitly).

## Guardrails

- Do not edit, vendor, or patch the shared UI package or the core from here.
- Do not put PSYKE/document/assistant logic in the app — that is
  `storyplanner`'s job, behind the API.
- Do not add Free-line features or dependencies.
- Do not add cloud auth/sync or remote AI services — those belong to
  `logosforge-web-pro`.

## Done when

- The app launches, connects to the `storyplanner` API, and renders the
  shared Studio workspace with desktop adapters.
- Local AI and Whisper buffering exist as working desktop-side
  implementations (or clearly-marked stubs) behind the shared adapter
  interfaces.
- A **Follow-ups** list names: shared-UI needs for `logosforge-pro-shared-ui`,
  contract gaps for `logosforge-ui-contracts`, and API needs for
  `storyplanner`.
