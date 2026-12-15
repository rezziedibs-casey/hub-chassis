# Chassis vs hub-ledger, reconcile, honesty

Reference for `skills/chassis`. Read when logging, reconciling, or deciding which
record a fact belongs in.

## Two records, never mirrored

| | `chassis/events.log` | `hub-ledger` |
|---|---|---|
| scope | one project | the whole account |
| answers | why did this node change | who touched which repo |
| unit | a node | a meaningful action, tagged with a `tid` |
| reader | whoever works on this project | whoever is debugging the account |

Copying node events into the ledger is a second home for one fact (L1). The only link
is the destructive-action line in step 5 of the tiered write.

The ledger's own rules — its two registers, the event grammar, granularity, the
reconcile table — live in **`hub-ledger/AGENTS.md`**, which is its source of truth.
This file deliberately does not restate them. It did, and the two drifted apart within
a day, which is exactly what L1 predicts.

## Reconcile loop

Per stratum: read what is declared, read what the project actually is, diff. Drift
becomes an event plus a work item. Staleness lowers `confidence` and marks
`observed_at` overdue.

Never auto-fix upward: `state` may self-update, a structure-vs-tech disagreement files
a proposal, an orphan flags and stops.

Triggers, in priority order: on write, on cadence tick, when a human says "check the
chassis", before any task that will mutate a stratum.

## Honesty rules

- `verified` means you looked at the artifact. A chassis full of verified lies is worse
  than an empty one.
- Never fabricate intent. An invented goal makes everything downstream look reasonable
  while it is wrong.
- Never bootstrap from memory. The folder wins; disagreement is a drift event.
- Never log an action you have not yet performed.
- Log friction whenever the chassis cost you time it should not have. Zero friction
  lines means nobody is reading it.
- When you bump a spec version, change the version line in the same commit as the body.

## Law 11 — the one that bites hardest

Before asserting a thing does not exist, check the place it would exist. A remote repo,
a device workspace and your own memory are three different places.

- A **directory listing is not a read.** Knowing a file's name and size tells you
  nothing about its content.
- **Never overwrite a file you have not read.** A whole-file write performed from memory
  is a guess wearing confidence. When an API demands a blob SHA, that is machinery
  enforcing this law — treat the refusal as a gift.
- **"I have no record of this" describes your memory, not the world.** Say what you
  checked, not what you failed to find.

Both halves matter. A fact drafted and left on one device is a fact the organisation
does not have; a fact overwritten without reading is a fact the organisation has lost.
