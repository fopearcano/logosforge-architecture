<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Studio Web (Pro line)
- **Role:** the future Pro web app — an application shell that owns
  web-specific behavior (including remote AI services) and renders its UI
  from the same shared Pro package the Pro desktop app uses.
- **Owns:** the browser/cloud app shell, future auth/cloud sync, remote AI
  services integration, web routing and deployment, and the platform adapters
  handed to the shared UI.
- **Must not own:** shared UI components (those live in
  `logosforge-pro-shared-ui`), Free features, Electron-specific code, Python
  core logic.
- **Depends on:** `logosforge-pro-shared-ui`, `logosforge-ui-contracts`, and
  the `storyplanner` API.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`. UI
changes that both Pro apps need go to the shared UI package first — not here.
