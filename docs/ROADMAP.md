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

> ### ✅ DECIDED — 2026-06-12: improve `logosforge-desktop` directly.
> ### Shared-UI extraction is DEFERRED.
>
> Recorded at the owner's request. All Free UI work continues inside
> `logosforge-desktop`. Phases 3–4 are **dormant** until a re-evaluation
> trigger below fires and extraction is explicitly chosen.

**Rationale:**

- A shared Whiteboard UI package would have exactly **one real consumer**
  today — the desktop alpha. `logosforge-web` is Phase 6 ("later"). A shared
  package with one consumer is pure overhead: package/build/versioning tax
  on every UI change, slower alpha iteration, no reuse benefit.
- The alpha UI is still evolving. Extracting now would freeze unstable
  component boundaries into a public package API. Extract from stability,
  not toward it.
- The Pro line — the next major build target (Phase 5) — deliberately does
  **not** consume Whiteboard UI, so extraction unblocks nothing on the Pro
  path.
- The decision is cheap to reverse: nothing else depends on it, and the
  scaffold repos stay parked either way.

**Re-evaluation triggers — revisit extraction when any of these fires:**

1. `logosforge-web` moves into actual planning (Phase 6 becomes real work).
2. The Free desktop UI has stabilized: component boundaries are clear and
   churn is low.
3. A genuine second consumer of the Whiteboard UI appears and code is
   actually being duplicated.

To flip the decision: edit this block, then update the files that reference
it (`README.md`, `docs/ARCHITECTURE.md`, `docs/PRODUCT_LINES.md`,
`docs/SETUP_CHECKLIST.md`, `prompts/00-global-context.md`,
`repo-templates/logosforge-desktop/*`) in the same change.

## Phase 3 — Shared layers (only if extraction is chosen)

> **Status: dormant** — extraction was deferred by the Phase 2 decision.
> Do not start.

- Build `logosforge-ui-contracts` *(prompt
  [`01-setup-ui-contracts.md`](../prompts/01-setup-ui-contracts.md))*
- Build `logosforge-whiteboard-shared-ui` *(prompt
  [`02-setup-whiteboard-shared-ui.md`](../prompts/02-setup-whiteboard-shared-ui.md))*

## Phase 4 — Free desktop integration (only after the shared UI is mature)

> **Status: dormant** — depends on Phase 3, which is dormant.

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
