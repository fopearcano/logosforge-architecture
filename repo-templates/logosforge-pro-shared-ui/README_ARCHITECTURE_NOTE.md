<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Pro Shared UI (Pro line)
- **Status:** **future scaffold** — a placeholder. The Pro line is entirely
  future; no Pro code exists anywhere yet. Do not build this package before
  the roadmap reaches Phase 5 (architecture repo, `docs/ROADMAP.md`).
- **Role (future):** the shared React UI package for the Pro/Studio product
  line — advanced Studio UI, dockable workspace, advanced PSYKE,
  graph/mind-map panels, timeline panels, and the Pro visual identity.
  Platform-neutral.
- **Will own:** all UI that both Pro apps render.
- **Must not own:** the Python core, Electron-specific code, browser
  auth/cloud storage, Free UI, contract definitions.
- **Will be consumed by:** `logosforge-desktop-pro` and `logosforge-web-pro`
  (both future).
- **Will depend on:** `logosforge-ui-contracts` only (within the ecosystem).

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md`, `docs/CHANGE_PROTOCOL.md`, and
`docs/ROADMAP.md`.
