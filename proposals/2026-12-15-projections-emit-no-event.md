# PROPOSAL — projections emit no event

**Filed:** 2026-12-15T10:05Z · phone:casey:t:hub-audit
**Target:** `SPEC.md` §5 (every mutation is an event)
**Authority:** propose only. `hub-chassis` is `Sire decides`; this file is not a spec edit.

## The problem

§5 says every mutation is an event. Taken literally, that includes regenerating a
derived summary of the event log. So the act of writing the summary needs a log
line, which makes the summary stale, which needs a regeneration, which needs a log
line.

`hub-ledger` hit this on its first day. The manifest carried the check *"RECENT.md
must be no older than the newest event file"*, which can never pass. An agent
running the reconcile would conclude the repo is permanently broken, and a check
that is always red is a check nobody reads.

## The fix I applied locally

Two parts, in `hub-ledger/chassis/manifest.yaml`:

1. **`exclusions:`** — a regeneration commit and a commit that only refreshes
   `observed_at` fields emit no event. A projection over the log is not work on the
   repo.
2. **A watermark** in `RECENT.md` naming the newest event it counted, so a reader
   knows the coverage instead of assuming currency.

The watermark alone was my first attempt and it is not enough: it describes the
lag rather than closing it. Both parts are needed.

## Why it belongs in the spec, not one manifest

Any chassis can grow a derived view — a rollup, an index, a dashboard, a generated
nav file. The moment one exists, the same regress appears. Encoding the rule once
saves every future project from rediscovering it, and the general form is short:

> **A derived artifact is not a source of truth.** Writing it emits no event; it
> carries a watermark naming the newest fact it counted. If a file can be rebuilt
> from other files without judgement, it is a projection, and a projection that
> logs itself is a second home for the log (L1) with extra steps.

## Cost of discovering it

Three extra commits in one audit, and one self-correction logged against my own
earlier fix. That is the friction register doing its job: `chassis/friction.log`
line 6 records it.

## What I am asking

Accept, reject, or amend. If accepted, this becomes §5.3 and the eleven laws stay
eleven — it is a qualification of L5, not a twelfth law.
