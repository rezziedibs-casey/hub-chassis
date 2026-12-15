# Changelog

## v2.2.0 — 2026-12-15 — the ledger boundary

Sire separated two things that had been collapsing into one: a **roster** (who is
busy now) and an **event tracker** (what was modified, by whom, when). The same
prompt also asked whether a chassis belongs on every project or only some.

**Added**
- **§9.1 The chassis and the hub ledger.** A table of scope, question answered,
  unit, reader and home. A rule against mirroring them (L1), and one edge that
  joins them: a destructive action inside a project emits one summary line to
  `hub-ledger`. Rationale — an account-level black box must not be blind to a
  dropped database, and one line is cheap enough that agents will write it.
- **§4.2 non-repo exemption** and **§7 step 0**: a chassis is earned by a project
  that outlives its session and is reachable from more than one surface. A
  one-week question gets notes, not a folder.
- **§7 step 5** now branches on repo class: pull request on project repos,
  direct-to-main on `hub-*`. The old wording contradicted `hub-conventions`, and
  the contradiction was logged as friction during a real bootstrap.
- **§11.3** the version line changes in the same commit as the body.
- Prior-art row for audit logs and black boxes: append-only, one actor per stream,
  gaps as signal.

**Changed**
- `hub-work` renamed to `hub-ledger` in every reference across the four hub repos.
  The remote rename itself is **pending** — no `PATCH /repos` route exists from the
  phone (see friction log in `hub-ledger/chassis/`).

**Found while doing this.** `SPEC.md` declared v2.1.0 in its header while
`CHANGELOG.md` had no 2.1.0 entry. The spec had drifted from its own history, which
is exactly the failure L11 describes, committed by an agent that updated one file and
not the other. Fixed here; the rule is now written down rather than trusted.

**Proved by this release.** `hub-ledger` bootstrapped its own chassis under L9 and
produced two genuine friction lines, both of which became §7 step 5 and §13.6. A
protocol that generates its own amendments from real use is working as designed.

## v2.0.1 — 2026-12-14 — the hub incident

Sire caught an agent confusing `hub-conventions` (rules) with a roster (facts),
and separately asserting a repo "was empty, nothing was destroyed" without
checking. Both were wrong in the same direction.

**What actually happened.** `hub-conventions` had zero commits on the remote. But
the conventions had been drafted on 2026-12-02 and sat in the phone's workspace
under `github/`, never pushed. So the repo was genuinely empty on GitHub and
genuinely not empty in the world. The agent read one and concluded the other.

That is law 8 failing at the level of the hub itself. The workspace was treated as
truth while being invisible to every other surface, and the remote was treated as
truth while being a mirror of nothing.

**Fixes.**

1. Three ledgers split and named: `hub-conventions` (how), `hub-registry` (what
   exists), `hub-work` (who is on what now). Their cadences differ by two orders of
   magnitude, so they cannot share a file.
2. `hub-work` uses one YAML file per agent. Two agents never write the same file,
   so the roster cannot conflict. An index generated from the files beats a
   hand-maintained table.
3. `SEED.md` added to `hub-conventions` — the whole structure in ~40 lines, for
   standing instructions on every surface. Re-introducing the hub is no longer the
   user's job.
4. Law 11, below.

**Corollary, proved on this file.** Thirteen minutes after writing law 11, an
agent "restored" this changelog by writing a new body over it, having read the
directory listing but not the existing content. The v2.0.0 entry was destroyed and
recovered from commit `10ff7f3`. The overwrite is the bug; the recovery is the
proof. A law that catches a real incident within one working session of being
written is load-bearing, not decorative.

## v2.0.0 — 2026-12-14

First canonical release. Supersedes *project-protocol v1* (the five-layer
`PROTOCOL/` folder).

**Added**
- Law 6, bitemporality: `valid_from` / `valid_to` / `observed_at` on every node and
  edge. Facts are invalidated, never deleted. *(from Zep / Graphiti temporal
  knowledge graphs)*
- Law 9, bootstrap on first touch: an unchassised repo is a bug.
- `confidence: verified | inferred | claimed` on every node.
- The `unmapped:` list as the protocol's own backlog.
- Actor stamps `surface:agent:session`, and per-stratum authority
  (`read` / `propose` / `mutate` / `decide`).
- Participation tiers so an ephemeral surface still contributes.
- Reconcile loop replacing calendar cadences. *(from GitOps)*
- Decision records as the file form of the evolution stratum. *(from ADRs)*
- `AGENTS.md` mirror of the signpost. *(from the AGENTS.md convention)*
- Scorecards listed as an open question. *(from Backstage)*

**Changed**
- Layers are no longer a fixed five. Strata are earned by a distinct stakeholder
  concern on a distinct cadence. *(concern test from ISO 42010, strata shape from
  ArchiMate)*
- Node shape is Backstage-flavoured YAML: one node per block, deterministic key
  order, merge-friendly.
- Navigation is explicitly tiered with a stop rule. *(zoom discipline from C4)*
- Chassis files are reference-only; explanation moves to decision records.
  *(Diátaxis)*
- Canonical home is git on the remote, not a device.

**Migration from v1**

| v1 | v2 |
|---|---|
| `PROTOCOL/` | `chassis/` |
| `NAV.md` | `nav.md` + mirrored `AGENTS.md` at repo root |
| `MANIFEST.yaml` | `manifest.yaml` + `unmapped:` |
| `layers/` (fixed five) | `strata/` (earned) |
| `anchors/` | `why:` field + cross-stratum `realizes` edges |
| `meta/friction.log` | `friction.log` (unchanged in spirit) |
| monthly review by calendar | reconcile loop, drift as work items |

No project has adopted v1 in git, so no instance migration is required.

## Law 11 — absence of evidence is not evidence of absence

Before asserting that a thing does not exist, check the place it would exist. A
remote repo, a workspace folder and an agent's memory are three different places,
and an object can live in one and not the others. "I have no record of this"
describes your memory, not the world.

The inverse also holds and is more dangerous: **a fact that matters must be written
to the canonical home the moment it is created.** Drafting conventions and leaving
them on one device for twelve days is how an organisation loses its own rules and
then reinvents them slightly wrong.

The third clause, added after the corollary above: **read the file before you
replace the file.** An overwrite performed from memory is a guess wearing
confidence.
