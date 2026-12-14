# Changelog

## v2.0.0 — 2026-12-14

Adopted the name **Chassis**. Rewritten from the five-layer draft after surveying
prior art. Nine steals, credited in `SPEC.md` §9:

- ISO 42010 — a stratum is a view chosen because a stakeholder has a concern.
- ArchiMate — typed relations, and `realizes` as the traceability edge.
- C4 — descend and stop. Navigation is a zoom discipline, not a search.
- Backstage — entities as small YAML with `kind`, `owner`, typed relations.
- ADR — decisions append-only; a new record supersedes, never edits.
- Zep / Graphiti — bitemporal facts. Edges are invalidated, never deleted.
- GitOps — maintenance is a reconcile loop, not a calendar invite.
- AGENTS.md convention — the signpost mirrors so foreign agents find it free.
- Diátaxis — stratum files are reference. Never tutorial, never explanation.

Added law 9 (an unchassised repo is a bug) and law 10 (never fabricate intent).

## v2.0.1 — 2026-12-14 — the hub incident

Sire caught an agent confusing `hub-conventions` (rules) with a roster (facts),
and separately asserted a repo "was empty, nothing was destroyed" without
checking. Both were wrong in the same way.

**What actually happened.** `hub-conventions` had zero commits on the remote. But
the conventions had been drafted on 2026-12-02 and sat in the phone's workspace
under `github/`, never pushed. So the file was genuinely empty on GitHub and
genuinely not empty in the world. The agent read one and concluded the other.

That is law 8 failing at the level of the hub itself. The workspace was treated
as truth while being invisible to every other surface, and the remote was treated
as truth while being a mirror of nothing.

**Fixes.**

1. Three ledgers split and named: `hub-conventions` (how), `hub-registry` (what
   exists), `hub-work` (who is on what now). Cadences differ by two orders of
   magnitude, so they cannot share a file.
2. `hub-work` uses one YAML file per agent. Two agents never write the same file,
   so the roster cannot conflict. An index generated from the files beats a
   hand-maintained table.
3. `SEED.md` added to `hub-conventions` — the whole structure in ~40 lines, for
   standing instructions on every surface. Re-introducing the hub is no longer
   the user's job.
4. New law 11, below.

## Law 11 — absence of evidence is not evidence of absence

Before asserting that a thing does not exist, check the place it would exist.
A remote repo, a workspace folder and an agent's memory are three different
places, and an object can live in one and not the others. "I have no record of
this" describes your memory, not the world.

The inverse also holds and is more dangerous: **a fact that matters must be
written to the canonical home the moment it is created.** Drafting conventions
and leaving them on one device for twelve days is how an organisation loses its
own rules and then reinvents them slightly wrong.

