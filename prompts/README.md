# LogosForge Claude Code Prompts

This folder contains reusable Claude Code prompts for the LogosForge multi-repo workflow.

## Start here

Use:

```txt
00-change-router.md
```

when you are not sure which repository should own a change.

## Current active development default

Most active product work should happen in:

```txt
fopearcano/logosforge-desktop
```

because the current roadmap decision is:

```txt
Improve the existing Free Desktop alpha first.
Extract shared UI later.
```

## Prompt list

```txt
00-change-router.md
10-update-core-storyplanner.md
20-update-free-desktop.md
30-extract-free-shared-ui-later.md
40-update-shared-contracts-later.md
50-update-pro-desktop-later.md
60-update-free-web-later.md
70-update-pro-web-later.md
80-update-architecture.md
```

## Repo cheat sheet

```txt
Need to change Python/core/API?
→ storyplanner

Need to improve current Free Desktop UI/app?
→ logosforge-desktop

Need to document repo rules/roadmap/prompts?
→ logosforge-architecture

Need shared TS types later?
→ logosforge-ui-contracts

Need reusable Free UI later?
→ logosforge-whiteboard-shared-ui

Need reusable Pro UI later?
→ logosforge-pro-shared-ui

Need Pro Desktop later?
→ logosforge-desktop-pro

Need Free Web later?
→ logosforge-web

Need Pro Web later?
→ logosforge-web-pro
```
