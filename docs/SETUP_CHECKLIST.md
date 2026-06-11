# LogosForge — Setup Checklist

The end-to-end checklist for standing up the ecosystem, in order. Each item
points at the template or prompt that does the work. Check items off as the
ecosystem comes online; keep this file updated so it always reflects reality.

- [ ] **Create architecture repo**
  `fopearcano/logosforge-architecture` exists and is the control/map repo.

- [ ] **Add docs**
  All files in [`docs/`](.) exist and agree with each other:
  `ARCHITECTURE.md`, `REPO_MAP.md`, `OWNERSHIP_RULES.md`,
  `CLAUDE_CODE_WORKFLOW.md`, `CHANGE_PROTOCOL.md`, `DEPENDENCY_POLICY.md`,
  `PRODUCT_LINES.md`, `ROADMAP.md`, `SETUP_CHECKLIST.md`.

- [ ] **Copy `CLAUDE.md` template into each repo**
  From [`../repo-templates/`](../repo-templates/), copy `CLAUDE.md` into the
  root of each repo (and paste each `README_ARCHITECTURE_NOTE.md` into that
  repo's README):
  - [ ] `fopearcano/storyplanner`
  - [ ] `fopearcano/logosforge-ui-contracts`
  - [ ] `fopearcano/logosforge-whiteboard-shared-ui`
  - [ ] `fopearcano/logosforge-pro-shared-ui`
  - [ ] `fopearcano/logosforge-desktop`
  - [ ] `fopearcano/logosforge-desktop-pro`
  - [ ] `fopearcano/logosforge-web`
  - [ ] `fopearcano/logosforge-web-pro`

- [ ] **Set up `logosforge-ui-contracts`**
  Run [`../prompts/01-setup-ui-contracts.md`](../prompts/01-setup-ui-contracts.md)
  inside that repo. Done when the package builds and exports the contract
  modules.

- [ ] **Set up `logosforge-whiteboard-shared-ui`**
  Run [`../prompts/02-setup-whiteboard-shared-ui.md`](../prompts/02-setup-whiteboard-shared-ui.md)
  inside that repo. Done when the package builds against the contracts.

- [ ] **Set up `logosforge-pro-shared-ui`**
  Run [`../prompts/03-setup-pro-shared-ui.md`](../prompts/03-setup-pro-shared-ui.md)
  inside that repo. Done when the package builds against the contracts.

- [ ] **Integrate desktop free**
  Run [`../prompts/04-integrate-whiteboard-desktop.md`](../prompts/04-integrate-whiteboard-desktop.md)
  inside `logosforge-desktop`. Done when the app renders the shared
  Whiteboard UI and all Electron-specific behavior stays in the app repo.

- [ ] **Integrate desktop pro**
  Run [`../prompts/05-integrate-pro-desktop.md`](../prompts/05-integrate-pro-desktop.md)
  inside `logosforge-desktop-pro`. Done when the app runs over the
  `storyplanner` API and renders the shared Pro UI.

- [ ] **Create web free**
  Run [`../prompts/06-setup-whiteboard-web.md`](../prompts/06-setup-whiteboard-web.md)
  inside `logosforge-web`. Done when the browser app renders the shared
  Whiteboard UI.

- [ ] **Create web pro**
  Run [`../prompts/07-setup-pro-web.md`](../prompts/07-setup-pro-web.md)
  inside `logosforge-web-pro`. Done when the browser app renders the shared
  Pro UI.

## As-needed (any time)

- [ ] Core/API changes in `storyplanner` — always via
  [`../prompts/08-update-storyplanner-api.md`](../prompts/08-update-storyplanner-api.md),
  always followed by a contracts update if the API surface changed.
