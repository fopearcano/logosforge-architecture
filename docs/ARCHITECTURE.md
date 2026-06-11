# LogosForge — Global Architecture

LogosForge is a writing/story-planning product family built as a multi-repo
ecosystem with strict layer boundaries. One Python core is the source of
truth; one TypeScript contracts package is the shared language; two product
lines (Free/Whiteboard and Pro/Studio) each have a shared UI package and two
apps (desktop and web). This repository — the architecture/control repo —
documents and governs all of it.

## Ecosystem diagram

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

This repo. It holds architecture docs, repo rules, the Claude Code workflow,
and reusable prompts. It contains **no app code** and has **no runtime
dependency** on anything. Every other repo references it as the source of
truth for boundaries and workflow.

### Core — `fopearcano/storyplanner`

The canonical Python core and single source of truth for all behavior and
data: project logic, data models, PSYKE logic, assistant logic, import/export
logic, and the API layer that frontends consume. The core knows nothing about
any frontend — it has **no frontend dependency, ever**. Both product lines,
on every platform, are built over this one core through its API.

### Shared language — `fopearcano/logosforge-ui-contracts`

The TypeScript contracts package: API request/response types, project and
document models, scene/outline/PSYKE types, command names, and event names.
It mirrors the `storyplanner` API so every frontend speaks the same language
as the core. It is types and declarative constants only — no UI, no runtime
app logic. Every shared UI package and every app depends on it; it depends on
nothing.

### Free / Whiteboard line

The Free product is **LogosForge Whiteboard**: simple, approachable writing.

- `logosforge-whiteboard-shared-ui` — the shared React UI for the Free line:
  simple writing UI, the Whiteboard shell, a minimal outline, minimal PSYKE
  access, and the Free visual identity. Platform-neutral: it must run
  unchanged in an Electron renderer and in a browser.
- `logosforge-desktop` — the existing Free Electron desktop app. Owns
  desktop-only behavior: local file behavior, native menus, packaging. It
  consumes the Whiteboard shared UI; it does not define shared UI itself.
- `logosforge-web` — the future Free web app. Owns web-only behavior: web
  routing and, later, auth and cloud storage. It consumes the same Whiteboard
  shared UI.

### Pro / Studio line

The Pro product is **LogosForge Studio**: rich, dockable, advanced.

- `logosforge-pro-shared-ui` — the shared React UI for the Pro line: the
  advanced Studio UI, dockable workspace, advanced PSYKE, graph/mind-map
  panels, timeline panels, and the Pro visual identity. Also strictly
  platform-neutral.
- `logosforge-desktop-pro` — the Pro Electron desktop app, built over the
  Python core. Owns desktop-only Pro behavior: local AI integration, local
  Whisper buffering, native menus, packaging. Consumes the Pro shared UI.
- `logosforge-web-pro` — the future Pro web app. Owns web-only Pro behavior:
  future auth/cloud sync and remote AI services. Consumes the Pro shared UI.

The two lines intentionally do **not** share UI code or a visual design
system. What they share is the core and the contracts. See
[`PRODUCT_LINES.md`](PRODUCT_LINES.md).

## How a change flows through the system

Changes flow strictly downstream, from the most-shared layer to the apps:

```txt
storyplanner (core/API)
   └─> logosforge-ui-contracts (types for the new API surface)
        └─> shared UI packages (whiteboard-shared-ui / pro-shared-ui)
             └─> apps (desktop / desktop-pro / web / web-pro)
```

A change starts at the **lowest shared layer that needs it** and never starts
in a consumer. The reverse direction is forbidden: apps never push code
upstream into shared UI, shared UI never pushes into contracts, and nothing
frontend ever enters `storyplanner`. The full rules:
[`OWNERSHIP_RULES.md`](OWNERSHIP_RULES.md),
[`DEPENDENCY_POLICY.md`](DEPENDENCY_POLICY.md),
[`CLAUDE_CODE_WORKFLOW.md`](CLAUDE_CODE_WORKFLOW.md).

## Related documents

- Per-repo ownership table: [`REPO_MAP.md`](REPO_MAP.md)
- Decision protocol before any edit: [`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md)
- Build-out plan: [`ROADMAP.md`](ROADMAP.md)
- Setup checklist: [`SETUP_CHECKLIST.md`](SETUP_CHECKLIST.md)
