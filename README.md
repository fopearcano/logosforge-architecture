# LogosForge Architecture

Control and map repository for the **LogosForge** multi-repo ecosystem.

> **⚠️ This repository contains no application code.**
> No Python core, no React components, no Electron code, no web app code, no
> backend services. This repo owns architecture documentation, repository
> rules, Claude Code workflow protocols, and reusable prompts — nothing else.

## Current state — read this first

LogosForge is in **alpha**. Only two repositories contain real application
code:

- **`fopearcano/storyplanner`** — the existing **Python core + Python app**.
  Canonical source of truth for the core.
- **`fopearcano/logosforge-desktop`** — the existing **Free Whiteboard
  Electron alpha**. The current working Free desktop app, which **owns its
  own working UI** until a shared UI package is actually ready.

Every other product repository exists only as a **future scaffold /
placeholder** with no real code: `logosforge-ui-contracts`,
`logosforge-whiteboard-shared-ui`, `logosforge-pro-shared-ui`,
`logosforge-desktop-pro`, `logosforge-web`, `logosforge-web-pro`.

Shared contracts, shared UI consumption, and the Pro/Web apps are **future
plans, not active workflows**. Nothing currently integrates with anything.
See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the current-reality
map and [`docs/ROADMAP.md`](docs/ROADMAP.md) for the phases.

**Phase 2 decision (2026-06-12):** improve the desktop alpha **directly**;
shared-UI extraction is **deferred** (Phases 3–4 dormant). Rationale and
re-evaluation triggers: [`docs/ROADMAP.md`](docs/ROADMAP.md).

## Purpose

This repo is the single source of truth for:

