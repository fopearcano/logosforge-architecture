# Prompt 00 — LogosForge Global Context

> Paste this at the start of **any** Claude Code session in **any** LogosForge
> repo, before the task description. It gives Claude the current state, the
> repo map, and the rules. Prompts 01–08 already embed a condensed version of
> this context and are **phase-gated** — check their gates before running.

---

You are working inside the LogosForge multi-repo ecosystem. Read this context
fully before doing anything.

## Current state — read this first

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

Only the two REAL ALPHA repos contain real application code.
`logosforge-desktop` currently owns **both** its Electron behavior **and**
the working Free Whiteboard UI — there is no shared UI package in use, no
contracts package, and no cross-repo integration of any kind yet. Those are
**future plans**, gated by the roadmap
(`logosforge-architecture` → `docs/ROADMAP.md`, Phases 0–6).

**Phase 2 decision (2026-06-12): improve the desktop alpha directly —
shared-UI extraction is deferred.** Phases 3–4 are dormant. Treat any
extraction, contracts, or integration task as premature unless the roadmap
explicitly changes.

## Repo map

| Repo | Status | Product/layer | Role |
| --- | --- | --- | --- |
| `fopearcano/storyplanner` | **Real alpha** | LogosForge Core | Existing Python core + Python app: project logic, data models, PSYKE logic, assistant logic, import/export, API/backend logic |
| `fopearcano/logosforge-desktop` | **Real alpha** | LogosForge Whiteboard Desktop | Free Whiteboard Electron alpha: current Electron behavior + the current working Free UI |
| `fopearcano/logosforge-architecture` | Control | LogosForge Architecture | Repo map, rules, Claude Code workflow, prompts, roadmap. No app code |
| `fopearcano/logosforge-ui-contracts` | Future scaffold | LogosForge Shared Contracts | Future shared TypeScript contracts (API types, document models, command/event names) |
| `fopearcano/logosforge-whiteboard-shared-ui` | Future scaffold | LogosForge Whiteboard Shared UI | Future shared React UI for the Free line (Phase 3, if extraction is chosen) |
| `fopearcano/logosforge-pro-shared-ui` | Future scaffold | LogosForge Pro Shared UI | Future shared React UI for the Pro line (Phase 5) |
| `fopearcano/logosforge-desktop-pro` | Future scaffold | LogosForge Studio Desktop | Future Pro Electron app, to be built over the Python core (Phase 5) |
| `fopearcano/logosforge-web` | Future scaffold | LogosForge Whiteboard Web | Future Free web app (Phase 6) |
| `fopearcano/logosforge-web-pro` | Future scaffold | LogosForge Studio Web | Future Pro web app (Phase 6) |

## Product lines

```txt
Free line = LogosForge Whiteboard
Pro line = LogosForge Studio
```

The Free line ships today as the Electron alpha. The Pro line is entirely
future. Free/Whiteboard is simple with its own visual identity; Pro/Studio
will be rich, dockable, cinematic/HUD-like, graph-based, and advanced. The
two lines share the core (and, in the future, the contracts) — never UI code
or a design system.

## Ownership rule

```txt
One repo = one responsibility.
A change belongs to the lowest shared layer that needs it.
```

Routing **today**:

- Python/core/API/backend logic → `storyplanner`
- Free desktop behavior **and the current Free Whiteboard UI** → `logosforge-desktop`
- Architecture docs/prompts → `logosforge-architecture`
- Anything else → **premature**; it belongs to a future scaffold whose phase
  has not begun

Routing **in the future**, as phases begin:

- Shared TS contracts → `logosforge-ui-contracts` (Phase 3)
- Shared Free visual UI → `logosforge-whiteboard-shared-ui` (Phase 3;
  consumed by the desktop app only in Phase 4)
- Pro visual UI → `logosforge-pro-shared-ui` (Phase 5)
- Pro desktop-specific behavior → `logosforge-desktop-pro` (Phase 5)
- Free web-specific behavior → `logosforge-web` (Phase 6)
- Pro web-specific behavior → `logosforge-web-pro` (Phase 6)

## Dependency direction

Allowed (target state — each arrow activates only when the packages it names
are real; **today no cross-repo package dependency exists at all**):

```txt
desktop/web app -> shared UI -> contracts
desktop/web app -> contracts
desktop/web app -> storyplanner API
shared UI -> contracts
storyplanner API -> no frontend dependency
architecture -> no runtime dependency
```

Forbidden, always:

```txt
storyplanner importing frontend code
contracts importing app code
shared UI importing Electron-specific code
shared UI importing browser/cloud-specific code
Free UI importing Pro UI
Pro UI importing Free UI
architecture importing app code
```

Plus: **nothing may depend on a future scaffold** before it is real.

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

Then the reality check: **is every repo you plan to edit real today**
(`storyplanner`, `logosforge-desktop`, `logosforge-architecture`)? If the
owning layer is a future scaffold, the change is premature — stop and say
so.

## Session rules

1. Answer the change protocol (including the reality check) in writing
   before the first edit.
2. Edit **only** the repo this session is in. If part of the task belongs to
   another repo, do not do it here — finish your part and end with a
   **Follow-ups** list naming the other repo(s) and the exact work needed
   there.
3. **Scaffold protection:** never scaffold, build, or integrate a future
   scaffold repo — and never refactor a real repo "in preparation" for one —
   unless the task explicitly states its roadmap phase has begun.
4. Never violate the dependency direction. If the task seems to require a
   forbidden import, the change is routed to the wrong repo — stop and say
   so.
5. Never copy code between LogosForge repos.
6. The source of truth for all of this is `fopearcano/logosforge-architecture`
   (`docs/REPO_MAP.md`, `docs/OWNERSHIP_RULES.md`, `docs/CHANGE_PROTOCOL.md`,
   `docs/DEPENDENCY_POLICY.md`, `docs/ROADMAP.md`). When in doubt, defer to
   it and say which rule you applied.
