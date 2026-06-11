# LogosForge — Product Lines

```txt
Free line = LogosForge Whiteboard
Pro line = LogosForge Studio
```

Two product lines, one core. Both are built over `storyplanner` and speak the
shared language of `logosforge-ui-contracts` — but each line has its own
shared UI package, its own apps, and its own identity.

## Free line — LogosForge Whiteboard

| | |
| --- | --- |
| Shared UI | `fopearcano/logosforge-whiteboard-shared-ui` |
| Desktop app | `fopearcano/logosforge-desktop` (existing Electron app) |
| Web app | `fopearcano/logosforge-web` (future) |

**Whiteboard can be simple — and stylistically different from Pro.** It is
the approachable, low-friction product: a simple writing UI, the Whiteboard
shell, a minimal outline, and minimal PSYKE access. Its visual identity is
its own. Simplicity here is a feature, not a budget version of Studio:
features are deliberately minimal, and "it would be easy to add" is not a
reason to add it.

## Pro line — LogosForge Studio

| | |
| --- | --- |
| Shared UI | `fopearcano/logosforge-pro-shared-ui` |
| Desktop app | `fopearcano/logosforge-desktop-pro` (built over the Python core) |
| Web app | `fopearcano/logosforge-web-pro` (future) |

**Studio can be rich, dockable, cinematic/HUD-like, graph-based, and
advanced.** It is the power product: a dockable workspace, advanced PSYKE,
graph/mind-map panels, timeline panels, local AI integration on desktop, and
remote AI services on web. Its visual identity is free to be dense and
dramatic in ways Whiteboard never will be.

## The separation rule

**Do not force a single visual design system across Free and Pro.**

- The two lines do not share UI code: `Free UI importing Pro UI` and
  `Pro UI importing Free UI` are forbidden dependencies
  ([`DEPENDENCY_POLICY.md`](DEPENDENCY_POLICY.md)).
- No shared component library, theme package, or design-token system spans
  both lines. Each line evolves its visual identity independently, inside its
  own shared UI package.
- Apparent duplication between the lines (e.g., both have *some* outline UI)
  is intentional and acceptable. The minimal outline in Whiteboard and the
  advanced outline in Studio are different products' features, not one
  component to unify.

## What the lines DO share

Exactly two things — and only these:

1. **The core**: `storyplanner`. All behavior, data models, PSYKE logic,
   assistant logic, and import/export, exposed through the API layer.
2. **The contracts**: `logosforge-ui-contracts`. The types, document models,
   command names, and event names every frontend uses to talk to the core.

If Free and Pro both need something, it goes into one of those two layers
(behavior → core; shape/name → contracts) — never into a cross-line UI
dependency.
