# LogosForge — Dependency Policy

Dependencies point in one direction only: **from apps, down through shared
UI, to contracts — and from frontends to the core's API.** Nothing ever
depends upward, and the two product lines never depend on each other.

## Current reality

Today only `storyplanner` (Python core + app) and `logosforge-desktop`
(Free Whiteboard Electron alpha) contain real code, and **no shared packages
exist** — so no cross-repo package dependency is in operation at all. The
arrows below that involve shared UI or contracts describe the **target**
state; each activates only when the package it names is real
([`ROADMAP.md`](ROADMAP.md), Phase 3+). Nothing may ever depend on a future
scaffold.

## Allowed

```txt
desktop/web app -> shared UI -> contracts
desktop/web app -> contracts
desktop/web app -> storyplanner API
shared UI -> contracts
storyplanner API -> no frontend dependency
architecture -> no runtime dependency
```

In practice:

- **`desktop/web app -> shared UI -> contracts`** — apps consume their
  product line's shared UI package (`logosforge-desktop` and `logosforge-web`
  use `logosforge-whiteboard-shared-ui`; `logosforge-desktop-pro` and
  `logosforge-web-pro` use `logosforge-pro-shared-ui`), and the shared UI
  packages are typed by `logosforge-ui-contracts`.
- **`desktop/web app -> contracts`** — apps may also import the contracts
  directly for their own integration code (API calls, command/event wiring).
- **`desktop/web app -> storyplanner API`** — apps talk to the core only
  through its API layer. No app reaches into Python internals.
- **`shared UI -> contracts`** — the only ecosystem dependency a shared UI
  package may have.
- **`storyplanner API -> no frontend dependency`** — the core depends on
  nothing in the ecosystem.
- **`architecture -> no runtime dependency`** — this control repo depends on
  nothing and nothing executes from it.

## Forbidden

```txt
storyplanner importing frontend code
contracts importing app code
shared UI importing Electron-specific code
shared UI importing browser/cloud-specific code
Free UI importing Pro UI
Pro UI importing Free UI
architecture importing app code
```

Why each is banned:

- **`storyplanner` importing frontend code** — the core is the source of
  truth and must outlive any frontend. A frontend dependency inverts the
  entire architecture.
- **Contracts importing app code** — contracts are the shared language; if
  they import an app, every other consumer inherits that app. Contracts stay
  type-only and dependency-free.
- **Shared UI importing Electron-specific code** — the shared packages must
  run unchanged in a browser. Electron needs (dialogs, fs, IPC) are injected
  by the desktop apps through props/adapters.
- **Shared UI importing browser/cloud-specific code** — same rule from the
  other side: no web routing, auth, or cloud storage in the shared packages;
  the web apps inject those.
- **Free UI importing Pro UI / Pro UI importing Free UI** — the two product
  lines are visually and structurally independent (see
  [`PRODUCT_LINES.md`](PRODUCT_LINES.md)). Cross-line imports would couple
  their release cycles and identities. If both lines truly need the same
  thing, it belongs in `logosforge-ui-contracts` (if it's a type/name) or in
  `storyplanner` (if it's behavior) — not in either UI package.
- **Architecture importing app code** — this repo is documentation and
  prompts only. It has no `package.json` dependencies, no `requirements.txt`,
  no vendored code.

## Enforcement

- Review every new dependency in `package.json` / `pyproject.toml` against
  this policy before merging.
- **Never add a dependency on a future scaffold** (`logosforge-ui-contracts`
  or either shared UI package) before that package actually exists and its
  roadmap phase has begun — there is nothing real to depend on.
- In shared UI packages, treat any import of `electron`, Node built-ins,
  `window.location`-style routing, or storage/auth SDKs as a policy
  violation: the change is wrongly routed (see
  [`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md)).
- A change that seems to require a forbidden dependency is a change assigned
  to the wrong repo. Re-run the protocol and move the change — never add the
  dependency.
