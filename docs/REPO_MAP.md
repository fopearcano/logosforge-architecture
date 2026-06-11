# LogosForge — Repo Map

The authoritative per-repo responsibility table. Every `CLAUDE.md` template in
[`../repo-templates/`](../repo-templates/) and every prompt in
[`../prompts/`](../prompts/) must agree with this table. If they disagree,
this table wins — fix the others.

How to read it: **Owns** is the only place that kind of code/content may
live. **Must not own** is an explicit ban, not an exhaustive list. **Depends
on** lists allowed dependencies inside the ecosystem (see
[`DEPENDENCY_POLICY.md`](DEPENDENCY_POLICY.md)). **Update when** tells you
which repo to open for a given kind of change (see
[`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md)).

| Repo | Product/layer | Owns | Must not own | Depends on | Used by | Update when |
| --- | --- | --- | --- | --- | --- | --- |
| `fopearcano/storyplanner` | LogosForge Core | Python core, project logic, data models, PSYKE logic, assistant logic, import/export logic, the API layer | React/visual UI, Electron packaging, web/cloud deployment, TypeScript contracts | Nothing in the ecosystem — no frontend dependency, ever | All four apps via the API layer; `logosforge-ui-contracts` mirrors its API | Core logic, data models, PSYKE, assistant, import/export, or the API surface changes |
| `fopearcano/logosforge-ui-contracts` | LogosForge Shared Contracts | TypeScript types, API contracts, project/document models, scene/outline/PSYKE types, command names, event names | Runtime app logic, UI components, styling, Python code, platform-specific code | Nothing in the ecosystem (type-only; mirrors the `storyplanner` API) | Both shared UI packages and all four apps | The `storyplanner` API surface, document models, commands, or events change |
| `fopearcano/logosforge-whiteboard-shared-ui` | LogosForge Whiteboard Shared UI | Simple writing UI, Whiteboard shell, minimal outline, minimal PSYKE access, Free visual identity | Electron-specific code, browser/cloud-specific code (auth, storage, routing), Pro UI, Python core, contract definitions | `logosforge-ui-contracts` | `logosforge-desktop`, `logosforge-web` | Shared Free/Whiteboard UI or the Free visual identity changes |
| `fopearcano/logosforge-pro-shared-ui` | LogosForge Pro Shared UI | Advanced Studio UI, dockable workspace, advanced PSYKE, graph/mind-map panels, timeline panels, Pro visual identity | Electron-specific code, browser auth/cloud storage, Free UI, Python core, contract definitions | `logosforge-ui-contracts` | `logosforge-desktop-pro`, `logosforge-web-pro` | Shared Pro/Studio UI or the Pro visual identity changes |
| `fopearcano/logosforge-desktop` | LogosForge Whiteboard Desktop | Free Electron app shell, local file behavior, native menus, desktop packaging, platform adapters for the shared UI | Shared UI components (belong in `logosforge-whiteboard-shared-ui`), Pro features, Python core logic, web-specific code | `logosforge-whiteboard-shared-ui`, `logosforge-ui-contracts`, `storyplanner` API | End users (Free desktop) | Free **desktop-specific** behavior changes (files, menus, packaging, Electron wiring) |
| `fopearcano/logosforge-desktop-pro` | LogosForge Studio Desktop | Pro Electron app shell, local AI integration, local Whisper buffering, native menus, desktop packaging, platform adapters for the shared UI | Shared UI components (belong in `logosforge-pro-shared-ui`), Free features, Python core logic (consume it via the API), web-specific code | `logosforge-pro-shared-ui`, `logosforge-ui-contracts`, `storyplanner` API | End users (Pro desktop) | Pro **desktop-specific** behavior changes (local AI, Whisper buffering, files, menus, packaging) |
| `fopearcano/logosforge-web` | LogosForge Whiteboard Web | Free browser/cloud app shell, web routing, future auth/cloud storage (Free line), web deployment, platform adapters for the shared UI | Shared UI components, Pro features, Electron-specific code, Python core logic | `logosforge-whiteboard-shared-ui`, `logosforge-ui-contracts`, `storyplanner` API | End users (Free web) | Free **web-specific** behavior changes (routing, auth, cloud storage, deployment) |
| `fopearcano/logosforge-web-pro` | LogosForge Studio Web | Pro browser/cloud app shell, future auth/cloud sync, remote AI services integration, web deployment, platform adapters for the shared UI | Shared UI components, Free features, Electron-specific code, Python core logic | `logosforge-pro-shared-ui`, `logosforge-ui-contracts`, `storyplanner` API | End users (Pro web) | Pro **web-specific** behavior changes (auth, cloud sync, remote AI, deployment) |
| `fopearcano/logosforge-architecture` | LogosForge Architecture | Architecture docs, repo map, ownership rules, Claude Code workflow, change protocol, dependency policy, repo templates, reusable prompts | Any app code: no Python core, no React components, no Electron code, no backend services | Nothing — no runtime dependency | All repos and all contributors, as the source of truth for boundaries and workflow | The ecosystem structure, responsibilities, product lines, dependency rules, or workflow change |

## Quick routing

- Logic, data, PSYKE behavior, assistant behavior, import/export, API → **`storyplanner`**
- A type, command name, or event name shared by frontends → **`logosforge-ui-contracts`**
- UI both Free apps need → **`logosforge-whiteboard-shared-ui`**
- UI both Pro apps need → **`logosforge-pro-shared-ui`**
- Behavior only the Free desktop app needs → **`logosforge-desktop`**
- Behavior only the Pro desktop app needs → **`logosforge-desktop-pro`**
- Behavior only the Free web app needs → **`logosforge-web`**
- Behavior only the Pro web app needs → **`logosforge-web-pro`**
- Docs, rules, workflows, prompts → **`logosforge-architecture`**
