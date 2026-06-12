# LogosForge — Repo Map

The authoritative per-repo responsibility table. Every `CLAUDE.md` template in
[`../repo-templates/`](../repo-templates/) and every prompt in
[`../prompts/`](../prompts/) must agree with this table. If they disagree,
this table wins — fix the others.

## Status legend

- **Real alpha** — contains real, working application code today. There are
  exactly two: `storyplanner` and `logosforge-desktop`.
- **Future scaffold** — exists as a placeholder only. No real code, nothing
  to consume, nothing consuming it. Must not be built out until its roadmap
  phase begins ([`ROADMAP.md`](ROADMAP.md)).
- **Control** — this documentation repo.

How to read the table: **Owns** is the only place that kind of code/content
may live (for scaffolds, read it as *will own*). **Must not own** is an
explicit ban. **Depends on / Used by** describe the target architecture —
today no cross-repo package dependencies exist at all. **Update when** tells
you which repo to open for a given kind of change.

| Repo | Status | Product/layer | Owns | Must not own | Depends on | Used by | Update when |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `fopearcano/storyplanner` | **Real alpha** | LogosForge Core | Python core **and the existing Python app**: project logic, data models, PSYKE logic, assistant logic, import/export logic, API/backend logic | React/visual UI, Electron packaging, web/cloud deployment, TypeScript contracts | Nothing in the ecosystem — no frontend dependency, ever | Target: all apps via the API layer. Today: nothing consumes it via shared packages | Core logic, data models, PSYKE, assistant, import/export, or the API/backend surface changes |
| `fopearcano/logosforge-desktop` | **Real alpha** | LogosForge Whiteboard Desktop | The Free Whiteboard Electron alpha: current Electron behavior, local file behavior, native menus, packaging, **and the current working Free Whiteboard UI** (until a shared UI package is actually ready) | Pro features, Python core logic, web-specific code, TypeScript contracts | Today: nothing in the ecosystem (no shared packages exist). Future (Phase 4): `logosforge-whiteboard-shared-ui`, `logosforge-ui-contracts` | End users (Free desktop) | Free desktop behavior **or the current Free Whiteboard UI** changes |
| `fopearcano/logosforge-architecture` | Control | LogosForge Architecture | Architecture docs, repo map, ownership rules, Claude Code workflow, change protocol, dependency policy, roadmap, repo templates, reusable prompts | Any app code: no Python, no React, no Electron, no backend services | Nothing — no runtime dependency | All repos and contributors, as the source of truth | The ecosystem structure, repo statuses, responsibilities, dependency rules, or workflow change |
| `fopearcano/logosforge-ui-contracts` | Future scaffold | LogosForge Shared Contracts | *(future)* TypeScript types, API contracts, project/document models, scene/outline/PSYKE types, command names, event names | Runtime app logic, UI components, styling, Python code, platform-specific code | Nothing in the ecosystem (type-only; will mirror the `storyplanner` API) | *(future)* both shared UI packages and all apps | Phase 3+: when the `storyplanner` API surface it mirrors changes |
| `fopearcano/logosforge-whiteboard-shared-ui` | Future scaffold | LogosForge Whiteboard Shared UI | *(future)* simple writing UI, Whiteboard shell, minimal outline, minimal PSYKE access, Free visual identity | Electron-specific code, browser/cloud-specific code, Pro UI, Python core, contract definitions | *(future)* `logosforge-ui-contracts` | *(future)* `logosforge-desktop`, `logosforge-web` | Phase 3+: shared Free/Whiteboard UI changes — **today Free UI changes go to `logosforge-desktop`** |
| `fopearcano/logosforge-pro-shared-ui` | Future scaffold | LogosForge Pro Shared UI | *(future)* advanced Studio UI, dockable workspace, advanced PSYKE, graph/mind-map panels, timeline panels, Pro visual identity | Electron-specific code, browser auth/cloud storage, Free UI, Python core, contract definitions | *(future)* `logosforge-ui-contracts` | *(future)* `logosforge-desktop-pro`, `logosforge-web-pro` | Phase 5+: shared Pro/Studio UI changes |
| `fopearcano/logosforge-desktop-pro` | Future scaffold | LogosForge Studio Desktop | *(future)* Pro Electron app shell, local AI integration, local Whisper buffering, native menus, packaging, platform adapters | Shared UI components, Free features, Python core logic, web-specific code | *(future)* `logosforge-pro-shared-ui`, `logosforge-ui-contracts`, `storyplanner` API | End users (Pro desktop, future) | Phase 5+: Pro desktop-specific behavior changes |
| `fopearcano/logosforge-web` | Future scaffold | LogosForge Whiteboard Web | *(future)* Free browser/cloud app shell, web routing, future auth/cloud storage, web deployment, platform adapters | Shared UI components, Pro features, Electron-specific code, Python core logic | *(future)* `logosforge-whiteboard-shared-ui`, `logosforge-ui-contracts`, `storyplanner` API | End users (Free web, future) | Phase 6+: Free web-specific behavior changes |
| `fopearcano/logosforge-web-pro` | Future scaffold | LogosForge Studio Web | *(future)* Pro browser/cloud app shell, future auth/cloud sync, remote AI services, web deployment, platform adapters | Shared UI components, Free features, Electron-specific code, Python core logic | *(future)* `logosforge-pro-shared-ui`, `logosforge-ui-contracts`, `storyplanner` API | End users (Pro web, future) | Phase 6+: Pro web-specific behavior changes |

## Quick routing

**Today (alpha) — only three valid destinations:**

- Logic, data, PSYKE behavior, assistant behavior, import/export, API/backend
  → **`storyplanner`**
- The Free desktop app: Electron behavior **and its current Whiteboard UI**
  → **`logosforge-desktop`**
- Docs, rules, workflows, prompts, roadmap → **`logosforge-architecture`**

**Future (as phases begin):**

- Shared types/commands/events → `logosforge-ui-contracts` (Phase 3)
- Shared Free UI → `logosforge-whiteboard-shared-ui` (Phase 3; consumed by
  the desktop app only in Phase 4, when mature)
- Shared Pro UI → `logosforge-pro-shared-ui` (Phase 5)
- Pro desktop behavior → `logosforge-desktop-pro` (Phase 5)
- Free/Pro web behavior → `logosforge-web` / `logosforge-web-pro` (Phase 6)

If a change seems to belong to a future scaffold before its phase has begun,
the change is premature — stop and consult
[`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md) and [`ROADMAP.md`](ROADMAP.md).
