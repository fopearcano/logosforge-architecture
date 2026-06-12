<!-- Paste this section into this repo's README.md -->

## Architecture

This repository is part of the **LogosForge** ecosystem, governed by the
architecture/control repo
[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture).

- **Product/layer:** LogosForge Studio Desktop (Pro line)
- **Status:** **future scaffold** — a placeholder. The Pro line is entirely
  future. Do not build this app before the roadmap reaches Phase 5
  (architecture repo, `docs/ROADMAP.md`).
- **Role (future):** the Pro Electron desktop app, to be built over the
  Python core (`storyplanner`) — an application shell owning Pro
  desktop-specific behavior, rendering its UI from the shared Pro package.
- **Will own:** Electron wiring, local AI integration, local Whisper
  buffering, native menus, desktop packaging, core process/API lifecycle.
- **Must not own:** shared UI components, Free features, Python core logic
  (consume the API), web-specific code.
- **Will depend on:** `logosforge-pro-shared-ui`, `logosforge-ui-contracts`,
  and the `storyplanner` API.

Before changing anything here, read this repo's `CLAUDE.md` and the
architecture repo's `docs/REPO_MAP.md` and `docs/CHANGE_PROTOCOL.md`.
