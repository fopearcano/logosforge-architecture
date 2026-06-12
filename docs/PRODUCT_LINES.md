# LogosForge — Product Lines

```txt
Free line = LogosForge Whiteboard
Pro line = LogosForge Studio
```

Two product lines, one core. Both are (and will be) built over
`storyplanner`. Today **only the Free line ships**, as the Electron alpha;
the Pro line is entirely future.

## Free line — LogosForge Whiteboard

| | |
| --- | --- |
| Desktop app | `fopearcano/logosforge-desktop` — **real alpha**: the current working Free desktop app, which owns its own working UI today |
| Shared UI | `fopearcano/logosforge-whiteboard-shared-ui` — **future scaffold** (extraction **deferred** by the Phase 2 decision — see [`ROADMAP.md`](ROADMAP.md)) |
| Web app | `fopearcano/logosforge-web` — **future scaffold** |

**Whiteboard can be simple — and stylistically different from Pro.** It is
the approachable, low-friction product: a simple writing UI, the Whiteboard
shell, a minimal outline, and minimal PSYKE access. Its visual identity is
its own. Simplicity here is a feature, not a budget version of Studio:
features are deliberately minimal, and "it would be easy to add" is not a
reason to add it.

## Pro line — LogosForge Studio — entirely future

| | |
| --- | --- |
| Shared UI | `fopearcano/logosforge-pro-shared-ui` — **future scaffold** (Phase 5) |
| Desktop app | `fopearcano/logosforge-desktop-pro` — **future scaffold**, to be built over the Python core (Phase 5) |
| Web app | `fopearcano/logosforge-web-pro` — **future scaffold** (Phase 6) |

**Studio can be rich, dockable, cinematic/HUD-like, graph-based, and
advanced.** It is the planned power product: a dockable workspace, advanced
PSYKE, graph/mind-map panels, timeline panels, local AI integration on
desktop, and remote AI services on web. Its visual identity will be free to
be dense and dramatic in ways Whiteboard never will be. **None of it exists
yet** — do not start Pro work before Phase 5.

## The separation rule

**Do not force a single visual design system across Free and Pro.**

- The two lines will not share UI code: `Free UI importing Pro UI` and
  `Pro UI importing Free UI` are forbidden dependencies
  ([`DEPENDENCY_POLICY.md`](DEPENDENCY_POLICY.md)).
- No shared component library, theme package, or design-token system will
  span both lines. Each line evolves its visual identity independently.
- Apparent duplication between the lines (e.g., both having *some* outline
  UI) is intentional and acceptable.

## What the lines DO share

Exactly two things — and only these:

1. **The core**: `storyplanner` *(real today)*. All behavior, data models,
   PSYKE logic, assistant logic, and import/export, exposed through the
   API/backend layer.
2. **The contracts**: `logosforge-ui-contracts` *(future scaffold)*. Once
   built (Phase 3), it becomes the shared language — the types, document
   models, command names, and event names every frontend uses to talk to the
   core. Today it contains nothing and nothing depends on it.

If Free and Pro both need something, it goes into one of those two layers
(behavior → core; shape/name → contracts, once real) — never into a
cross-line UI dependency.
