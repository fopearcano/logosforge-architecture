# Update Python Core / API / Data Logic

Use this prompt inside:

```txt
fopearcano/storyplanner
```

---

You are working inside `fopearcano/storyplanner`.

This is the canonical LogosForge Python core and existing Python app.

## Task

Implement the requested core/backend change.

## This repo owns

- Python core logic
- project logic
- data models
- scene/character/place/note logic
- PSYKE logic
- assistant logic
- import/export logic
- Python API/backend behavior

## This repo must not own

- React shared UI
- Electron packaging
- Web app routing/auth/cloud behavior
- Pro/Desktop/Web visual UI
- architecture control docs except local repo notes

## Current architecture decision

Improve `logosforge-desktop` first. Extract shared UI later.

## Rules

1. Do not touch frontend repos.
2. Do not redesign the UI.
3. Do not change Electron code.
4. Keep changes focused on the requested core/API behavior.
5. If the change affects frontend API shape, document the changed API clearly.
6. If TypeScript contracts are needed later, note it as future work but do not create them here unless explicitly requested.
7. Preserve existing app behavior unless the requested change requires it.

## Before implementing

- Inspect current structure.
- Identify relevant modules/files.
- Explain the minimal change plan.

## After implementing

- Run available tests/type checks.
- Run the app validation command if present.
- Report files changed.
- Report any migration/API implications.

## Git behavior

Create branch:

```txt
core/<short-change-name>
```

Commit message:

```txt
feat: update LogosForge core <short-change-name>
```

Do not push unless explicitly asked.

## Final output

Print:

- files changed
- what core behavior changed
- validation result
- branch name
- commit hash if committed
- whether frontend/contracts updates are needed later
