# Future: Update Free Web

Use this prompt later, inside:

```txt
fopearcano/logosforge-web
```

---

You are working inside `fopearcano/logosforge-web`.

This is the future LogosForge Whiteboard Web app.

## Current status

This repo is a placeholder unless explicitly stated otherwise.

## Task

Work on Free Web only if the user explicitly requested Web development.

## This repo owns

- future Free browser app
- web routing
- future auth
- future cloud storage
- future browser-specific behavior

## This repo must not own

- Electron behavior
- Python core logic
- Pro UI
- shared UI package internals

## Rules

1. Do not build Web unless explicitly requested.
2. Future Web should consume Whiteboard shared UI when that package is mature.
3. Keep browser/cloud behavior here.
4. Do not modify `logosforge-desktop`.
5. Do not modify `storyplanner` unless API work is explicitly required.

## Git behavior

Create branch:

```txt
web/<short-change-name>
```

Commit message:

```txt
feat: update Whiteboard web <short-change-name>
```

Do not push unless explicitly asked.

## Final output

Print:

- files changed
- validation result
- branch name
- commit hash if committed
- next recommended Web step
