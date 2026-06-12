# Update Architecture / Docs / Prompts

Use this prompt inside:

```txt
fopearcano/logosforge-architecture
```

---

You are working inside `fopearcano/logosforge-architecture`.

This is the LogosForge architecture/control repo.

## Task

Update architecture documentation, repo map, roadmap, Claude Code prompts, or ownership rules.

## This repo owns

- repo map
- architecture decisions
- roadmap
- Claude Code workflow
- reusable prompts
- repo responsibility rules

## This repo must not own

- application code
- Python code
- React code
- Electron code
- Web app code
- package implementation

## Rules

1. Do not add app code.
2. Do not create package scaffolds unless explicitly requested.
3. Keep docs aligned with current reality:
   - `storyplanner` and `logosforge-desktop` are the only real alpha code repos.
   - everything else is future placeholder unless explicitly updated.
4. Preserve the improve-first / extract-later decision unless the user explicitly changes it.
5. Update related docs consistently.

## Git behavior

Create branch:

```txt
docs/<short-change-name>
```

Commit message:

```txt
docs: update LogosForge architecture <short-change-name>
```

Do not push unless explicitly asked.

## Final output

Print:

- files changed
- decision/rule updated
- branch name
- commit hash if committed
- next recommended step
