# Prompt 04 — Integrate `logosforge-desktop` with the Whiteboard shared UI

> Run this prompt inside `fopearcano/logosforge-desktop` **only**.
>
> **⛔ Phase gate — do not run early. This is the most dangerous prompt to
> run prematurely.** Today `logosforge-desktop` is the working Free
> Whiteboard Electron alpha and **owns its own UI**; integrating or
> refactoring it toward a shared package before that package is real and
> mature would break a working app for nothing. Run this prompt only when
> the LogosForge roadmap (`fopearcano/logosforge-architecture` →
> `docs/ROADMAP.md`) has explicitly reached **Phase 4** — meaning
> `logosforge-whiteboard-shared-ui` exists, is built, and is mature. If the
> task does not state that Phase 4 has begun, stop and say the work is
> premature.

---

You are working in `fopearcano/logosforge-desktop` — **LogosForge Whiteboard
Desktop**, the existing Free Electron desktop app in the LogosForge
ecosystem.

## Ecosystem context

LogosForge has one Python core (`fopearcano/storyplanner` — real alpha), a
shared TypeScript contracts package (`fopearcano/logosforge-ui-contracts`),
and two product lines. THIS app is the Free Whiteboard Electron alpha. Up to
this phase it has owned its own working UI; this prompt is the Phase 4
integration that moves it onto
`fopearcano/logosforge-whiteboard-shared-ui` (simple writing UI, Whiteboard
shell, minimal outline, minimal PSYKE access, Free visual identity) — the
same package the future `fopearcano/logosforge-web` app will use. The Pro line (`logosforge-pro-shared-ui`, `logosforge-desktop-pro`,
`logosforge-web-pro`) is separate. The architecture/control repo is
`fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. This repo owns **Free desktop-specific
  behavior only**: Electron wiring, local file behavior, native menus,
  packaging, and platform adapters. Shared UI lives in the shared package —
  this app consumes it, never forks or duplicates it.
- Dependency direction: this app depends on
  `logosforge-whiteboard-shared-ui`, `logosforge-ui-contracts`, and the
  `storyplanner` API. The shared UI must never learn about Electron — all
  Electron capability is injected through the adapter interfaces the shared
  package defines.
- Forbidden: anything from the Pro line; copying shared UI source into this
  repo; redefining contract types locally.
- Edit only this repo. Work for other repos goes in a final **Follow-ups**
  list.

## Task

Connect this app to the shared Whiteboard UI.

1. **Inspect first.** Map the current app structure: where the renderer UI
   is mounted, how files are opened/saved, where menus are defined. Plan an
   **incremental** integration — do not big-bang rewrite a working app.
2. **Add dependencies** on `logosforge-whiteboard-shared-ui` and
   `logosforge-ui-contracts` (linked/local packages or published versions —
   match how this repo already consumes packages).
3. **Implement the platform adapters.** Implement the adapter interfaces the
   shared package exposes (file open/save, persistence, navigation) using
   this app's Electron capabilities (dialogs, fs via main process, IPC).
   Keep all Electron code on this side of the boundary.
4. **Mount the shared shell.** Render the shared `WhiteboardShell` (or
   equivalent entry component) in the renderer, passing the adapters.
   Migrate existing local UI to the shared components incrementally; local
   UI that both Free apps will need should be **flagged for migration to the
   shared package**, not kept here long-term.
5. **Keep desktop-only features local.** Native menus, window management,
   file associations, packaging stay in this repo, wired to shared UI
   actions via the adapters/commands from the contracts.
6. **Verification.** The app builds and launches, renders the shared shell,
   and can open/save through the adapters.

## Guardrails

- Do not edit, vendor, or patch the shared UI package from here — if a
  shared component needs a change, record it as a follow-up for
  `logosforge-whiteboard-shared-ui`.
- Do not import `electron` (or Node) inside anything destined for the shared
  package.
- Do not add Pro features or dependencies.
- Do not reimplement core behavior locally — consume the `storyplanner` API.

## Done when

- The app renders the shared Whiteboard shell with working desktop adapters.
- No shared-UI source is duplicated in this repo.
- A **Follow-ups** list names: components still local that should move to
  `logosforge-whiteboard-shared-ui`, contract gaps for
  `logosforge-ui-contracts`, and any core/API needs for `storyplanner`.
