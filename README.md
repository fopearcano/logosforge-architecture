# LogosForge Architecture

Control and map repository for the **LogosForge** multi-repo ecosystem.

> **⚠️ This repository contains no application code.**
> No Python core, no React components, no Electron code, no web app code, no
> backend services. This repo owns architecture documentation, repository
> rules, Claude Code workflow protocols, and reusable prompts — nothing else.
> If you are looking for the product, you are in the wrong repo: see the
> [repo map](#repo-map) below.

## Purpose

LogosForge is split across nine repositories: one Python core, one shared
contracts package, two shared UI packages, four applications, and this
control repository. This repo is the single source of truth for:

- **Architecture documentation** — how the ecosystem fits together
  ([`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)).
- **Repository maps and responsibility boundaries** — which repo owns what,
  and what each repo must never contain
  ([`docs/REPO_MAP.md`](docs/REPO_MAP.md), [`docs/OWNERSHIP_RULES.md`](docs/OWNERSHIP_RULES.md)).
- **Claude Code rules and workflow protocols** — how to make changes safely
  across multiple repositories without leaking responsibilities between them
  ([`docs/CLAUDE_CODE_WORKFLOW.md`](docs/CLAUDE_CODE_WORKFLOW.md),
  [`docs/CHANGE_PROTOCOL.md`](docs/CHANGE_PROTOCOL.md)).
- **Reusable templates and prompts** — ready-to-copy `CLAUDE.md` files for
  every repo ([`repo-templates/`](repo-templates/)) and self-contained setup
  and integration prompts ([`prompts/`](prompts/)).

When the architecture changes, this repo changes first. Every other repo
follows it.

## Repo map

| Repo | Product / layer | Role |
| --- | --- | --- |
| [`fopearcano/storyplanner`](https://github.com/fopearcano/storyplanner) | LogosForge Core | Canonical Python core / source of truth |
| [`fopearcano/logosforge-ui-contracts`](https://github.com/fopearcano/logosforge-ui-contracts) | LogosForge Shared Contracts | Shared TypeScript contracts: API types, document models, command names, event names |
| [`fopearcano/logosforge-whiteboard-shared-ui`](https://github.com/fopearcano/logosforge-whiteboard-shared-ui) | LogosForge Whiteboard Shared UI | Shared UI package for Free/Whiteboard Desktop and Web |
| [`fopearcano/logosforge-pro-shared-ui`](https://github.com/fopearcano/logosforge-pro-shared-ui) | LogosForge Pro Shared UI | Shared UI package for Pro/Studio Desktop and Web |
| [`fopearcano/logosforge-desktop`](https://github.com/fopearcano/logosforge-desktop) | LogosForge Whiteboard Desktop | Existing Free Electron desktop app |
| [`fopearcano/logosforge-desktop-pro`](https://github.com/fopearcano/logosforge-desktop-pro) | LogosForge Studio Desktop | Pro Electron desktop app built over the Python core |
| [`fopearcano/logosforge-web`](https://github.com/fopearcano/logosforge-web) | LogosForge Whiteboard Web | Future Free web app |
| [`fopearcano/logosforge-web-pro`](https://github.com/fopearcano/logosforge-web-pro) | LogosForge Studio Web | Future Pro web app |
| [`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture) | LogosForge Architecture | This repo: architecture docs, repo rules, workflows, prompts |

Full per-repo ownership details: [`docs/REPO_MAP.md`](docs/REPO_MAP.md).

## Product lines

```txt
Free line = LogosForge Whiteboard
Pro line = LogosForge Studio
```

| Line | Product name | Repos |
| --- | --- | --- |
| **Free** | LogosForge Whiteboard | `logosforge-whiteboard-shared-ui`, `logosforge-desktop`, `logosforge-web` |
| **Pro** | LogosForge Studio | `logosforge-pro-shared-ui`, `logosforge-desktop-pro`, `logosforge-web-pro` |

Both lines sit on the same core (`storyplanner`) and the same shared language
(`logosforge-ui-contracts`), but they are deliberately **not** forced into a
single visual design system. Free/Whiteboard stays simple; Pro/Studio is
rich, dockable, and advanced. See [`docs/PRODUCT_LINES.md`](docs/PRODUCT_LINES.md).

## Safe Claude Code workflow

The core rule of the ecosystem:

```txt
One repo = one responsibility.
A change belongs to the lowest shared layer that needs it.
```

Before editing anything, answer the change-protocol questions (What layer
owns this change? Does it affect core logic? Shared contracts? Free UI?
Pro UI? Desktop-specific behavior? Web-specific behavior?), then open **only**
the repos that own the change — shared layers first, consumers second.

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
prompts/             Reusable, self-contained Claude Code prompts
```

## Documentation index

| Document | Contents |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Global architecture and the ecosystem diagram |
| [`docs/REPO_MAP.md`](docs/REPO_MAP.md) | Per-repo table: owns, must not own, depends on, used by, update when |
| [`docs/OWNERSHIP_RULES.md`](docs/OWNERSHIP_RULES.md) | One repo = one responsibility — routing rules for every kind of change |
| [`docs/CLAUDE_CODE_WORKFLOW.md`](docs/CLAUDE_CODE_WORKFLOW.md) | Small / shared / core change workflows, with worked examples |
| [`docs/CHANGE_PROTOCOL.md`](docs/CHANGE_PROTOCOL.md) | Questions Claude must answer before editing anything |
| [`docs/DEPENDENCY_POLICY.md`](docs/DEPENDENCY_POLICY.md) | Allowed and forbidden dependency directions |
| [`docs/PRODUCT_LINES.md`](docs/PRODUCT_LINES.md) | Free/Whiteboard vs Pro/Studio |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Phased build-out plan (Phases 1–6) |
| [`docs/SETUP_CHECKLIST.md`](docs/SETUP_CHECKLIST.md) | Ecosystem setup checklist |

## Templates and prompts

- [`repo-templates/<repo>/CLAUDE.md`](repo-templates/) — copy into the root of
  the matching repo so Claude Code knows that repo's boundaries.
- [`repo-templates/<repo>/README_ARCHITECTURE_NOTE.md`](repo-templates/) —
  paste into the matching repo's `README.md`.
- [`prompts/00-global-context.md`](prompts/00-global-context.md) — paste at
  the start of any LogosForge Claude Code session, in any repo.
- [`prompts/01-…08-*.md`](prompts/) — self-contained setup/integration
  prompts, each scoped to exactly one repo.
