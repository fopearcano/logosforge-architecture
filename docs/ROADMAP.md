# LogosForge — Roadmap

Phased build-out of the ecosystem. Each phase builds on the previous one and
follows the dependency direction: contracts before shared UI, shared UI
before apps, desktop before web. The matching step-by-step list is in
[`SETUP_CHECKLIST.md`](SETUP_CHECKLIST.md); the prompts that execute each
step are in [`../prompts/`](../prompts/).

## Phase 1 — Foundation

- Document architecture *(this repo — done when these docs exist)*
- Add `CLAUDE.md` files to all repos *(copy from
  [`../repo-templates/`](../repo-templates/))*
- Set up contracts package *(`logosforge-ui-contracts` — prompt
  [`01-setup-ui-contracts.md`](../prompts/01-setup-ui-contracts.md))*

## Phase 2 — Free/Whiteboard shared UI

- Set up Whiteboard shared UI package *(`logosforge-whiteboard-shared-ui` —
  prompt [`02-setup-whiteboard-shared-ui.md`](../prompts/02-setup-whiteboard-shared-ui.md))*
- Connect it to `logosforge-desktop` *(prompt
  [`04-integrate-whiteboard-desktop.md`](../prompts/04-integrate-whiteboard-desktop.md))*

## Phase 3 — Pro/Studio line

- Set up Pro shared UI package *(`logosforge-pro-shared-ui` — prompt
  [`03-setup-pro-shared-ui.md`](../prompts/03-setup-pro-shared-ui.md))*
- Build `logosforge-desktop-pro` over `storyplanner` *(prompt
  [`05-integrate-pro-desktop.md`](../prompts/05-integrate-pro-desktop.md))*

## Phase 4 — Free web

- Create `logosforge-web` *(prompt
  [`06-setup-whiteboard-web.md`](../prompts/06-setup-whiteboard-web.md))*

## Phase 5 — Pro web

- Create `logosforge-web-pro` *(prompt
  [`07-setup-pro-web.md`](../prompts/07-setup-pro-web.md))*

## Phase 6 — Cloud era

- Cloud services, auth, sync, remote AI, shared memory
  *(lands in the app repos that own each concern: auth/cloud storage for the
  Free line in `logosforge-web`, auth/cloud sync and remote AI for the Pro
  line in `logosforge-web-pro`, core-side services in `storyplanner`,
  shared names/types in `logosforge-ui-contracts`)*

## Standing rule across all phases

Core/API changes in `storyplanner` can happen in any phase as needed — always
via prompt
[`08-update-storyplanner-api.md`](../prompts/08-update-storyplanner-api.md)
and always cascading through `logosforge-ui-contracts` before any UI work
consumes them.
