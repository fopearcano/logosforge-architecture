# Future: Extract Free / Whiteboard Shared UI

Use this prompt only later, inside:

```txt
fopearcano/logosforge-whiteboard-shared-ui
```

---

You are working inside `fopearcano/logosforge-whiteboard-shared-ui`.

This repo is the future shared React UI package for the Free/Whiteboard product line.

## Important roadmap rule

Do not use this repo for active work unless the existing `logosforge-desktop` UI is stable enough to extract or the user explicitly requests extraction.

## Task

Extract or build reusable presentational Free/Whiteboard UI components.

## This repo owns

- future Free/Whiteboard presentational React components
- reusable writing UI components
- reusable simple outline UI
- reusable minimal PSYKE UI
- reusable Whiteboard visual tokens
- UI-only component props

## This repo must not own

- Electron behavior
- file open/save
- backend calls
- Python logic
- cloud/auth/web routing
- Pro/Studio UI
- app-specific state management

## Rules

1. Components must be presentational and controlled by props.
2. Parent apps own persistence, backend calls and platform behavior.
3. Do not import Electron.
4. Do not import Python/backend code.
5. Do not create Pro/HUD/dockable Studio UI here.
6. Do not integrate into `logosforge-desktop` in the same step unless explicitly requested.
7. Preserve the existing Free Desktop behavior as source inspiration, not as something to break.

## Git behavior

Create branch:

```txt
ui/<short-change-name>
```

Commit message:

```txt
feat: update Whiteboard shared UI <short-change-name>
```

Do not push unless explicitly asked.

## Final output

Print:

- components created/changed
- whether API is stable
- validation result
- branch name
- commit hash if committed
- whether desktop integration is now safe
