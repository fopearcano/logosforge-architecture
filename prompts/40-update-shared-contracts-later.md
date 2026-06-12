# Future: Update Shared Contracts

Use this prompt only later, inside:

```txt
fopearcano/logosforge-ui-contracts
```

---

You are working inside `fopearcano/logosforge-ui-contracts`.

This repo is the future shared TypeScript contract layer for LogosForge.

Use this repo only when there is an actual need for shared frontend/backend contracts.

## This repo owns

- shared TypeScript types
- API contracts
- command names
- event names
- shared model/interface definitions

## This repo must not own

- React UI
- Electron behavior
- Python backend implementation
- app-specific behavior
- browser/cloud/auth logic
- styling

## Rules

1. Contracts should reflect `storyplanner` core/API reality.
2. Do not invent complex models prematurely.
3. Mark uncertain fields as optional.
4. Avoid frontend-specific assumptions.
5. Do not build UI here.
6. Do not integrate consuming apps in this step.
7. If Python models/API must change, stop and say that belongs in `storyplanner`.

## Git behavior

Create branch:

```txt
contracts/<short-change-name>
```

Commit message:

```txt
feat: update LogosForge contracts <short-change-name>
```

Do not push unless explicitly asked.

## Final output

Print:

- types/contracts changed
- whether `storyplanner` alignment is needed
- validation result
- branch name
- commit hash if committed
- consuming repos that may need later updates
