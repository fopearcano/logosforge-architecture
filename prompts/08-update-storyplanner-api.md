# Prompt 08 — Update the `storyplanner` core/API

> Run this prompt inside `fopearcano/storyplanner` **only**, and only when a
> **Python core or API change** is actually needed. UI work never starts
> here. Prepend the specific core/API change you want below the prompt.

---

You are working in `fopearcano/storyplanner` — **LogosForge Core**, the
canonical Python core **and existing Python app**, single source of truth of
the LogosForge ecosystem. **Status: real alpha** — this prompt may run in
any roadmap phase, whenever a genuine core/API change is needed.

## Ecosystem context

This core owns all behavior and data: Python core logic and the existing
Python app, project logic, data models, PSYKE logic, assistant logic,
import/export logic, and API/backend logic.

**Current reality:** the only other repo with real code is the Free
Whiteboard Electron alpha (`fopearcano/logosforge-desktop`), which owns its
own working UI. The contracts package (`logosforge-ui-contracts`), the
shared UI packages (`logosforge-whiteboard-shared-ui`,
`logosforge-pro-shared-ui`), and the remaining apps
(`logosforge-desktop-pro`, `logosforge-web`, `logosforge-web-pro`) are
**future scaffolds** — in the target architecture they will consume this
core through its API, but nothing consumes it through shared packages
today. The architecture/control repo is
`fopearcano/logosforge-architecture`.

Rules that bind this session:

- One repo = one responsibility. This repo owns behavior and data — nothing
  visual. Frontend changes belong elsewhere.
- **`storyplanner API -> no frontend dependency`**: never import, vendor, or
  reference frontend code, the contracts package, or any app repo.
- Changes flow downstream only. **Today** the only downstream consumer to
  consider is `logosforge-desktop` (the Free alpha). The target cascade
  `storyplanner → logosforge-ui-contracts → shared UI → apps` activates
  stage by stage as those future layers become real (Phase 3+). This session
  is always step 1; later steps happen in their own repos, in their own
  sessions.
- The API layer is the only entry point for frontends — no app-specific side
  doors.
- Edit only this repo. Work for other repos goes in the final
  **Downstream follow-ups** list.

## Task

Apply the requested core/API change, end to end **within this repo**.

1. **Run the change protocol first.** Confirm in writing that this change
   really owns its home here (core logic / models / PSYKE / assistant /
   import-export / API). If it turns out to be UI-only or contract-only,
   stop and say which repo owns it instead.
2. **Inspect first.** Find the modules that own the affected behavior and
   follow the existing code style and structure.
3. **Implement the core change** — models, logic, persistence/migrations as
   needed.
4. **Update the API layer** to expose the change: endpoints/payloads,
   commands, events. Keep naming consistent with the existing API surface,
   because the contracts package will mirror it verbatim.
5. **Tests.** Add/update tests for the changed behavior and API surface; run
   the test suite and report results honestly.
6. **Document the new API surface** precisely (shapes, names, semantics,
   error cases) — this description is what downstream sessions will work
   from (today: `logosforge-desktop`; in the future, also the contracts
   package).

## Guardrails

- No React, no Electron, no web deployment, no TypeScript contracts here.
- No frontend-specific endpoints or behavior forks per app.
- Do not edit `logosforge-ui-contracts` or any other repo from this session.
- Internal refactors that do not change the API surface require **no**
  downstream work — say so explicitly if that's the case.

## Done when

- The core change is implemented and tested in this repo.
- The session ends with a **Downstream follow-ups** section that lists, item
  by item: what `logosforge-desktop` (the Free alpha) must adapt to — and,
  **only once `logosforge-ui-contracts` exists** (Phase 3+), exactly what
  must change there (new/changed types, commands, events, with their
  shapes). Or it states explicitly that the API surface is unchanged and no
  downstream work is needed.
- Any further cascade (shared UI, apps) is named but **not** performed here.