- **Architecture documentation** — current reality and target architecture
  ([`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)).
- **Repository maps and responsibility boundaries** — which repo owns what,
  what each repo must never contain, and which repos are real today
  ([`docs/REPO_MAP.md`](docs/REPO_MAP.md), [`docs/OWNERSHIP_RULES.md`](docs/OWNERSHIP_RULES.md)).
- **Claude Code rules and workflow protocols** — how to make changes safely
  without leaking responsibilities between repos or building in the wrong
  layer ([`docs/CLAUDE_CODE_WORKFLOW.md`](docs/CLAUDE_CODE_WORKFLOW.md),
  [`docs/CHANGE_PROTOCOL.md`](docs/CHANGE_PROTOCOL.md)).
- **Reusable templates and prompts** — ready-to-copy `CLAUDE.md` files for
  every repo ([`repo-templates/`](repo-templates/)) and phase-gated setup
  prompts for the future repos ([`prompts/`](prompts/)).

When the architecture changes, this repo changes first. Every other repo
follows it.

## Repo map

| Repo | Status | Product / layer | Role |
| --- | --- | --- | --- |
| [`fopearcano/storyplanner`](https://github.com/fopearcano/storyplanner) | **Real alpha** | LogosForge Core | Existing Python core + Python app; canonical source of truth |
| [`fopearcano/logosforge-desktop`](https://github.com/fopearcano/logosforge-desktop) | **Real alpha** | LogosForge Whiteboard Desktop | Free Whiteboard Electron alpha; currently owns its own working UI |
| [`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture) | Control | LogosForge Architecture | This repo: repo map, rules, prompts, roadmap |
| [`fopearcano/logosforge-ui-contracts`](https://github.com/fopearcano/logosforge-ui-contracts) | Future scaffold | LogosForge Shared Contracts | Future shared TypeScript contracts (API types, document models, command/event names) |
| [`fopearcano/logosforge-whiteboard-shared-ui`](https://github.com/fopearcano/logosforge-whiteboard-shared-ui) | Future scaffold | LogosForge Whiteboard Shared UI | Future shared React UI package for the Free/Whiteboard line |
| [`fopearcano/logosforge-pro-shared-ui`](https://github.com/fopearcano/logosforge-pro-shared-ui) | Future scaffold | LogosForge Pro Shared UI | Future shared React UI package for the Pro/Studio line |
| [`fopearcano/logosforge-desktop-pro`](https://github.com/fopearcano/logosforge-desktop-pro) | Future scaffold | LogosForge Studio Desktop | Future Pro Electron desktop app, to be built over the Python core |
| [`fopearcano/logosforge-web`](https://github.com/fopearcano/logosforge-web) | Future scaffold | LogosForge Whiteboard Web | Future Free web app |
| [`fopearcano/logosforge-web-pro`](https://github.com/fopearcano/logosforge-web-pro) | Future scaffold | LogosForge Studio Web | Future Pro web app |

Full per-repo ownership details: [`docs/REPO_MAP.md`](docs/REPO_MAP.md).

## Product lines

```txt
Free line = LogosForge Whiteboard
Pro line = LogosForge Studio
```

| Line | Product name | Repos |
| --- | --- | --- |
| **Free** | LogosForge Whiteboard | `logosforge-desktop` (**real alpha**), `logosforge-whiteboard-shared-ui` (future), `logosforge-web` (future) |
| **Pro** | LogosForge Studio | `logosforge-pro-shared-ui` (future), `logosforge-desktop-pro` (future), `logosforge-web-pro` (future) |

The Free line ships today as the Electron alpha. The Pro line is entirely
future. Both lines sit (and will sit) on the same core (`storyplanner`); the
shared contracts layer is a future scaffold. The two lines are deliberately
**not** forced into a single visual design system. See
[`docs/PRODUCT_LINES.md`](docs/PRODUCT_LINES.md).

## Safe Claude Code workflow

The core rule of the ecosystem:

```txt
One repo = one responsibility.
A change belongs to the lowest shared layer that needs it.
```

Today that resolves to three real destinations: core/backend work →
`storyplanner`; the Free desktop app **and its current UI** →
`logosforge-desktop`; docs/rules/prompts → this repo. **Never start work in
a future scaffold repo** unless the roadmap phase for it has explicitly
begun.

- Workflow with worked examples: [`docs/CLAUDE_CODE_WORKFLOW.md`](docs/CLAUDE_CODE_WORKFLOW.md)
- Decision protocol before any edit: [`docs/CHANGE_PROTOCOL.md`](docs/CHANGE_PROTOCOL.md)
- Ownership rules: [`docs/OWNERSHIP_RULES.md`](docs/OWNERSHIP_RULES.md)
- Allowed/forbidden dependency directions: [`docs/DEPENDENCY_POLICY.md`](docs/DEPENDENCY_POLICY.md)

## What's in this repo

```txt
README.md            This file
CLAUDE.md            Claude Code rules for this repo itself
docs/                Architecture documentation (source of truth)
repo-templates/      CLAUDE.md + README notes to copy into each ecosystem repo
prompts/             Reusable, phase-gated Claude Code prompts
```

## Documentation index

| Document | Contents |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Current reality and target architecture, with diagrams |
| [`docs/REPO_MAP.md`](docs/REPO_MAP.md) | Per-repo table: status, owns, must not own, depends on, used by, update when |
| [`docs/OWNERSHIP_RULES.md`](docs/OWNERSHIP_RULES.md) | One repo = one responsibility — routing rules for every kind of change |
| [`docs/CLAUDE_CODE_WORKFLOW.md`](docs/CLAUDE_CODE_WORKFLOW.md) | Small / shared / core change workflows, with worked examples |
| [`docs/CHANGE_PROTOCOL.md`](docs/CHANGE_PROTOCOL.md) | Questions Claude must answer before editing anything |
| [`docs/DEPENDENCY_POLICY.md`](docs/DEPENDENCY_POLICY.md) | Allowed and forbidden dependency directions |
| [`docs/PRODUCT_LINES.md`](docs/PRODUCT_LINES.md) | Free/Whiteboard vs Pro/Studio |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Phases 0–6, from the current alpha to the full ecosystem |
| [`docs/SETUP_CHECKLIST.md`](docs/SETUP_CHECKLIST.md) | Phase-gated setup checklist |

## Templates and prompts

- [`repo-templates/<repo>/CLAUDE.md`](repo-templates/) — copy into the root of
  the matching repo so Claude Code knows that repo's boundaries and status.
  The scaffold repos' templates exist precisely to **stop premature building**.
- [`repo-templates/<repo>/README_ARCHITECTURE_NOTE.md`](repo-templates/) —
  paste into the matching repo's `README.md`.
- [`prompts/00-global-context.md`](prompts/00-global-context.md) — paste at
  the start of any LogosForge Claude Code session, in any repo.
- [`prompts/01-…08-*.md`](prompts/) — self-contained setup/integration
  prompts. Each is **phase-gated**: it states which roadmap phase must have
  begun before it may run.
