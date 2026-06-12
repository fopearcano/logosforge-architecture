# LogosForge — Setup Checklist

The end-to-end checklist for the ecosystem, **gated by the phases in
[`ROADMAP.md`](ROADMAP.md)**. Items under a phase gate must not start before
that phase explicitly begins. Keep this file updated so it always reflects
reality.

## Phases 0–1 — now

- [x] **Create architecture repo**
  `fopearcano/logosforge-architecture` exists and is the control/map repo.

- [x] **Add docs**
  All files in [`docs/`](.) exist, agree with each other, and reflect the
  current alpha state (real alpha vs future scaffolds).

- [ ] **Copy `CLAUDE.md` template into each repo**
  From [`../repo-templates/`](../repo-templates/), copy `CLAUDE.md` into the
  root of each repo (and paste each `README_ARCHITECTURE_NOTE.md` into that
  repo's README). The scaffold repos' files matter most — they are what stops
  premature building there:
  - [ ] `fopearcano/storyplanner` *(real alpha)*
  - [ ] `fopearcano/logosforge-desktop` *(real alpha)*
  - [ ] `fopearcano/logosforge-ui-contracts` *(scaffold)*
  - [ ] `fopearcano/logosforge-whiteboard-shared-ui` *(scaffold)*
  - [ ] `fopearcano/logosforge-pro-shared-ui` *(scaffold)*
  - [ ] `fopearcano/logosforge-desktop-pro` *(scaffold)*
  - [ ] `fopearcano/logosforge-web` *(scaffold)*
  - [ ] `fopearcano/logosforge-web-pro` *(scaffold)*

## Phase 2 gate — the extraction decision

- [x] **Decided (2026-06-12):** improve `logosforge-desktop` directly;
  shared-UI extraction **deferred**. Recorded with rationale and
  re-evaluation triggers in [`ROADMAP.md`](ROADMAP.md). *(Phases 3–4 below
  are dormant until a trigger fires and extraction is explicitly chosen.)*

## Phase 3 — dormant (extraction deferred; see Phase 2 decision)

- [ ] **Set up `logosforge-ui-contracts`**
  Run [`../prompts/01-setup-ui-contracts.md`](../prompts/01-setup-ui-contracts.md)
  inside that repo.

- [ ] **Set up `logosforge-whiteboard-shared-ui`**
  Run [`../prompts/02-setup-whiteboard-shared-ui.md`](../prompts/02-setup-whiteboard-shared-ui.md)
  inside that repo.

## Phase 4 — dormant (depends on Phase 3; only after the shared UI is mature)

- [ ] **Integrate desktop free**
  Run [`../prompts/04-integrate-whiteboard-desktop.md`](../prompts/04-integrate-whiteboard-desktop.md)
  inside `logosforge-desktop`.

## Phase 5 — Pro line

- [ ] **Set up `logosforge-pro-shared-ui`**
  Run [`../prompts/03-setup-pro-shared-ui.md`](../prompts/03-setup-pro-shared-ui.md)
  inside that repo.

- [ ] **Integrate desktop pro**
  Run [`../prompts/05-integrate-pro-desktop.md`](../prompts/05-integrate-pro-desktop.md)
  inside `logosforge-desktop-pro` (built over `storyplanner`).

## Phase 6 — web versions (later)

- [ ] **Create web free**
  Run [`../prompts/06-setup-whiteboard-web.md`](../prompts/06-setup-whiteboard-web.md)
  inside `logosforge-web`.

- [ ] **Create web pro**
  Run [`../prompts/07-setup-pro-web.md`](../prompts/07-setup-pro-web.md)
  inside `logosforge-web-pro`.

## As-needed (any phase)

- [ ] Core/API changes in `storyplanner` — always via
  [`../prompts/08-update-storyplanner-api.md`](../prompts/08-update-storyplanner-api.md).
  Downstream follow-ups go to `logosforge-desktop` today; to
  `logosforge-ui-contracts` as well once it exists (Phase 3+).
