# Architecture Note

> Every LogosForge repo carries a `docs/ARCHITECTURE_NOTE.md` saying where it
> sits in the ecosystem and linking back to the architecture repo. This is
> the architecture repo's own copy — it is the place those links point to.

## Where this repo sits

[`fopearcano/logosforge-architecture`](https://github.com/fopearcano/logosforge-architecture)
is the **CONTROL / MAP** layer of the LogosForge ecosystem: the
architecture/control repository and the source of truth for repository
boundaries, dependency rules, Claude Code workflows, and reusable prompts.
It has no runtime role — nothing here executes or ships, and it contains no
application code.

It governs the rest of the ecosystem:

- **Core:** `fopearcano/storyplanner` — the canonical Python core
- **Shared contracts:** `fopearcano/logosforge-ui-contracts`
- **Free / Whiteboard line:** `fopearcano/logosforge-whiteboard-shared-ui`,
  `fopearcano/logosforge-desktop`, `fopearcano/logosforge-web`
- **Pro / Studio line:** `fopearcano/logosforge-pro-shared-ui`,
  `fopearcano/logosforge-desktop-pro`, `fopearcano/logosforge-web-pro`

## Start here

1. [`../README.md`](../README.md) — purpose and overview
2. [`ARCHITECTURE.md`](ARCHITECTURE.md) — the ecosystem diagram and layers
3. [`REPO_MAP.md`](REPO_MAP.md) — who owns what
4. [`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md) — questions to answer before
   any edit, in any repo

For the other repos, the per-repo `CLAUDE.md` and README note are installed
from [`../repo-templates/`](../repo-templates/).
