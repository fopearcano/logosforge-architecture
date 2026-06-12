# Future: Update Pro Web

Use this prompt later, inside:

```txt
fopearcano/logosforge-web-pro
```

---

You are working inside `fopearcano/logosforge-web-pro`.

This is the future LogosForge Studio Web app.

## Current status

This repo is a placeholder unless explicitly stated otherwise.

## Task

Work on Pro Web only if the user explicitly requested Pro Web development.

## This repo owns

- future Pro browser app
- future Studio cloud behavior
- future auth/sync
- future remote AI service integration
- future browser-specific Pro workflow

## This repo must not own

- Electron behavior
- Python core implementation
- Free Whiteboard UI
- Pro shared UI internals

## Rules

1. Do not build Pro Web unless explicitly requested.
2. Future Pro Web should consume Pro shared UI when mature.
3. Keep cloud/browser behavior here.
4. Do not modify desktop repos.
5. Do not modify `storyplanner` unless API work is explicitly required.

## Git behavior

Create branch:

```txt
web-pro/<short-change-name>
```

Commit message:

```txt
feat: update Studio web <short-change-name>
```

Do not push unless explicitly asked.

## Final output

Print:

- files changed
- validation result
- branch name
- commit hash if committed
- next recommended Pro Web step
