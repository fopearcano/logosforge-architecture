# CLAUDE.md — LogosForge Studio Web (`fopearcano/logosforge-web-pro`)

> Canonical template:
> `fopearcano/logosforge-architecture` → `repo-templates/logosforge-web-pro/CLAUDE.md`.
> If this file ever disagrees with the architecture repo, the architecture
> repo wins.

> **Status: FUTURE SCAFFOLD — no real application code lives here yet.**
> The Pro line is entirely future. Do not scaffold or build this app until
> the roadmap in `fopearcano/logosforge-architecture` (`docs/ROADMAP.md`)
> explicitly reaches **Phase 6**. Today the only real LogosForge code is
> `storyplanner` (Python core + app) and `logosforge-desktop` (Free
> Whiteboard Electron alpha).

## Repo identity

This repo is the **future Pro web app** — LogosForge Studio Web, part of the
Pro/Studio product line. It is an application shell: it owns what is
*web-specific* for the Pro line and renders its UI from the shared Pro
package — the same package the Pro desktop app uses.

## What this repo owns

- The Pro browser/cloud app shell
- Future auth and cloud sync for the Pro line
- Remote AI services integration (cloud-side AI, as opposed to the desktop
  app's local AI)
- Web routing, deployment, and hosting configuration
- Platform adapters that plug browser/cloud capabilities into the shared Pro
  UI

## What this repo must NOT own

- **Shared UI components** — UI that both Pro apps need belongs in
  `logosforge-pro-shared-ui`; this repo consumes it, never forks it
- Free/Whiteboard features or UI — the Free line lives in its own repos
- Electron-specific code — desktop behavior (including local AI and Whisper
  buffering) belongs in `logosforge-desktop-pro`
- Python core logic — behavior belongs in `storyplanner`, consumed via its
  API
- Contract definitions — types/commands/events belong in
  `logosforge-ui-contracts`

## Dependencies

- **Allowed:** `logosforge-pro-shared-ui`, `logosforge-ui-contracts`, the
  `storyplanner` API, and web tooling (bundler, router, future auth/sync/AI
  service SDKs).
- **Forbidden:** `logosforge-whiteboard-shared-ui` or anything from the Free
  line, `electron` or Node-only APIs, Python core internals (use the API
  only), copying shared UI source into this repo.

## Update rules

- Edit this repo only for Pro **web-specific** behavior (auth, cloud sync,
  remote AI services, routing, deployment, browser adapters). If a change is
  visual/UI and both Pro apps need it, it goes to `logosforge-pro-shared-ui`
  **first**.
- Cascade position: last. This repo updates after `storyplanner`,
  `logosforge-ui-contracts`, and `logosforge-pro-shared-ui` have released the
  upstream parts of a change.
- Auth, cloud sync, and remote AI are **late-stage** concerns — build
  placeholders and seams, not premature implementations; they arrive with or
  after the Phase 6 web build-out (architecture repo, `docs/ROADMAP.md`).

## Forbidden actions

- Implementing or duplicating shared UI components locally
- Adding Electron code or assuming a desktop environment
- Adding Free features, Free styling, or Free dependencies
- Implementing core behavior in the app instead of calling the `storyplanner`
  API
- Defining shared types locally instead of using the contracts

## Architecture source of truth

Ecosystem rules live in **`fopearcano/logosforge-architecture`**. Before any
cross-repo work, read there: `docs/REPO_MAP.md`, `docs/OWNERSHIP_RULES.md`,
`docs/CHANGE_PROTOCOL.md`, `docs/DEPENDENCY_POLICY.md`. Answer the change
protocol questions before editing.
