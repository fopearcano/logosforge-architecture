# LogosForge — Ownership Rules

## The rule

```txt
One repo = one responsibility.
A change belongs to the lowest shared layer that needs it.
```

Every repository in the LogosForge ecosystem has exactly one responsibility,
and every change has exactly one home. "Lowest shared layer" means: put the
change in the most widely shared repo that actually needs it — and no lower.

## Current reality first

Only two repos contain real application code today: **`storyplanner`**
(Python core + existing Python app) and **`logosforge-desktop`** (Free
Whiteboard Electron alpha). All other product repos are **future scaffolds**.

So today, "lowest shared layer" always resolves to one of three places:
`storyplanner`, `logosforge-desktop`, or `logosforge-architecture` (docs).
A future scaffold is **never** a valid destination for working code until
its roadmap phase begins ([`ROADMAP.md`](ROADMAP.md)).

## The rules

- **Python/core/API logic belongs in `storyplanner`.** *(real today)*
  All behavior, data models, project logic, PSYKE logic, assistant logic,
  import/export, and API/backend logic. If it decides what the product
  *does*, it lives here.

- **Free Whiteboard UI currently belongs in `logosforge-desktop`.**
  *(real today)* The working Free UI lives inside the Electron alpha and is
  edited there — until a shared UI package is actually built and mature.

- **Free desktop-specific behavior belongs in `logosforge-desktop`.**
  *(real today)* Electron wiring, local file behavior, native menus,
  packaging.

- **Architecture docs/prompts belong in `logosforge-architecture`.**
  *(real today)* The repo map, rules, workflows, roadmap, templates, and
  prompts. Never app code.

- **Shared TS contracts belong in `logosforge-ui-contracts`.** *(future —
  Phase 3)* API types, document models, scene/outline/PSYKE types, command
  and event names. No contracts exist yet; do not create them prematurely.

- **Shared Free visual UI belongs in `logosforge-whiteboard-shared-ui`.**
  *(future — Phase 3, only if extraction is chosen in Phase 2)* Once the
  package is real and mature, UI shared by the Free apps moves there.

- **Pro visual UI belongs in `logosforge-pro-shared-ui`.** *(future —
  Phase 5)* No Pro UI exists anywhere yet.

- **Pro desktop-specific behavior belongs in `logosforge-desktop-pro`.**
  *(future — Phase 5)*

- **Free web-specific behavior belongs in `logosforge-web`.** *(future —
  Phase 6)*

- **Pro web-specific behavior belongs in `logosforge-web-pro`.** *(future —
  Phase 6)*

## Applying "lowest shared layer" — examples

| Change | Where it goes |
| --- | --- |
| New PSYKE element type (behavior + data) | `storyplanner` first; then `logosforge-desktop` if the alpha UI displays it. *(Future: the cascade will add contracts and shared UI in between.)* |
| Improve the Whiteboard writing UI | `logosforge-desktop` — it owns the working Free UI today |
| Fix a file-save dialog bug in the Free desktop alpha | `logosforge-desktop` |
| Import/export format change | `storyplanner` |
| New "how we work" rule for Claude Code | `logosforge-architecture` |
| A type/name multiple frontends must agree on | **Premature today** — `logosforge-ui-contracts` is a future scaffold (Phase 3). Until then the alpha repos keep their own internal types |
| Dockable panel snapping in Studio | **Premature today** — the Pro line is entirely future (Phase 5) |

## Corollaries

- A change that lands in the wrong layer is a defect even if it works.
- No repo may reach into another repo's responsibility "just this once."
- **A future scaffold repo is not a valid destination for working code**
  until its roadmap phase explicitly begins. Until then, route changes to
  the real repos — and do not refactor the real repos "in preparation" for
  scaffolds either.
- When in doubt, consult [`REPO_MAP.md`](REPO_MAP.md) and run the
  [`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md) questions before editing.
