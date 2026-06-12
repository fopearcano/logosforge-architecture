# CLAUDE.md — LogosForge Whiteboard Shared UI (`fopearcano/logosforge-whiteboard-shared-ui`)

> Canonical template:
> `fopearcano/logosforge-architecture` → `repo-templates/logosforge-whiteboard-shared-ui/CLAUDE.md`.
> If this file ever disagrees with the architecture repo, the architecture
> repo wins.

> **Status: FUTURE SCAFFOLD — no real application code lives here yet.**
> The working Free Whiteboard UI currently lives inside `logosforge-desktop`
> (the Electron alpha), not here. Do not scaffold, build, or extract UI into
> this package until the roadmap in `fopearcano/logosforge-architecture`
> (`docs/ROADMAP.md`) explicitly reaches **Phase 3** — and only if the
> Phase 2 decision chose extraction. Today the only real LogosForge code is
> `storyplanner` (Python core + app) and `logosforge-desktop`.

## Repo identity

This repo will be the **shared React UI package for the Free/Whiteboard
product line** (LogosForge Whiteboard). It will be consumed by both Free
apps: `logosforge-desktop` (Electron — the existing alpha, whose working
Whiteboard UI currently lives **in that app**, not here) and
`logosforge-web` (browser — future). It is **platform-neutral**: every
component must run unchanged in an Electron renderer and in a plain
browser.

## What this repo owns

- Simple writing UI
- The Whiteboard shell
- Minimal outline
- Minimal PSYKE access
- The Free visual identity (Whiteboard theme, styling, look-and-feel)

Whiteboard is deliberately simple. Keep it minimal — "Studio has it" is not a
reason to add it here.

## What this repo must NOT own

- **Electron-specific code** — no `electron` imports, no Node built-ins, no
  IPC, no native dialogs
- **Browser/cloud-specific code** — no web routing, no auth, no cloud
  storage, no host-specific networking
- **Pro UI** — nothing from the Studio line; `Free UI importing Pro UI` is a
  forbidden dependency
- Python core logic — behavior belongs in `storyplanner`
- Contract definitions — types/commands/events belong in
  `logosforge-ui-contracts`
- App-specific glue that only one consumer needs (that lives in the app)

## Dependencies

- **Allowed:** `logosforge-ui-contracts` (the only ecosystem dependency),
  React (as a peer dependency), and neutral UI libraries.
- **Forbidden:** `electron` or any Electron-flavored package, Node built-ins,
  routing/auth/storage SDKs, `logosforge-pro-shared-ui`, any app repo,
  `storyplanner`.

Platform behavior (saving files, opening dialogs, navigation) is **injected
by the apps** through props/adapter interfaces defined here — never imported.

## Update rules

- Change here when **both** Free apps need the change. If only one app needs
  it, it belongs in that app.
- Cascade position: `contracts → THIS REPO → logosforge-desktop /
  logosforge-web`. Update after contracts change; consumers update after this
  package releases.
- New data needs are not solved here: data shape changes start in
  `storyplanner` and `logosforge-ui-contracts` first.
- Keep the Free visual identity self-contained in this package; do not let
  app repos override it ad hoc.

## Forbidden actions

- Importing Electron, Node, or browser-platform APIs (routing/auth/storage)
- Importing anything from the Pro line
- Redefining contract types locally instead of importing them
- Copying components into an app repo (or accepting components pasted in from
  one) — single owner, single source
- Expanding Whiteboard scope toward Studio features without an explicit
  product decision recorded in the architecture repo

## Architecture source of truth

Ecosystem rules live in **`fopearcano/logosforge-architecture`**. Before any
cross-repo work, read there: `docs/REPO_MAP.md`, `docs/OWNERSHIP_RULES.md`,
`docs/CHANGE_PROTOCOL.md`, `docs/DEPENDENCY_POLICY.md`,
`docs/PRODUCT_LINES.md`. Answer the change protocol questions before editing.
