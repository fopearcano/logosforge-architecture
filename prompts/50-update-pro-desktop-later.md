# Future: Update Pro Desktop

Use this prompt later, inside:

```txt
fopearcano/logosforge-desktop-pro
```

---

You are working inside `fopearcano/logosforge-desktop-pro`.

This is the future LogosForge Studio Desktop app.

## Current status

This repo is a placeholder unless explicitly stated otherwise.

## Task

Work on Pro Desktop only if the user explicitly requested Pro Desktop development.

## This repo owns

- future Pro Electron desktop app
- future Studio workspace integration
- future local AI/Whisper desktop integration
- future native desktop behavior for Pro

## This repo must not own

- Python core logic
- Free Desktop app behavior
- Free shared UI
- Pro shared UI package internals
- Web/cloud behavior

## Rules

1. Do not start Pro implementation unless explicitly requested.
2. Build over `storyplanner` core/API when ready.
3. Use Pro shared UI later when mature.
4. Do not copy Free Desktop blindly unless requested.
5. Keep Pro visually and structurally distinct from Free Whiteboard.

## Git behavior

Create branch:

```txt
desktop-pro/<short-change-name>
```

Commit message:

```txt
feat: update Studio desktop <short-change-name>
```

Do not push unless explicitly asked.

## Final output

Print:

- files changed
- whether repo was placeholder or already had code
- validation result
- branch name
- commit hash if committed
- next recommended Pro step
