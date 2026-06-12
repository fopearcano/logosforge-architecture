# LogosForge — Roadmap

The build-out plan, aligned with the **current alpha state**: today only
`storyplanner` and `logosforge-desktop` contain real application code; every
other product repo is a future scaffold. No phase may start before the
previous one is genuinely done, and no scaffold repo may be built out before
its phase explicitly begins. The matching checklist is
[`SETUP_CHECKLIST.md`](SETUP_CHECKLIST.md); the phase-gated prompts are in
[`../prompts/`](../prompts/).

## Phase 0 — Existing alpha (where we are now)

- `storyplanner` — the existing Python core + Python app
- `logosforge-desktop` — the existing Free Whiteboard Electron alpha, which
  owns its own working UI

## Phase 1 — Stabilize architecture docs and CLAUDE.md files in all repos

- Keep the docs in this repo accurate and consistent.
- Copy the `CLAUDE.md` template (and README architecture note) from
  [`../repo-templates/`](../repo-templates/) into **every** repo — including
  the six scaffold repos, whose `CLAUDE.md` exists precisely to prevent
  premature building there.

## Phase 2 — The extraction decision

- **Decide whether to improve the existing Free Desktop app directly or
  extract a shared Whiteboard UI package.**
- This is an explicit owner decision, recorded in this file when made.
  Until then, all Free UI work continues inside `logosforge-desktop`.

## Phase 3 — Shared layers (only if extraction was chosen)

- Build `logosforge-ui-contracts` *(prompt
  [`01-setup-ui-contracts.md`](../prompts/01-setup-ui-contracts.md))*
- Build `logosforge-whiteboard-shared-ui` *(prompt
  [`02-setup-whiteboard-shared-ui.md`](../prompts/02-setup-whiteboard-shared-ui.md))*

## Phase 4 — Free desktop integration (only after the shared UI is mature)

- Integrate the shared Whiteboard UI into `logosforge-desktop` *(prompt
  [`04-integrate-whiteboard-desktop.md`](../prompts/04-integrate-whiteboard-desktop.md))*
- "Mature" means: the shared package actually covers what the alpha needs.
  Integration is never the way to *make* it mature.

## Phase 5 — Pro line

- Build `logosforge-desktop-pro` over `storyplanner` *(prompts
  [`03-setup-pro-shared-ui.md`](../prompts/03-setup-pro-shared-ui.md) and
  [`05-integrate-pro-desktop.md`](../prompts/05-integrate-pro-desktop.md) —
  the Pro shared UI accompanies this phase)*

## Phase 6 — Web versions (later)

- Build `logosforge-web` *(prompt
  [`06-setup-whiteboard-web.md`](../prompts/06-setup-whiteboard-web.md))*
- Build `logosforge-web-pro` *(prompt
  [`07-setup-pro-web.md`](../prompts/07-setup-pro-web.md))*
- Cloud concerns (auth, storage, sync, remote AI) arrive with or after the
  web apps — never earlier.

## Standing rules across all phases

- `storyplanner` core/API changes can happen in any phase, via prompt
  [`08-update-storyplanner-api.md`](../prompts/08-update-storyplanner-api.md).
  Downstream follow-ups go to `logosforge-desktop` today, and additionally to
  `logosforge-ui-contracts` once it exists (Phase 3+).
- A future scaffold repo stays untouched (except for its `CLAUDE.md` and
  architecture note) until its phase explicitly begins.
