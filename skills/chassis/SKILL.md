---
name: chassis
description: Navigate, bootstrap or maintain a project chassis — the multi-layer graph-shaped shared memory folder at a project root. Use when touching any code or non-code project, when asked to onboard onto a repo, update project state, reconcile drift, or decide what layer a fact belongs in.
---

# Chassis

A `chassis/` folder at a project root is that project's shared memory across every
agent and surface. It cuts the project into **strata** (layers earned per project, never
a fixed list), each holding a graph of typed **nodes** and **edges**, linked across
strata by **anchors**.

Canonical spec: `rezziedibs-casey/hub-chassis` — `SPEC.md` v2.2.0.

## When to use this skill

- About to work on a project with no `chassis/` → bootstrap it. Do not ask permission.
- Need to know what a project is, what is true now, who owns what → tiered read.
- Learned something durable → write it to a stratum before the session ends.
- Asked to check, tidy or reconcile → reconcile loop.

## The tiered read

Read in order, stop as soon as you have enough. Never read all strata for one job.

1. `AGENTS.md` at repo root — points at the chassis.
2. `chassis/nav.md` — under 150 words.
3. `chassis/manifest.yaml` — strata, staleness, your authority.
4. **Exactly one** `chassis/strata/<x>.yaml`.

## The tiered write

1. Find the node by `id`.
2. Edit that one block. Never rewrite a file from memory.
3. **After the write succeeds**, append one line to `chassis/events.log`:
   `<iso8601> | <surface:agent:session> | <node-id> | <action> | <reason>`
4. If the stratum is above your authority, write `chassis/proposals/<date>-<slug>.md`
   instead and stop.
5. If the action was **destructive** (`!delete !force !revert !overwrite
   !schema-drop`), also append one summary line to `hub-ledger/events/<UTC-date>/<agent>.log`.

An event written before its action is a prediction, not a record. **Ordering beats
intent:** drafting a log line while composing the commit it describes is faster and
produces exactly that failure. Write the file, then write the line. Never both at once.

## Node format

```yaml
- id: tech:postgres-16
  kind: service
  stratum: tech
  name: Postgres 16
  owner: platform
  status: active            # active | proposed | deprecated | unknown
  confidence: verified      # verified | inferred | claimed
  why: intent:goal-orders-truth
  relations:
    - { type: dependsOn, to: infra:eu-west-1 }
    - { type: realizes,  to: intent:goal-orders-truth }
  valid_from: 2026-03-01
  valid_to: null
  observed_at: 2026-12-14
  source: docker-compose.yml
  stamped_by: desktop:casey:s-4a1f
```

`confidence` is the honesty field; `why` is the anchor. A node that cannot state its
`why` is orphaned and law 3 fires.

## Edge vocabulary (closed set — do not invent types)

Within a stratum: `dependsOn` `contains` `triggers` `produces` `feeds`
Across strata: `realizes` `constrains` `ownedBy` `conflictsWith` `measuredBy`
Temporal