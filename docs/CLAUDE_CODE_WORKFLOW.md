# LogosForge — Claude Code Workflow

How to run Claude Code sessions across the LogosForge ecosystem without
leaking responsibilities between repos — or building in repos that aren't
real yet. The golden rule from [`OWNERSHIP_RULES.md`](OWNERSHIP_RULES.md)
applies to every session:

```txt
One repo = one responsibility.
A change belongs to the lowest shared layer that needs it.
```

## Current reality

Only **`storyplanner`** (Python core + existing Python app) and
**`logosforge-desktop`** (Free Whiteboard Electron alpha, which owns its own
working UI) contain real code. Everything else is a future scaffold.

That makes today's workflow simple: almost every session is in one of those
two repos (or in this docs repo). **Never open a future scaffold repo for
real work** unless the roadmap phase for it has explicitly begun
([`ROADMAP.md`](ROADMAP.md)). Before any session, answer the questions in
[`CHANGE_PROTOCOL.md`](CHANGE_PROTOCOL.md), and start by pasting
[`../prompts/00-global-context.md`](../prompts/00-global-context.md).

## The normal workflow

### Small change (one repo)

```txt
Open only the repo that owns the change.
```

Do not open sibling repos "for context." Today this covers nearly all work:
core/backend changes in `storyplanner`; app and UI changes in
`logosforge-desktop`.

### Shared change (shared package + consumer) — future pattern

```txt
Update shared repo first.
Then update consuming app repo.
```

This pattern activates only once a shared package actually exists (Phase 3+).
Never the reverse, and never against a scaffold: while
`logosforge-whiteboard-shared-ui` is a placeholder, there is no "shared repo"
to update — Free UI changes simply go to `logosforge-desktop`.

### Core/API change — full cascade (target state)

```txt
1. Update storyplanner.
2. Update logosforge-ui-contracts if contract changed.
3. Update shared UI package if UI needs it.
4. Update app repo if integration needs it.
```

**Today the cascade collapses to two steps**, because steps 2 and 3 involve
repos that don't exist as real code yet:

```txt
1. Update storyplanner.
2. Update logosforge-desktop if the Free alpha consumes the change.
```

Stop the cascade as early as possible: an internal core refactor that changes
no behavior the alpha sees ends at step 1.

## Worked examples

### Changing Whiteboard UI — TODAY

*"Simplify the Free writing toolbar."*

The working Free UI lives in the Electron alpha.

1. `logosforge-desktop` — change the toolbar. **Done.**

Do not touch: `logosforge-whiteboard-shared-ui` (a scaffold — there is no
shared toolbar to change), the core, anything Pro. *(After a future
extraction — Phases 3–4 — this kind of change would go to the shared package
first.)*

### Fixing an Electron file dialog — TODAY

*"The Save As dialog opens in the wrong directory."*

1. `logosforge-desktop` — fix the dialog wiring. **Done.**

### Adding a new PSYKE element type — TODAY

*"Add a 'Theme' element to PSYKE."*

PSYKE logic and data live in the core:

1. `storyplanner` — model, logic, persistence, API/backend surface.
2. `logosforge-desktop` — only if the alpha UI should display the new type.

*(Future: once contracts and shared UI exist, this becomes the full cascade
`storyplanner → contracts → shared UI → apps`.)*

### Changing an API response shape — TODAY

*"The project list should return word counts."*

1. `storyplanner` — change the core/API layer.
2. `logosforge-desktop` — update the alpha where it consumes that response,
   if it does.

*(Future: a contracts update slots in between.)*

### Changing Pro UI — FUTURE (premature today)

*"Make the Studio timeline panel show parallel tracks."*

There is no Studio timeline panel — no Pro code exists anywhere. This task
is **premature**: say so and stop. When the Pro line begins (Phase 5),
shared Pro UI work will go to `logosforge-pro-shared-ui`, and Pro desktop
behavior to `logosforge-desktop-pro`.

### Adding local Whisper buffering — FUTURE (premature today)

*"Buffer microphone audio locally and feed it to Whisper."*

This is planned Pro desktop behavior for `logosforge-desktop-pro`, which is
a scaffold. Premature until Phase 5 — unless the owner explicitly decides to
prototype it inside an existing real repo, which is an architecture decision
to record here first.

## Session hygiene

- One repo per session. Cross-repo work = an ordered series of sessions, not
  one session editing everything.
- If mid-session you discover work belonging to another repo, **stop** —
  record it as a follow-up and finish only what the current repo owns.
- **Scaffold protection:** if a task points at a future scaffold (or asks you
  to refactor a real repo toward one), check [`ROADMAP.md`](ROADMAP.md). If
  the phase hasn't begun, report that the task is premature instead of doing
  it.
- Never copy code between repos to "unblock" — that creates a second owner.
- Respect [`DEPENDENCY_POLICY.md`](DEPENDENCY_POLICY.md) in every step; a
  workflow that needs a forbidden import is a wrongly-routed change.
