# CLAUDE.md — LogosForge Architecture (`fopearcano/logosforge-architecture`)

## Repo identity

This is the **architecture/control repository** for the LogosForge ecosystem.
It owns **only** architecture documentation, repository maps, responsibility
boundaries, Claude Code rules, workflow protocols, repo templates, and
reusable prompts.

This repo is the map of the system — never the system itself.

## What this repo owns

- Architecture documentation (`docs/`)
- The repo map and per-repo responsibility boundaries
- Ownership rules and the change protocol
- The dependency policy between repos
- Claude Code workflow documentation
- `CLAUDE.md` and README-note templates for every other repo (`repo-templates/`)
- Reusable, self-contained Claude Code prompts (`prompts/`)

## Dependencies

```txt
architecture -> no runtime dependency
```

- This repo depends on **nothing**: no packages, no imports, no build step,
  no services. Nothing executes from it.
- No repo depends on this one at runtime either. Its docs, templates, and
  prompts are read and copied — never imported as code.
- When this repo and another repo disagree, this repo wins: update the other
  repo to match (`docs/REPO_MAP.md` is the authoritative table).

## Hard rules — never violate

- **Do not add app code.** No application features, no business logic, no
  product behavior of any kind.
- **Do not add UI code.** No React components, no CSS or styling systems, no
  Electron code, no frontend assets.
- **Do not add backend code.** No Python core logic, no API implementations,
  no services, no database code.
- **Do not redesign the actual app here.** Product and feature design happens
  in the repos that own it. This repo records architecture decisions and
  boundaries; it does not implement or prototype them.
- **Generate architecture docs, repo rules, and prompts only.** Markdown is
  the deliverable of this repo.

If a task asks for working code, the correct response is: identify the owning
repo via `docs/REPO_MAP.md`, do the work there in its own session, and — if
useful — add or update a prompt in `prompts/` for it.

## Consistency rule

**When changing architecture, update all relevant docs consistently in the
same change.** Any change to repo responsibilities, product lines, dependency
direction, naming, or workflow must be reflected everywhere it appears:

- `README.md`
- `docs/ARCHITECTURE.md`
- `docs/REPO_MAP.md`
- `docs/OWNERSHIP_RULES.md`
- `docs/CLAUDE_CODE_WORKFLOW.md`
- `docs/CHANGE_PROTOCOL.md`
- `docs/DEPENDENCY_POLICY.md`
- `docs/PRODUCT_LINES.md`
- `docs/ROADMAP.md` and `docs/SETUP_CHECKLIST.md`
- every affected template in `repo-templates/`
- every affected prompt in `prompts/`

Never leave the docs, the templates, and the prompts disagreeing with each
other. If they conflict, that is a bug in this repo — fix it before anything
else.

## Editing guidance

- Keep ecosystem facts identical across all files: repo names, product names
  (Whiteboard = Free, Studio = Pro), **repo status (real alpha vs future
  scaffold)**, ownership boundaries, and dependency rules.
- Keep the real-vs-future distinction accurate: today only `storyplanner`
  (Python core + app) and `logosforge-desktop` (Free Whiteboard Electron
  alpha, which owns its own working UI) contain real application code; the
  other six product repos are future scaffolds. Never describe future
  integrations (contracts, shared UI consumption, Pro/web apps) as if they
  already exist or are active workflows.
- Prompts in `prompts/` must stay **self-contained**: each one carries enough
  architecture context to be pasted into a fresh Claude Code session with no
  other files open.
- Templates in `repo-templates/` must match `docs/REPO_MAP.md` exactly.
- Prefer small, surgical doc edits over rewrites; preserve the canonical
  blocks (ecosystem diagram, ownership rule, dependency lists, protocol
  questions) verbatim wherever they are quoted.
