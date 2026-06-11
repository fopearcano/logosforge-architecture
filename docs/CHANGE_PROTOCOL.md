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

## How the answers route the change

| If the answer is yes to… | Then the change involves… | Order |
| --- | --- | --- |
| Does this affect core logic? | `storyplanner` | Always first |
| Does this affect shared contracts? | `logosforge-ui-contracts` | After `storyplanner`, before all UI |
| Does this affect Free UI? | `logosforge-whiteboard-shared-ui` | After contracts, before Free apps |
| Does this affect Pro UI? | `logosforge-pro-shared-ui` | After contracts, before Pro apps |
| Does this affect desktop-specific behavior? | `logosforge-desktop` (Free) and/or `logosforge-desktop-pro` (Pro) | Last |
| Does this affect web-specific behavior? | `logosforge-web` (Free) and/or `logosforge-web-pro` (Pro) | Last |

- **Which repo should be edited first?** The highest row in the table with a
  "yes" — the lowest shared layer. That is where the session starts.
- **Which repos should not be touched?** Every repo without a "yes."
  List them explicitly and keep them closed for the whole change.

## Protocol rules

1. **No edit before the answers.** A session that starts typing before
   answering the protocol is invalid — restart it properly.
2. **One layer per session.** When a change spans layers, each layer is its
   own session in its own repo, in cascade order (see
   [`CLAUDE_CODE_WORKFLOW.md`](CLAUDE_CODE_WORKFLOW.md)).
3. **The "not touched" list is binding.** Discovering mid-session that a
   non-listed repo "needs a small tweak" means the protocol answers were
   wrong: stop, re-answer, and schedule the other repo's change as its own
   step — do not sneak it in.
4. **Mismatch = stop.** If the change you're asked to make does not belong to
   the repo you're in (per the answers), do not make it. Record it as a
   follow-up for the owning repo.

## Worked example

*Task: "Show each scene's word count in the Studio timeline."*

```txt
What layer owns this change?            Core computes word counts; Pro shared UI displays them.
Does this affect core logic?            Yes — word count per scene must come from storyplanner.
Does this affect shared contracts?      Yes — scene type gains a wordCount field.
Does this affect Free UI?               No.
Does this affect Pro UI?                Yes — timeline panel renders the count.
Does this affect desktop-specific…?     No.
Does this affect web-specific…?         No.
Which repo should be edited first?      storyplanner.
Which repos should not be touched?      logosforge-whiteboard-shared-ui, logosforge-desktop,
                                        logosforge-web, logosforge-desktop-pro, logosforge-web-pro,
                                        logosforge-architecture.
```

Resulting plan: `storyplanner` → `logosforge-ui-contracts` →
`logosforge-pro-shared-ui`. The app repos pick up new package versions and
are not edited (no integration change).
