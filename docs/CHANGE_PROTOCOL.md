# LogosForge — Change Protocol

The decision protocol that gates every edit in every LogosForge repo.
**Before editing, Claude must answer:**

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

Answer them explicitly — in writing, at the top of the session — before the
first file is opened for editing. If any answer is "I don't know," consult
[`REPO_MAP.md`](REPO_MAP.md) and [`OWNERSHIP_RULES.md`](OWNERSHIP_RULES.md)
first.

## Reality check (current alpha state)

After the questions above, answer one more:

```txt
Is every repo I plan to edit real today — or a future scaffold?
```

Real repos today: **`storyplanner`**, **`logosforge-desktop`**, and
**`logosforge-architecture`** (docs only). Everything else
(`logosforge-ui-contracts`, `logosforge-whiteboard-shared-ui`,
`logosforge-pro-shared-ui`, `logosforge-desktop-pro`, `logosforge-web`,
`logosforge-web-pro`) is a future scaffold.

If the owning layer is a future scaffold, **the change is premature**: stop
and say so — unless the task explicitly states that the roadmap phase for
that repo has begun ([`ROADMAP.md`](ROADMAP.md)). Also treat "refactor the
alpha to prepare for the shared package" as premature unless explicitly
instructed.

## How the answers route the change

| If the answer is yes to… | Then the change involves… | Order |
| --- | --- | --- |
| Does this affect core logic? | `storyplanner` *(real alpha)* | Always first |
| Does this affect Free UI? | **Today:** `logosforge-desktop` — it owns the working Free UI. *Future (Phases 3–4):* `logosforge-whiteboard-shared-ui` | After core |
| Does this affect desktop-specific behavior? | `logosforge-desktop` *(real alpha)*; Pro desktop = `logosforge-desktop-pro` *(future, Phase 5)* | Last |
| Does this affect shared contracts? | `logosforge-ui-contracts` *(future scaffold — Phase 3; premature today)* | After `storyplanner`, before UI — once it exists |
| Does this affect Pro UI? | `logosforge-pro-shared-ui` *(future scaffold — Phase 5; premature today)* | After contracts — once it exists |
| Does this affect web-specific behavior? | `logosforge-web` / `logosforge-web-pro` *(future scaffolds — Phase 6; premature today)* | Last — once they exist |

- **Which repo should be edited first?** The highest *real* row with a "yes."
- **Which repos should not be touched?** Every repo without a "yes" — and
  **every future scaffold**, always, unless its phase has begun.

## Protocol rules

1. **No edit before the answers.** A session that starts typing before
   answering the protocol is invalid — restart it properly.
2. **One layer per session.** When a change spans layers, each layer is its
   own session in its own repo.
3. **The "not touched" list is binding.** Discovering mid-session that a
   non-listed repo "needs a small tweak" means the protocol answers were
   wrong: stop, re-answer, and schedule the other repo's change as its own
   step.
4. **Scaffolds are off-limits by default.** A future scaffold may only be
   edited to receive its `CLAUDE.md` / architecture note, or when its
   roadmap phase has explicitly begun.
5. **Mismatch = stop.** If the change does not belong to the repo you're in,
   do not make it. Record it as a follow-up for the owning repo.

## Worked example (current alpha)

*Task: "Show each scene's word count in the Free desktop outline."*

```txt
What layer owns this change?            Core computes word counts; the Free desktop alpha displays them.
Does this affect core logic?            Yes — word count per scene comes from storyplanner.
Does this affect shared contracts?      No — logosforge-ui-contracts is a future scaffold; not in play.
Does this affect Free UI?               Yes — and today the Free UI lives in logosforge-desktop.
Does this affect Pro UI?                No (no Pro code exists).
Does this affect desktop-specific…?     Yes — the display lands in the desktop alpha.
Does this affect web-specific…?         No.
Is every repo I plan to edit real?      Yes — storyplanner and logosforge-desktop.
Which repo should be edited first?      storyplanner.
Which repos should not be touched?      All six future scaffolds, and logosforge-architecture.
```

Resulting plan: `storyplanner` → `logosforge-desktop`. Two sessions, in that
order. *(In the target architecture, after Phases 3–4, the same change would
cascade `storyplanner → logosforge-ui-contracts →
logosforge-whiteboard-shared-ui`.)*
