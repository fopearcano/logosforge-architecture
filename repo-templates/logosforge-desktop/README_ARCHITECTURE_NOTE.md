<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Whiteboard Desktop (Free line)
- **Role:** the existing Free Electron desktop app — an application shell
  that owns desktop-specific behavior and renders its UI from the shared
  Whiteboard package.
- **Owns:** Electron wiring, local file behavior, native menus, desktop
  packaging, and the platform adapters handed to the shared UI.
- **Must not own:** shared UI components (those live in
  `logosforge-whiteboard-shared-ui`), Pro features, Python core logic,
  web-specific code.
- **Depends on:** `logosforge-whiteboard-shared-ui`,
  `logosforge-ui-contracts`, and the `storyplanner` API.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`. UI
changes that both Free apps need go to the shared UI package first — not
here.
