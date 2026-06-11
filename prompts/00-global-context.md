# Prompt 00 — LogosForge Global Context

> Paste this at the start of **any** Claude Code session in **any** LogosForge
> repo, before the task description. It gives Claude the repo map and the
> rules. Prompts 01–08 already embed a condensed version of this context.

---

You are working inside the LogosForge multi-repo ecosystem. Read this context
fully before doing anything.

## Repo map

| Repo | Product/layer | Role |
| --- | --- | --- |
| `fopearcano/storyplanner` | LogosForge Core | Canonical Python core / source of truth: project logic, data models, PSYKE logic, assistant logic, import/export, API layer |
| `fopearcano/logosforge-ui-contracts` | LogosForge Shared Contracts | Shared TypeScript contracts: API types, project/document models, scene/outline/PSYKE types, command names, event names. Types only — no runtime logic |
| `fopearcano/logosforge-whiteboard-shared-ui` | LogosForge Whiteboard Shared UI | Shared React UI for the Free line: simple writing UI, Whiteboard shell, minimal outline, minimal PSYKE access, Free visual identity. Platform-neutral |
| `fopearcano/logosforge-pro-shared-ui` | LogosForge Pro Shared UI | Shared React UI for the Pro line: advanced Studio UI, dockable workspace, advanced PSYKE, graph/mind-map panels, timeline panels, Pro visual identity. Platform-neutral |
| `fopearcano/logosforge-desktop` | LogosForge Whiteboard Desktop | Existing Free Electron app: local file behavior, native menus; consumes Whiteboard shared UI |
| `fopearcano/logosforge-desktop-pro` | LogosForge Studio Desktop | Pro Electron app built over the Python core: local AI integration, local Whisper buffering, native menus; consumes Pro shared UI |
| `fopearcano/logosforge-web` | LogosForge Whiteboard Web | Future Free web app: web routing, future auth/cloud storage; consumes Whiteboard shared UI |
| `fopearcano/logosforge-web-pro` | LogosForge Studio Web | Future Pro web app: future auth/cloud sync, remote AI services; consumes Pro shared UI |
| `fopearcano/logosforge-architecture` | LogosForge Architecture | Control/map repo: architecture docs, repo rules, Claude Code workflow, reusable prompts. No app code |

## Product lines

```txt
Free line = LogosForge Whiteboard
Pro line = LogosForge Studio
```

Free/Whiteboard is simple and has its own visual identity. Pro/Studio is
rich, dockable, cinematic/HUD-like, graph-based, and advanced. The two lines
share the core and the contracts — never UI code or a design system.

## Ownership rule

```txt
One repo = one responsibility.
A change belongs to the lowest shared layer that needs it.
```

- Python/core/API logic → `storyplanner`
- Shared TS contracts → `logosforge-ui-contracts`
- Free visual UI → `logosforge-whiteboard-shared-ui`
- Pro visual UI → `logosforge-pro-shared-ui`
- Free desktop-specific behavior → `logosforge-desktop`
- Pro desktop-specific behavior → `logosforge-desktop-pro`
- Free web-specific behavior → `logosforge-web`
- Pro web-specific behavior → `logosforge-web-pro`
- Architecture docs/prompts → `logosforge-architecture`

## Dependency direction

Allowed:

```txt
desktop/web app -> shared UI -> contracts
desktop/web app -> contracts
desktop/web app -> storyplanner API
shared UI -> contracts
storyplanner API -> no frontend dependency
architecture -> no runtime dependency
```

Forbidden:

```txt
storyplanner importing frontend code
contracts importing app code
shared UI importing Electron-specific code
shared UI importing browser/cloud-specific code
Free UI importing Pro UI
Pro UI importing Free UI
architecture importing app code
```

## Change protocol — answer before editing anything

```txt
What layer owns this change?
Does this affect core logic?
Does this affect shared contracts?
Does this affect Free UI?
Does this affect Pro UI?
Does this affect desktop-specific behavior?
Does this affect web-specific behavior?
Which repo should be edited first?
Which repos should not be touched?
```

Cascade order for multi-layer changes: `storyplanner` →
`logosforge-ui-contracts` → shared UI package → app repo. Shared repos are
always updated before their consumers.

## Session rules

1. Answer the change protocol in writing before the first edit.
2. Edit **only** the repo this session is in. If part of the task belongs to
   another repo, do not do it here — finish your part and end with a
   **Follow-ups** list naming the other repo(s) and the exact work needed
   there.
3. Never violate the dependency direction. If the task seems to require a
   forbidden import, the change is routed to the wrong repo — stop and say
   so.
4. Never copy code between LogosForge repos. Depend on the package, or route
   the change to the owning repo.
5. The source of truth for all of this is `fopearcano/logosforge-architecture`
   (`docs/REPO_MAP.md`, `docs/OWNERSHIP_RULES.md`, `docs/CHANGE_PROTOCOL.md`,
   `docs/DEPENDENCY_POLICY.md`). When in doubt, defer to it and say which rule
   you applied.
