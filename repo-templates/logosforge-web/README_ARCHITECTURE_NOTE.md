<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Whiteboard Web (Free line)
- **Status:** **future scaffold** — a placeholder. Do not build this app
  before the roadmap reaches Phase 6 (architecture repo, `docs/ROADMAP.md`).
- **Role (future):** the Free web app — an application shell owning
  web-specific behavior, rendering its UI from the same shared Whiteboard
  package the Free desktop app will use.
- **Will own:** the browser/cloud app shell, web routing, future auth/cloud
  storage for the Free line, web deployment.
- **Must not own:** shared UI components, Pro features, Electron-specific
  code, Python core logic.
- **Will depend on:** `logosforge-whiteboard-shared-ui`,
  `logosforge-ui-contracts`, and the `storyplanner` API.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`.
