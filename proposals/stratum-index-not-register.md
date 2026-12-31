# PROPOSAL — strata are indexes, not containers

**status:** proposed
**proposed_by:** phone:casey:strata-budget
**date:** 2026-12-31
**spec_version_considered:** 2.2.0
**Target:** `SPEC.md` §5 — new §5.4, plus one §10 reconcile check
**Authority:** propose only. `hub-chassis` is *Sire decides*; this file is not a spec edit.

## Friction evidence

§11.3 requires every spec change to answer which friction line in which project
proves it is needed. The answer:

`hub-ledger/chassis/strata/evolution.yaml` reached 9668 bytes with decision prose
inline. On 2026-12-30 four whole-file writes from `phone:casey` truncated between
3.0 and 4.5 KB, two returning a real commit SHA while HEAD never moved. A stratum
that cannot be rewritten cannot be maintained, and the only escape the spec offered
was a destructive rewrite of the file whose job is to record why changes were made.

## What the spec says now

§5.1 defines a node format but sets no size discipline. §4.3 has an unmapped list.
§10 reconcile has no check for a stratum that has outgrown a safe write. Nothing
distinguishes an append-only register, where rotation is the escape, from a graph
index, where rotation breaks id lookup.

## Proposed addition — §5.4 "File size and file class"

Additive, so a minor bump to 2.3.0.

- **Every stratum file is an index of nodes.** A node carries `id`, `kind`,
  `status`, `date`, `name`, `why`, and pointers. Narrative longer than about three
  lines belongs in `chassis/decisions/` as one file per node, written once, never
  rewritten. §6.3 Diátaxis discipline and §11.2 decision records already imply
  this; §5.4 makes it enforceable rather than stylistic.
- **Two size rules, never one number.** An append-only register rotates at its
  threshold and moves content unchanged. A mutated index is governed by the write
  ceiling alone and is repaired by shortening a field or moving prose out.
- **A `name` is a title, not a summary.** Restating fields duplicates the record
  and grows the index past the ceiling that exists to keep it writable.
- **New reconcile check `STRATUM-OVER-BUDGET`:** flag any stratum file above the
  write ceiling, with the remedy named as a move rather than a rewrite.

## Consequences

Instances must move prose out of existing strata. That is a one-time mechanical
pass per project and it is non-destructive: ids and edges do not change. Cost —
reading a decision becomes two hops, and an agent that skips the record file acts
on a title. Mitigated by forbidding restated fields, so a short `name` is a signal
that the record title is wrong.

## Already proven

`hub-ledger` implemented this on 2026-12-31 without a spec change:
`evolution.yaml` 9668 → 4264 bytes, 13 nodes, ids and edges unchanged, and
`chassis/decisions/` created with 13 record files. See `evo:d7-index-not-register`
in that repo.

## What I am asking

Accept, reject, or amend. If accepted: §5.4 plus the §10 check, and the eleven laws
stay eleven — this qualifies L7 (read cheap, write precise), it is not a twelfth.
