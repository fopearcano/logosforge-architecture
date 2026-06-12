# LogosForge — Global Architecture

LogosForge is a writing/story-planning product family planned as a multi-repo
ecosystem with strict layer boundaries. This document shows two views and
they must never be confused:

1. **Current reality** — what actually exists today (alpha).
2. **Target architecture** — where the ecosystem is heading.

Only the current-reality repos contain real code. Everything else is a
future scaffold: an empty placeholder repo that must not be built out until
its roadmap phase begins ([`ROADMAP.md`](ROADMAP.md)).

## Current reality (alpha)

```txt
LOGOSFORGE CURRENT REALITY

REAL ALPHA
├─ fopearcano/storyplanner
│  └─ Python core + existing Python app
│
└─ fopearcano/logosforge-desktop
   └─ Free Whiteboard Electron alpha


ARCHITECTURE / CONTROL
└─ fopearcano/logosforge-architecture
   └─ repo map, rules, prompts, roadmap


FUTURE SCAFFOLDS
├─ fopearcano/logosforge-ui-contracts
│  └─ future shared TypeScript contracts
│
├─ fopearcano/logosforge-whiteboard-shared-ui
│  └─ future Free/Whiteboard shared React UI
│
├─ fopearcano/logosforge-pro-shared-ui
│  └─ future Pro/Studio shared React UI
│
├─ fopearcano/logosforge-desktop-pro
│  └─ future Pro desktop app
│
├─ fopearcano/logosforge-web
│  └─ future Free web app
│
└─ fopearcano/logosforge-web-pro
   └─ future Pro web app
```

What this means in practice:

- **`storyplanner`** is the canonical Python core **and** an existing Python
  app. It owns Python logic, data models, project logic, PSYKE logic,
  assistant logic, import/export logic, and API/backend logic.
- **`logosforge-desktop`** is the current working Free desktop app. It owns
  its current Electron behavior **and the current working Free Whiteboard
  UI** — and keeps owning that UI until a shared UI package is actually
  ready.
- **No shared packages, contracts, or integrations exist yet.** There is no
  contracts versioning, no shared UI consumption, no cross-repo package
  dependency in operation. Those are future plans.
- The six scaffold repos contain no real application code and must stay that
  way until their roadmap phase begins.

## Target architecture (planned)

The diagram below is the **end-state vision**, kept here so every future
repo's boundaries are already defined. In this picture, only `storyplanner`
and `logosforge-desktop` are real today; every other node is a future
scaffold, and every arrow into or out of a scaffold is a future integration.

```txt
LOGOSFORGE ECOSYSTEM

CONTROL / MAP
└─ fopearcano/logosforge-architecture
   ├─ architecture docs
   ├─ repo rules
   ├─ Claude Code workflow
   └─ reusable prompts


CORE
└─ fopearcano/storyplanner
   ├─ Python core
   ├─ project logic
   ├─ data models
   ├─ PSYKE logic
   ├─ assistant logic
   ├─ import/export logic
   └─ API layer


SHARED LANGUAGE
└─ fopearcano/logosforge-ui-contracts
   ├─ TypeScript types
   ├─ API contracts
   ├─ project/document models
   ├─ scene/outline/PSYKE types
   ├─ commands
   └─ events


FREE / WHITEBOARD LINE
├─ fopearcano/logosforge-whiteboard-shared-ui
│  ├─ simple writing UI
│  ├─ Whiteboard shell
│  ├─ minimal outline
│  ├─ minimal PSYKE access
│  └─ Free visual identity
│
├─ fopearcano/logosforge-desktop
│  ├─ Electron desktop app
│  ├─ local file behavior
│  ├─ native menus
│  └─ consumes Whiteboard shared UI
│
└─ fopearcano/logosforge-web
   ├─ browser/cloud app
   ├─ web routing
   ├─ future auth/cloud storage
   └─ consumes Whiteboard shared UI


PRO / STUDIO LINE
├─ fopearcano/logosforge-pro-shared-ui
│  ├─ advanced Studio UI
│  ├─ dockable workspace
│  ├─ advanced PSYKE
│  ├─ graph/mind-map panels
│  ├─ timeline panels
│  └─ Pro visual identity
│
├─ fopearcano/logosforge-desktop-pro
│  ├─ Electron desktop app
│  ├─ local AI integration
│  ├─ local Whisper buffering
│  ├─ native menus
│  └─ consumes Pro shared UI
│
└─ fopearcano/logosforge-web-pro
   ├─ browser/cloud app
   ├─ future auth/cloud sync
   ├─ remote AI services
   └─ consumes Pro shared UI
```

