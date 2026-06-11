# LogosForge — Ownership Rules

## The rule

```txt
One repo = one responsibility.
A change belongs to the lowest shared layer that needs it.
```

Every repository in the LogosForge ecosystem has exactly one responsibility,
and every change has exactly one home. "Lowest shared layer" means: put the
change in the most widely shared repo that actually needs it — and no lower.
If only one app needs it, it goes in that app. If both apps of a product line
need it, it goes in that line's shared UI package. If every frontend needs
it, it goes in the contracts. If it is behavior or data, it goes in the core.

## The rules

- **Python/core/API logic belongs in `storyplanner`.**
  All behavior, data models, PSYKE logic, assistant logic, import/export, and
  the API layer. If it decides what the product *does*, it lives here.

- **Shared TS contracts belong in `logosforge-ui-contracts`.**
  API types, project/document models, scene/outline/PSYKE types, command
  names, event names. If two frontends need to agree on a shape or a name, it
  lives here.

- **Free visual UI belongs in `logosforge-whiteboard-shared-ui`.**
  The simple writing UI, Whiteboard shell, minimal outline, minimal PSYKE
  access, and the Free visual identity. If both Free apps render it, it lives
  here.

- **Pro visual UI belongs in `logosforge-pro-shared-ui`.**
  The advanced Studio UI, dockable workspace, advanced PSYKE, graph/mind-map
  panels, timeline panels, and the Pro visual identity. If both Pro apps
  render it, it lives here.

- **Free desktop-specific behavior belongs in `logosforge-desktop`.**
  Electron wiring, local file behavior, native menus, packaging — for the
  Free app only.

- **Pro desktop-specific behavior belongs in `logosforge-desktop-pro`.**
  Electron wiring, local AI integration, local Whisper buffering, native
  menus, packaging — for the Pro app only.

- **Free web-specific behavior belongs in `logosforge-web`.**
  Web routing, future auth/cloud storage, web deployment — for the Free app
  only.

- **Pro web-specific behavior belongs in `logosforge-web-pro`.**
  Future auth/cloud sync, remote AI services, web deployment — for the Pro
  app only.

- **Architecture docs/prompts belong in `logosforge-architecture`.**
  The repo map, rules, workflows, templates, and prompts. Never app code.

## Applying "lowest shared layer" — examples

| Change | Needed by | Lowest shared layer |
| --- | --- | --- |
| New PSYKE element type (behavior + data) | Everything | `storyplanner`, then `logosforge-ui-contracts`, then UI layers |
| New event name both Pro apps listen for | Both Pro apps + core | `logosforge-ui-contracts` (name/type) — emitted by `storyplanner` |
| Redesigned outline panel for the Free line | Both Free apps | `logosforge-whiteboard-shared-ui` |
| Dockable panel snapping in Studio | Both Pro apps | `logosforge-pro-shared-ui` |
| Fix a file-save dialog bug in the Free desktop app | One app | `logosforge-desktop` |
| Whisper buffer size tuning | Pro desktop only | `logosforge-desktop-pro` |
| New "how we work" rule for Claude Code | Humans + Claude | `logosforge-architecture` |

## Corollaries

- A change that lands in the wrong layer is a defect even if it works.
  Duplicated UI in an app repo, frontend types redefined outside the
  contracts, or logic implemented in a frontend instead of the core must be
  moved, not tolerated.
- No repo may reach into another repo's responsibility "just this once."
  If the right repo doesn't have what you need, change the right repo first.
- When in doubt, consult [`REPO_MAP.md`](REPO_MAP.md) and run the
  [`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md) questions before editing.
