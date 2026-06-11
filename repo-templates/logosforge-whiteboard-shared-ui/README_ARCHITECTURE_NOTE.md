<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Whiteboard Shared UI (Free line)
- **Role:** the shared React UI package for the Free/Whiteboard product line —
  simple writing UI, the Whiteboard shell, minimal outline, minimal PSYKE
  access, and the Free visual identity.
- **Owns:** all UI that both Free apps render.
- **Must not own:** Electron-specific code, browser/cloud-specific code
  (auth, storage, routing), Pro UI, Python core logic, contract definitions.
  This package is platform-neutral.
- **Consumed by:** `logosforge-desktop` and `logosforge-web`.
- **Depends on:** `logosforge-ui-contracts` only (within the ecosystem).

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md`, `docs/CHANGE_PROTOCOL.md`, and
`docs/PRODUCT_LINES.md`.
