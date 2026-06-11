<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Whiteboard Web (Free line)
- **Role:** the future Free web app — an application shell that owns
  web-specific behavior and renders its UI from the same shared Whiteboard
  package the Free desktop app uses.
- **Owns:** the browser/cloud app shell, web routing, future auth/cloud
  storage for the Free line, web deployment, and the platform adapters handed
  to the shared UI.
- **Must not own:** shared UI components (those live in
  `logosforge-whiteboard-shared-ui`), Pro features, Electron-specific code,
  Python core logic.
- **Depends on:** `logosforge-whiteboard-shared-ui`,
  `logosforge-ui-contracts`, and the `storyplanner` API.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`. UI
changes that both Free apps need go to the shared UI package first — not
here.
