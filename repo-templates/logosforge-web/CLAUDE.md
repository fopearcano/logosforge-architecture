# CLAUDE.md — LogosForge Whiteboard Web (`fopearcano/logosforge-web`)

> Canonical template:
> `fopearcano/logosforge-architecture` → `repo-templates/logosforge-web/CLAUDE.md`.
> If this file ever disagrees with the architecture repo, the architecture
> repo wins.

> **Status: FUTURE SCAFFOLD — no real application code lives here yet.**
> Do not scaffold or build this app until the roadmap in
> `fopearcano/logosforge-architecture` (`docs/ROADMAP.md`) explicitly reaches
> **Phase 6**. Today the only real LogosForge code is `storyplanner` (Python
> core + app) and `logosforge-desktop` (Free Whiteboard Electron alpha).

## Repo identity

This repo is the **future Free web app** — LogosForge Whiteboard Web, part of
the Free/Whiteboard product line. It is an application shell: it owns what is
*web-specific* for the Free line and renders its UI from the shared
Whiteboard package — the same package the Free desktop app uses.

## What this repo owns

- The Free browser/cloud app shell
- Web routing
- Future auth and cloud storage for the Free line
- Web deployment and hosting configuration
- Platform adapters that plug browser capabilities into the shared UI

## What this repo must NOT own

- **Shared UI components** — UI that both Free apps need belongs in
  `logosforge-whiteboard-shared-ui`; this repo consumes it, never forks it
- Pro/Studio features or UI — the Pro line lives in its own repos
- Electron-specific code — desktop behavior belongs in `logosforge-desktop`
- Python core logic — behavior belongs in `storyplanner`, consumed via its
  API
- Contract definitions — types/commands/events belong in
  `logosforge-ui-contracts`

## Dependencies

- **Allowed:** `logosforge-whiteboard-shared-ui`, `logosforge-ui-contracts`,
  the `storyplanner` API, and web tooling (bundler, router, future auth/
  storage SDKs).
- **Forbidden:** `logosforge-pro-shared-ui` or anything from the Pro line,
  `electron` or Node-only APIs, Python core internals (use the API only),
  copying shared UI source into this repo.

## Update rules

- Edit this repo only for Free **web-specific** behavior (routing, auth,
  cloud storage, deployment, browser adapters). If a change is visual/UI and
  both Free apps need it, it goes to `logosforge-whiteboard-shared-ui`
  **first**.
- Cascade position: last. This repo updates after `storyplanner`,
  `logosforge-ui-contracts`, and `logosforge-whiteboard-shared-ui` have
  released the upstream parts of a change.
- Auth and cloud storage are **late-stage** concerns — build placeholders
  and seams, not premature implementations; they arrive with or after the
  Phase 6 web build-out (architecture repo, `docs/ROADMAP.md`).

## Forbidden actions

- Implementing or duplicating shared UI components locally
- Adding Electron code or assuming a desktop environment
- Adding Pro features, Pro styling, or Pro dependencies
- Implementing core behavior in the app instead of calling the `storyplanner`
  API
- Defining shared types locally instead of using the contracts

## Architecture source of truth

Ecosystem rules live in **`fopearcano/logosforge-architecture`**. Before any
cross-repo work, read there: `docs/REPO_MAP.md`, `docs/OWNERSHIP_RULES.md`,
`docs/CHANGE_PROTOCOL.md`, `docs/DEPENDENCY_POLICY.md`. Answer the change
protocol questions before editing.
