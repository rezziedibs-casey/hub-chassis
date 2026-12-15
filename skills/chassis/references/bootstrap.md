# Bootstrap ritual (law 9)

Reference for `skills/chassis`. Use when a project has no `chassis/` folder.

**Trigger.** Any agent on any surface touches a project — cloned, opened, handed a
path, pointed at a repo — and there is no `chassis/`.

**Rule.** Do not ask permission. Create it, then report what you created in one line.

## Step 0 — does it earn a chassis?

The project must outlive the session and be reachable from more than one surface. A
throwaway script or a one-week question gets notes, not a folder. Say so in one line
and move on.

## Step 1 — Probe (read-only, no writes)

Code: `README`, `AGENTS.md`, `CLAUDE.md`, manifests and lockfiles, `docker-compose`, CI
config, `pyproject` / `package.json` / `go.mod`, tree to depth two, last 50 commits,
open issues and labels, any `docs/` index.

Non-code: pitch deck, ledger export, org chart, contract list, last meeting notes.

## Step 2 — Name the concerns

Who cares about what, and what makes each group of facts change. Group them. Cut what
nobody will open. Two or three strata is a normal answer for a small repo; six
unasked-for is a smell.

## Step 3 — Seed the minimum

Copy `template/` into `chassis/` and fill:

- `nav.md` — the signpost, written from evidence, not aspiration.
- `manifest.yaml` — strata, cadences, authority, `unmapped:` list.
- `strata/intent.yaml` — goals, non-goals, constraints, success measures.
- `strata/structure.yaml` — the parts as you found them.
- `events.log` — one line: `chassis created`.

Everything else stays **unmapped** until it earns a file. An empty stratum file is worse
than none: it looks authoritative and contains nothing.

## Step 4 — Mark the gaps as nodes

Every question the probe could not answer becomes `status: unknown, confidence: inferred`.
These are the first work items and the most valuable output of a bootstrap.

## Step 5 — Land it

Project repo → branch `agent/<name>/chassis-bootstrap`, commit, open a pull request.
`hub-*` repo → direct to main, permitted by `hub-conventions`; bootstrap ceremony on
infra nobody reviews is friction with no safety gain.

The chassis obeys its repo's branch rules, because it *is* part of the code.

## Two honesty rules

**Never fabricate intent.** If the purpose is not stated in the artifacts, write
`status: unknown, confidence: inferred` and ask one question. A plausible invented goal
is the most damaging thing an agent can do to a project: everything downstream gets
built on it and looks reasonable while it is wrong.

**Never bootstrap from a memory of the project.** Bootstrap from what is in the folder.
If your memory disagrees with the repo, the repo wins and the disagreement is a drift
event.
