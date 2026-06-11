# CLAUDE.md — LogosForge Whiteboard Desktop (`fopearcano/logosforge-desktop`)

> Canonical template:
> `fopearcano/logosforge-architecture` → `repo-templates/logosforge-desktop/CLAUDE.md`.
> If this file ever disagrees with the architecture repo, the architecture
> repo wins.

## Repo identity

This repo is the **existing Free Electron desktop app** — LogosForge
Whiteboard Desktop, part of the Free/Whiteboard product line. It is an
application shell: it owns what is *desktop-specific* and renders its UI from
the shared Whiteboard package.

## What this repo owns

- The Electron desktop app (main/renderer/preload wiring)
- Local file behavior (open/save, recent files, file watching)
- Native menus
- Desktop packaging and distribution
- Platform adapters that plug desktop capabilities into the shared UI

## What this repo must NOT own

- **Shared UI components** — UI that both Free apps need belongs in
  `logosforge-whiteboard-shared-ui`; this repo consumes it, never forks it
- Pro/Studio features or UI — the Pro line lives in its own repos
- Python core logic — behavior belongs in `storyplanner`, consumed via its
  API
- Contract definitions — types/commands/events belong in
  `logosforge-ui-contracts`
- Web-specific code — routing, auth, cloud storage belong in `logosforge-web`

## Dependencies

- **Allowed:** `logosforge-whiteboard-shared-ui`, `logosforge-ui-contracts`,
  the `storyplanner` API, Electron, and desktop tooling.
- **Forbidden:** `logosforge-pro-shared-ui` or anything from the Pro line,
  Python core internals (use the API only), copying shared UI source into
  this repo.

## Update rules

- Edit this repo only for Free **desktop-specific** behavior. If a change is
  visual/UI and both Free apps need it, it goes to
  `logosforge-whiteboard-shared-ui` **first**; this repo then updates the
  dependency and adjusts integration.
- Cascade position: last. This repo updates after `storyplanner`,
  `logosforge-ui-contracts`, and `logosforge-whiteboard-shared-ui` have
  released the upstream parts of a change.
- Keep all Electron-specific capability behind the adapter layer handed to
  the shared UI — the shared package must never learn about Electron.

## Forbidden actions

- Implementing or duplicating shared UI components locally
- Patching `node_modules` or vendoring the shared UI package
- Adding Pro features, Pro styling, or Pro dependencies
- Implementing core behavior (document logic, PSYKE rules) in the app
- Defining shared types locally instead of using the contracts

## Architecture source of truth

Ecosystem rules live in **`fopearcano/logosforge-architecture`**. Before any
cross-repo work, read there: `docs/REPO_MAP.md`, `docs/OWNERSHIP_RULES.md`,
`docs/CHANGE_PROTOCOL.md`, `docs/DEPENDENCY_POLICY.md`. Answer the change
protocol questions before editing.
