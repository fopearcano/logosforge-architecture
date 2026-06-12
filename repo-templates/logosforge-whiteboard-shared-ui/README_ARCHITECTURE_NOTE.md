<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Whiteboard Shared UI (Free line)
- **Status:** **future scaffold** — a placeholder. No real code lives here
  yet. **The working Free Whiteboard UI currently lives inside
  `logosforge-desktop`** (the Electron alpha), not here. Do not build this
  package, or extract UI into it, before the roadmap reaches Phase 3 and the
  Phase 2 decision chose extraction (architecture repo, `docs/ROADMAP.md`).
- **Role (future):** the shared React UI package for the Free/Whiteboard
  product line — simple writing UI, the Whiteboard shell, minimal outline,
  minimal PSYKE access, and the Free visual identity. Platform-neutral.
- **Will own:** all UI that both Free apps render.
- **Must not own:** Electron-specific code, browser/cloud-specific code,
  Pro UI, Python core logic, contract definitions.
- **Will be consumed by:** `logosforge-desktop` (only at Phase 4, once this
  package is mature) and `logosforge-web` (future).
- **Will depend on:** `logosforge-ui-contracts` only (within the ecosystem).

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md`, `docs/CHANGE_PROTOCOL.md`, and
`docs/ROADMAP.md`.
