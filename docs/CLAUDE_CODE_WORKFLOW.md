# LogosForge — Claude Code Workflow

How to run Claude Code sessions across the LogosForge ecosystem without
leaking responsibilities between repos. The golden rule from
[`OWNERSHIP_RULES.md`](OWNERSHIP_RULES.md) applies to every session:

```txt
One repo = one responsibility.
A change belongs to the lowest shared layer that needs it.
```

Before any session, answer the questions in
[`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md). Start every session by pasting
[`../prompts/00-global-context.md`](../prompts/00-global-context.md) so Claude
has the repo map and rules.

## The normal workflow

### Small change (one repo)

```txt
Open only the repo that owns the change.
```

Do not open sibling repos "for context." If the change is genuinely contained
in one repo, one session in that repo is the whole job.

### Shared change (shared package + consumer)

```txt
Update shared repo first.
Then update consuming app repo.
```

Never the reverse. Consumers adapt to shared packages; shared packages never
adapt to one consumer at the expense of the other. If a "shared" change is
really only needed by one app, it isn't shared — it belongs in that app.

### Core/API change (full cascade)

```txt
1. Update storyplanner.
2. Update logosforge-ui-contracts if contract changed.
3. Update shared UI package if UI needs it.
4. Update app repo if integration needs it.
```

Each step is its own session in its own repo, in this order. Stop the cascade
as early as possible: an internal core refactor that doesn't change the API
ends at step 1; an API change that no UI displays yet ends at step 2.

## Worked examples

### Changing Pro UI

*"Make the Studio timeline panel show parallel tracks."*

Both Pro apps render the timeline, so it lives in the shared package.

1. `logosforge-pro-shared-ui` — change the timeline panel. **Done.**
2. `logosforge-desktop-pro` / `logosforge-web-pro` — only if the integration
   surface changed (new props, new events to wire). Otherwise they just pick
   up the new package version.

Do not touch: `storyplanner`, `logosforge-ui-contracts` (unless the timeline
needs new data — then it's a core/API change and starts at step 1 of the
cascade), anything in the Free line.

### Changing Whiteboard UI

*"Simplify the Free writing toolbar."*

1. `logosforge-whiteboard-shared-ui` — change the toolbar. **Done.**
2. `logosforge-desktop` / `logosforge-web` — only if the integration surface
   changed.

Do not touch: the Pro line, the contracts, the core.

### Fixing an Electron file dialog

*"The Save As dialog opens in the wrong directory on the Free desktop app."*

Local file behavior is desktop-specific.

1. `logosforge-desktop` — fix the dialog wiring. **Done.**

Do not touch: `logosforge-whiteboard-shared-ui` (the shared UI is
platform-neutral and knows nothing about Electron dialogs). If the Pro
desktop app has the same bug, that is a **separate fix** in
`logosforge-desktop-pro` — the two desktop apps do not share Electron code.

### Adding local Whisper buffering

*"Buffer microphone audio locally and feed it to Whisper."*

Local audio capture and buffering is Pro desktop-specific behavior.

1. `logosforge-desktop-pro` — implement capture and buffering. **Done**, if
   self-contained.
2. If the Studio UI needs a generic surface (e.g., a recording indicator),
   the platform-neutral component goes in `logosforge-pro-shared-ui`, driven
   by props/events — the Electron wiring stays in `logosforge-desktop-pro`.
3. If desktop and web Pro apps must agree on command/event names for
   transcription, those names go in `logosforge-ui-contracts`.

Do not touch: the Free line, `storyplanner` (unless transcription results
become part of core data — then it's a core/API change).

### Adding a new PSYKE element type

*"Add a 'Theme' element to PSYKE."*

PSYKE logic and data live in the core, so this is the full cascade:

1. `storyplanner` — model, logic, persistence, API surface for the new type.
2. `logosforge-ui-contracts` — add the type to the PSYKE contract types
   (and any new commands/events).
3. Shared UI — `logosforge-pro-shared-ui` (advanced PSYKE) and, if the
   minimal PSYKE access shows it, `logosforge-whiteboard-shared-ui`.
4. App repos — only if integration changes.

### Changing an API response shape

*"The project list endpoint should return word counts."*

1. `storyplanner` — change the API layer (and core logic computing it).
2. `logosforge-ui-contracts` — update the response type.
3. Shared UI packages — update components that consume the type, if any
   display word counts.
4. App repos — only if integration changes.

## Session hygiene

- One repo per session. Cross-repo work = an ordered series of sessions
  following the cascade, not one session editing everything.
- If mid-session you discover work belonging to another repo, **stop** —
  record it as a follow-up (the prompts in [`../prompts/`](../prompts/) ask
  Claude to do exactly this) and finish only what the current repo owns.
- Never copy code between repos to "unblock" — that creates a second owner.
  Depend on the package, or change the owning repo first.
- Respect [`DEPENDENCY_POLICY.md`](DEPENDENCY_POLICY.md) in every step; a
  workflow that needs a forbidden import is a wrongly-routed change.
