<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Core
- **Role:** the canonical Python core and single source of truth — project
  logic, data models, PSYKE logic, assistant logic, import/export logic, and
  the API layer.
- **Owns:** all behavior and data. If it decides what LogosForge *does*, it
  lives here.
- **Must not own:** React/visual UI, Electron packaging, web cloud
  deployment. Frontend changes belong elsewhere.
- **Consumed by:** every LogosForge app (Whiteboard and Studio, desktop and
  web) through the API layer, typed by `logosforge-ui-contracts`.
- **Depends on:** nothing in the ecosystem — the core has no frontend
  dependency, ever.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`.
