---
name: chassis
description: Navigate, bootstrap or maintain a project chassis — the multi-layer graph-shaped shared memory folder at a project root. Use when touching any code or non-code project, when asked to onboard onto a repo, update project state, reconcile drift, or decide what layer a fact belongs in.
---

# Chassis

A `chassis/` folder at a project root is that project's shared memory across every agent and surface. It cuts the project into **strata** (layers earned per project, never a fixed list), each holding a graph of typed **nodes** and **edges**, linked across strata by **anchors**.

Canonical spec: `rezziedibs-casey/hub-chassis` — `SPEC.md` v2.1.0.

## When to use this skill

- You are about to work on a project and there is no `chassis/` folder → bootstrap it (below). Do not ask permission.
- You need to know what a project is, what is true now, or who owns what → tiered read.
- You learned something durable about a project → write it to a stratum before your session ends.
- You are asked to check, tidy, or reconcile a project → reconcile loop.

## The tiered read

Read in order, stop as soon as you have enough. Never read all strata for one job.

1. `AGENTS.md` at repo root — points at the chassis.
2. `chassis/nav.md` — under 150 words.
3. `chassis/manifest.yaml` — strata, staleness, your authority.
4. **Exactly one** `chassis/strata/<x>.yaml`.

## The tiered write

1. Find the node by `id`.
2. Edit that one block. Never rewrite a file from memory.
3. Append one line to `chassis/events.log`:
   `<iso8601> | <surface:agent:session> | <node-id> | <action> | <reason>`
4. If the stratum is above your authority, write `chassis/proposals/<date>-<slug>.md` instead and stop.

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

## Edge vocabulary (closed set — do not invent types)

Within a stratum: `dependsOn` `contains` `triggers` `produces` `feeds`
Across strata: `realizes` `constrains` `ownedBy` `conflictsWith` `measuredBy`
Temporal: `supersedes` `derivedFrom` `invalidates`

`realizes` is the spine: it answers "why does this exist". `conflictsWith` is the most underused edge and saves the most money.

## Bootstrap ritual (law 9)

**Probe** read-only: README, AGENTS.md, lockfiles, manifests, CI, compose, tree to depth 2, last 50 commits, open issues. Non-code: deck, ledger export, org chart, contracts, last meeting notes.

**Name the concerns**: who cares about what, and what makes each group of facts change. Group. Cut what nobody will open.

**Seed the minimum** from `template/`: `nav.md`, `manifest.yaml`, `strata/intent.yaml`, `strata/structure.yaml`, `events.log`. Everything else stays `unmapped:` in the manifest. An empty stratum file is worse than none — it looks authoritative and contains nothing.

**Mark gaps as nodes**: every unanswered question becomes `status: unknown, confidence: inferred`. These are the first work items and the most valuable output of a bootstrap.

**Commit properly**: branch `agent/<name>/chassis-bootstrap`, open a pull request.

## Reconcile loop

Per stratum: read what is declared, read what the project actually is, diff. Drift becomes an event plus a work item. Staleness lowers `confidence` and marks `observed_at` overdue. Never auto-fix upward: state may self-update, structure-vs-tech disagreement files a proposal, an orphan flags and stops.

Triggers, in priority order: on write, on cadence tick, when a human says "check the chassis", before any task that will mutate a stratum.

## Honesty rules

- `verified` means you looked at the artifact. A chassis full of verified lies is worse than an empty one.
- Never fabricate intent. An invented goal makes everything downstream look reasonable while it is wrong.
- Never bootstrap from memory. The folder wins; disagreement is a drift event.
- Log friction whenever the chassis cost you time it should not have. Zero friction lines means nobody is reading it.

## Law 11 — the one that bites hardest

Before asserting a thing does not exist, check the place it would exist. A remote repo, a device workspace and your own memory are three different places.

- A **directory listing is not a read.** Knowing a file's name and size tells you nothing about its content.
- **Never overwrite a file you have not read.** A whole-file write performed from memory is a guess wearing confidence. When an API demands a blob SHA, that is machinery enforcing this law — treat the refusal as a gift.
- **"I have no record of this" describes your memory, not the world.** Say what you checked, not what you failed to find.

Both halves matter. A fact drafted and left on one device is a fact the organisation does not have; a fact overwritten without reading is a fact the organisation has lost.
