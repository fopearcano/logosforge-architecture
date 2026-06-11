<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Pro Shared UI (Pro line)
- **Role:** the shared React UI package for the Pro/Studio product line —
  advanced Studio UI, dockable workspace, advanced PSYKE, graph/mind-map
  panels, timeline panels, and the Pro visual identity.
- **Owns:** all UI that both Pro apps render.
- **Must not own:** the Python core, Electron-specific code, browser
  auth/cloud storage, Free UI, contract definitions. This package is
  platform-neutral.
- **Consumed by:** `logosforge-desktop-pro` and `logosforge-web-pro`.
- **Depends on:** `logosforge-ui-contracts` only (within the ecosystem) — all
  shared types, commands, and events are imported from there.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md`, `docs/CHANGE_PROTOCOL.md`, and
`docs/PRODUCT_LINES.md`.
