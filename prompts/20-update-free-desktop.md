# Update Current Free Desktop App / UI

Use this prompt inside:

```txt
fopearcano/logosforge-desktop
```

---

You are working inside `fopearcano/logosforge-desktop`.

This is the current active LogosForge Free Whiteboard Electron alpha.

## Task

Improve the existing Free Desktop app directly.

## Important

Do not extract shared UI yet.
Do not integrate placeholder shared UI packages.
Do not build Pro.
Do not build Web.
Do not touch `storyplanner` unless strictly necessary.

## This repo owns

- current Free Desktop UI
- Electron app behavior
- renderer behavior
- local desktop behavior
- file open/save dialogs
- native menus
- current Whiteboard writing interface
- current app layout and usability

## This repo must not own

- Python core logic
- future Pro app logic
- future Web app logic
- architecture docs beyond local notes
- shared UI extraction unless explicitly requested

## Current roadmap decision

Improve first, extract later.

## Rules

1. Preserve the working Electron alpha.
2. Do not rewrite the whole app.
3. Make the smallest useful change.
4. Keep file open/save behavior intact.
5. Keep current editor behavior intact unless the task is specifically about the editor.
6. Do not add dependencies unless necessary.
7. Do not introduce shared UI packages yet.
8. Do not create Pro/Web features here.

## Before implementing

- Inspect current structure.
- Identify the smallest safe implementation path.
- List likely files to change.

## Focus areas may include

- editor/writing surface
- layout
- top bar
- menu behavior
- mode switching
- save/dirty state
- project/document handling
- outline/sidebar
- assistant entry point
- visual polish
- stability

## Git behavior

Create branch:

```txt
desktop/<short-change-name>
```

Commit message:

```txt
feat: improve Whiteboard desktop <short-change-name>
```

Do not push unless explicitly asked.

## Final output

Print:

- files changed
- behavior preserved
- behavior changed
- validation result
- branch name
- commit hash if committed
- next safe improvement step
