# LogosForge Change Router Prompt

Use this prompt when you are unsure which LogosForge repo owns a requested change.

---

You are working in the LogosForge multi-repo ecosystem.

## Current reality

Only two repos currently contain real alpha-stage application code:

1. `fopearcano/storyplanner`
   - Python core + existing Python app.
   - Canonical source of truth for core logic.

2. `fopearcano/logosforge-desktop`
   - Existing Free Whiteboard Electron alpha.
   - Current active UI/app development target.

All other repos are future placeholders/scaffolds unless explicitly stated otherwise:

- `fopearcano/logosforge-ui-contracts`
- `fopearcano/logosforge-whiteboard-shared-ui`
- `fopearcano/logosforge-pro-shared-ui`
- `fopearcano/logosforge-desktop-pro`
- `fopearcano/logosforge-web`
- `fopearcano/logosforge-web-pro`

Architecture/control repo:

- `fopearcano/logosforge-architecture`

## Task

Before editing anything, decide which repo owns the requested change.

Do not implement yet.

Answer with:

1. Change summary.
2. Correct target repo.
3. Why that repo owns the change.
4. Repos that must not be touched.
5. Whether this is:
   - core/backend
   - current Free Desktop UI/app
   - future shared UI
   - future Pro
   - future Web
   - architecture/docs
6. Whether the change should be implemented now or deferred.
7. If implementation should happen now, give the exact next Claude Code prompt to run in the correct repo.

## Ownership rules

- Python/core/API/data logic belongs in `fopearcano/storyplanner`.
- Current Free Desktop app/UI work belongs in `fopearcano/logosforge-desktop`.
- Architecture docs/prompts/roadmap belong in `fopearcano/logosforge-architecture`.
- Shared contracts belong in `fopearcano/logosforge-ui-contracts`, but only when extraction actually starts.
- Free shared UI belongs in `fopearcano/logosforge-whiteboard-shared-ui`, but extraction is deferred until `logosforge-desktop` UI stabilizes.
- Pro shared UI belongs in `fopearcano/logosforge-pro-shared-ui`, but Pro is deferred.
- Pro Desktop belongs in `fopearcano/logosforge-desktop-pro`, but Pro is deferred.
- Free Web belongs in `fopearcano/logosforge-web`, but Web is deferred.
- Pro Web belongs in `fopearcano/logosforge-web-pro`, but Web Pro is deferred.

## Current roadmap decision

Improve `logosforge-desktop` first. Extract shared UI later.

Do not propose shared UI extraction unless the user explicitly asks for extraction or the existing Free Desktop UI is stable enough to extract.
