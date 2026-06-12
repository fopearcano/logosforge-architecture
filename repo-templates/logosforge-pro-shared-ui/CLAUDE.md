# CLAUDE.md — LogosForge Pro Shared UI (`fopearcano/logosforge-pro-shared-ui`)

> Canonical template:
> `fopearcano/logosforge-architecture` → `repo-templates/logosforge-pro-shared-ui/CLAUDE.md`.
> If this file ever disagrees with the architecture repo, the architecture
> repo wins.

> **Status: FUTURE SCAFFOLD — no real application code lives here yet.**
> The Pro line is entirely future. Do not scaffold, build, or integrate this
> package until the roadmap in `fopearcano/logosforge-architecture`
> (`docs/ROADMAP.md`) explicitly reaches **Phase 5**. Today the only real
> LogosForge code is `storyplanner` (Python core + app) and
> `logosforge-desktop` (Free Whiteboard Electron alpha).

## Repo identity

This repo will own the **Pro/Studio shared React UI** (LogosForge Studio).
It will be **used by `logosforge-desktop-pro` and `logosforge-web-pro`** —
both future Pro apps will render their entire Studio interface from this
package. It is **platform-neutral**: every component must run unchanged in
an Electron renderer and in a plain browser.

## What this repo owns

- Advanced Studio UI
- Dockable workspace
- Advanced PSYKE
- Graph/mind-map panels
- Timeline panels
- The Pro visual identity (Studio theme — rich, dockable, cinematic/HUD-like
  is welcome here)

## What this repo must NOT own

- **The Python core** — no core logic, no data behavior; that is
  `storyplanner`, consumed through its API
- **Electron-specific code** — no `electron` imports, no Node built-ins, no
  IPC, no native dialogs; that belongs in `logosforge-desktop-pro`
- **Browser auth/cloud storage** — no auth flows, no cloud sync, no storage
  SDKs; that belongs in `logosforge-web-pro`
- Free/Whiteboard UI — `Pro UI importing Free UI` is a forbidden dependency
- Contract definitions — types/commands/events belong in
  `logosforge-ui-contracts`
- App-specific glue that only one consumer needs (that lives in the app)

## Dependencies

- **Allowed:** **must use contracts from `logosforge-ui-contracts`** — all
  API types, document models, command names, and event names are imported
  from there, never redefined locally. React as a peer dependency, plus
  neutral UI libraries.
- **Forbidden:** `electron` or any Electron-flavored package, Node built-ins,
  auth/cloud-storage SDKs, `logosforge-whiteboard-shared-ui`, any app repo,
  `storyplanner`.

Platform behavior (local AI, Whisper audio, file access, auth, sync) is
**injected by the apps** through props/adapter interfaces defined here —
never imported.

## Update rules

- Change here when **both** Pro apps need the change. If only one app needs
  it, it belongs in that app.
- Cascade position: `contracts → THIS REPO → logosforge-desktop-pro /
  logosforge-web-pro`. Update after contracts change; consumers update after
  this package releases.
- New data needs are not solved here: data shape changes start in
  `storyplanner` and `logosforge-ui-contracts` first.
- The Studio visual identity evolves freely here, independent of Whiteboard —
  there is deliberately no shared design system across product lines.

## Forbidden actions

- Importing Electron, Node, or auth/cloud-storage APIs
- Importing anything from the Free line
- Redefining contract types locally instead of importing them from
  `logosforge-ui-contracts`
- Implementing core behavior (PSYKE rules, document logic) in UI components —
  the UI renders what the core decides
- Copying components into an app repo (or accepting components pasted in from
  one) — single owner, single source

## Architecture source of truth

Ecosystem rules live in **`fopearcano/logosforge-architecture`**. Before any
cross-repo work, read there: `docs/REPO_MAP.md`, `docs/OWNERSHIP_RULES.md`,
`docs/CHANGE_PROTOCOL.md`, `docs/DEPENDENCY_POLICY.md`,
`docs/PRODUCT_LINES.md`. Answer the change protocol questions before editing.
