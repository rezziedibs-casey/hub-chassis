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

- About to work on a project with no `chassis/` → bootstrap it (`references/bootstrap.md`). Do not ask permission.
- Need to know what a project is, what is true now, who owns what → tiered read.
- Learned something durable → write it to a stratum before the session ends.
- Asked to check, tidy or reconcile → `references/records.md`.

## The tiered read

Read in order, stop as soon as you have enough. Never read all strata for one job.

1. `AGENTS.md` at repo root — points at the chassis.
2. `chassis/nav.md` — under 150 words.
3. `chassis/manifest.yaml` — strata, staleness, your authority.
4. **Exactly one** `chassis/strata/<x>.yaml`.

## The tiered write

1. Find the node by `id`.
2. Edit that one block. Never rewrite a file from memory.
3. **After the write succeeds**, append to `chassis/events.log`:
   `<iso8601> | <surface:agent:session> | <node-id> | <action> | <reason>`
4. Stratum above your authority → write `chassis/proposals/<date>-<slug>.md` and stop.
5. **Destructive** (`!delete !force !revert !overwrite !schema-drop`) → also one summary
   line to `hub-ledger/events/<UTC-date>/<agent>.log`.

An event written before its action is a prediction, not a record. **Ordering beats
intent:** drafting a line while composing the commit it describes is faster and produces
exactly that failure. Write the file, then write the line. Never both at once.

## Write and delete safety

These exist because on 2026-12-15 an agent destroyed two files while writing the rules
meant to prevent it, and lost two more lines by deleting a copy it had not read.

- **Never overwrite a file you have not read this session.** Pass its returned SHA.
- **Read back after every whole-file write and check the byte count.** A write can be
  cut off mid-content and still report `succeeded` with a real commit SHA — the API
  commits whatever arrives. The success response is not evidence of completeness.
- **Keep one write under ~6KB.** Bigger file, write less of it or split it.
- **Rotate an append-only register at ~8KB.** There is no append, so every append is a
  whole-file rewrite, and a log past the safe write size can only be extended
  destructively. Move whole segments to `archive/` unchanged, log it as `!archive`.
- **Before deleting a file, read it.** A stale copy is not automatically a worse copy —
  it can hold the only version of a line dropped upstream during a rewrite. Carry unique
  content forward, then delete, then log the carry.
- **A failed write is an event.** Retry it or report it; dropping it leaves a gap that
  reads as nothing having happened.
- **Never describe a fix you have not applied.** Say what you did, with the SHA.

## Node and edge shape

See `references/schema.md`. Two fields do the heavy lifting: `confidence` is the honesty
field, `why` is the anchor. A node that cannot state its `why` is orphaned and law 3
fires. The edge set is **closed** — do not invent types.

## The eleven laws

One truth one home · strata earned · everything traces up · lower proposes upper decides
· every mutation an event · invalidate never delete · read cheap write precise · the
files are the memory · unchassised is a bug · the chassis is a node too · absence of
evidence is not evidence of absence.

Full text: `hub-chassis/SPEC.md` §2.