## The layers

### Control / Map — `fopearcano/logosforge-architecture`

This repo. Architecture docs, repo rules, the Claude Code workflow, and
reusable prompts. It contains **no app code** and has **no runtime
dependency** on anything.

### Core — `fopearcano/storyplanner` — REAL ALPHA

The canonical Python core and existing Python app: project logic, data
models, PSYKE logic, assistant logic, import/export logic, and API/backend
logic. The core knows nothing about any frontend — it has **no frontend
dependency, ever**. In the target architecture, every product is built over
this core through its API layer.

### Shared language — `fopearcano/logosforge-ui-contracts` — FUTURE SCAFFOLD

The planned TypeScript contracts package that will mirror the `storyplanner`
API: API types, document models, scene/outline/PSYKE types, command and
event names. **Nothing is built here yet** — no contracts exist, and nothing
consumes them.

### Free / Whiteboard line

The Free product is **LogosForge Whiteboard**.

- `logosforge-desktop` — **REAL ALPHA.** The current working Free Electron
  desktop app. Today it owns its Electron behavior **and** the working Free
  Whiteboard UI. In the target architecture it would consume the shared
  Whiteboard UI package — that integration does not exist yet and only
  happens after the shared package is real and mature.
- `logosforge-whiteboard-shared-ui` — **FUTURE SCAFFOLD.** The planned shared
  React UI for the Free line (simple writing UI, Whiteboard shell, minimal
  outline, minimal PSYKE access, Free visual identity). The Phase 2 decision
  (2026-06-12) **deferred extraction** — the alpha is improved directly until
  a re-evaluation trigger in [`ROADMAP.md`](ROADMAP.md) fires.
- `logosforge-web` — **FUTURE SCAFFOLD.** The planned Free web app.

### Pro / Studio line — ENTIRELY FUTURE

The Pro product is **LogosForge Studio**. No Pro code exists yet.

- `logosforge-pro-shared-ui` — **FUTURE SCAFFOLD.** Planned shared Studio UI:
  dockable workspace, advanced PSYKE, graph/mind-map panels, timeline panels,
  Pro visual identity.
- `logosforge-desktop-pro` — **FUTURE SCAFFOLD.** Planned Pro Electron app,
  to be built over the Python core (local AI integration, local Whisper
  buffering).
- `logosforge-web-pro` — **FUTURE SCAFFOLD.** Planned Pro web app (future
  auth/cloud sync, remote AI services).

## How a change flows

**Today (alpha):** there are only three destinations.

```txt
core / backend / data / PSYKE / assistant / import-export  ->  storyplanner
Free desktop app behavior AND its current UI               ->  logosforge-desktop
docs / rules / prompts / roadmap                           ->  logosforge-architecture
```

A change that seems to belong to any other repo is **premature** — stop and
check [`ROADMAP.md`](ROADMAP.md) and [`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md).

**Target state (future):** once the shared layers exist, changes will flow
strictly downstream, from the most-shared layer to the apps:

```txt
storyplanner (core/API)
   └─> logosforge-ui-contracts (types for the new API surface)
        └─> shared UI packages (whiteboard-shared-ui / pro-shared-ui)
             └─> apps (desktop / desktop-pro / web / web-pro)
```

That cascade activates layer by layer as the roadmap phases complete. It is
documented now so the boundaries are ready — not because it is running.

## Related documents

- Per-repo ownership table: [`REPO_MAP.md`](REPO_MAP.md)
- Decision protocol before any edit: [`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md)
- Build-out plan: [`ROADMAP.md`](ROADMAP.md)
- Setup checklist: [`SETUP_CHECKLIST.md`](SETUP_CHECKLIST.md)
