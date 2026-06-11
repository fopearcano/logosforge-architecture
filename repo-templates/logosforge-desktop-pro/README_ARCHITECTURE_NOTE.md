<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Studio Desktop (Pro line)
- **Role:** the Pro Electron desktop app, built over the Python core
  (`storyplanner`) — an application shell that owns Pro desktop-specific
  behavior and renders its UI from the shared Pro package.
- **Owns:** Electron wiring, local AI integration, local Whisper buffering,
  native menus, desktop packaging, core process/API lifecycle, and the
  platform adapters handed to the shared UI.
- **Must not own:** shared UI components (those live in
  `logosforge-pro-shared-ui`), Free features, Python core logic (consume the
  API), web-specific code.
- **Depends on:** `logosforge-pro-shared-ui`, `logosforge-ui-contracts`, and
  the `storyplanner` API.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`. UI
changes that both Pro apps need go to the shared UI package first — not here.
