<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Studio Web (Pro line)
- **Status:** **future scaffold** — a placeholder. The Pro line is entirely
  future. Do not build this app before the roadmap reaches Phase 6
  (architecture repo, `docs/ROADMAP.md`).
- **Role (future):** the Pro web app — an application shell owning
  web-specific behavior (including remote AI services), rendering its UI
  from the same shared Pro package the Pro desktop app will use.
- **Will own:** the browser/cloud app shell, future auth/cloud sync, remote
  AI services integration, web routing and deployment.
- **Must not own:** shared UI components, Free features, Electron-specific
  code, Python core logic.
- **Will depend on:** `logosforge-pro-shared-ui`, `logosforge-ui-contracts`,
  and the `storyplanner` API.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`.
