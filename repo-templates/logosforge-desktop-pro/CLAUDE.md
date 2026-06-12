# CLAUDE.md — LogosForge Studio Desktop (`fopearcano/logosforge-desktop-pro`)

> Canonical template:
> `fopearcano/logosforge-architecture` → `repo-templates/logosforge-desktop-pro/CLAUDE.md`.
> If this file ever disagrees with the architecture repo, the architecture
> repo wins.

> **Status: FUTURE SCAFFOLD — no real application code lives here yet.**
> The Pro line is entirely future. Do not scaffold or build this app until
> the roadmap in `fopearcano/logosforge-architecture` (`docs/ROADMAP.md`)
> explicitly reaches **Phase 5**. Today the only real LogosForge code is
> `storyplanner` (Python core + app) and `logosforge-desktop` (Free
> Whiteboard Electron alpha).

## Repo identity

This repo will be the **Pro Electron desktop app** — LogosForge Studio
Desktop, part of the Pro/Studio product line, **to be built over the Python
core** (`storyplanner`). It will be an application shell: it owns what is
*desktop-specific* for the Pro line and renders its UI from the shared Pro
package.

## What this repo owns

- The Pro Electron desktop app (main/renderer/preload wiring)
- Local AI integration (running/bridging local models on the user's machine)
- Local Whisper buffering (audio capture and buffering for transcription)
- Native menus
- Desktop packaging and distribution
- Connection/lifecycle management for the local `storyplanner` core and its
  API
- Platform adapters that plug desktop capabilities into the shared Pro UI

## What this repo must NOT own

- **Shared UI components** — UI that both Pro apps need belongs in
  `logosforge-pro-shared-ui`; this repo consumes it, never forks it
- Free/Whiteboard features or UI — the Free line lives in its own repos
- Python core logic — behavior belongs in `storyplanner`; this app consumes
  the API, it never reimplements or reaches into core internals
- Contract definitions — types/commands/events belong in
  `logosforge-ui-contracts`
- Web-specific code — auth, cloud sync, remote AI services belong in
  `logosforge-web-pro`

## Dependencies

- **Allowed:** `logosforge-pro-shared-ui`, `logosforge-ui-contracts`, the
  `storyplanner` API, Electron, local AI/audio tooling (e.g., Whisper), and
  desktop tooling.
- **Forbidden:** `logosforge-whiteboard-shared-ui` or anything from the Free
  line, Python core internals (use the API only), copying shared UI source
  into this repo.

## Update rules

- Edit this repo only for Pro **desktop-specific** behavior (local AI,
  Whisper buffering, files, menus, packaging, core process wiring). If a
  change is visual/UI and both Pro apps need it, it goes to
  `logosforge-pro-shared-ui` **first**.
- Cascade position: last. This repo updates after `storyplanner`,
  `logosforge-ui-contracts`, and `logosforge-pro-shared-ui` have released the
  upstream parts of a change.
- Keep Electron, local AI, and audio capabilities behind the adapter layer
  handed to the shared UI — the shared package must never learn about
  Electron or local hardware.

## Forbidden actions

- Implementing or duplicating shared UI components locally
- Reimplementing core behavior in the app instead of calling the
  `storyplanner` API
- Adding Free features, Free styling, or Free dependencies
- Defining shared types locally instead of using the contracts
- Adding cloud auth/sync or remote AI services (that is `logosforge-web-pro`
  territory)

## Architecture source of truth

Ecosystem rules live in **`fopearcano/logosforge-architecture`**. Before any
cross-repo work, read there: `docs/REPO_MAP.md`, `docs/OWNERSHIP_RULES.md`,
`docs/CHANGE_PROTOCOL.md`, `docs/DEPENDENCY_POLICY.md`. Answer the change
protocol questions before editing.
