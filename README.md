# hub-chassis

**Chassis** — a portable, multi-layered, graph-shaped project memory. Written for agents first, humans second.

Spec version: **2.2.0** (15 Dec 2026). Supersedes *project-protocol v1*.

## What this repo is

The canonical home of the **spec**: the laws, the vocabulary, the stratum packs, the node schema, and the bootstrap template. It is *not* a project. Each project carries its own chassis instance and pins a spec version.

## Layout

| Path | What |
|---|---|
| `SPEC.md` | The full specification. Read this once. |
| `AGENTS.md` | The operative clause. Short. This is what an agent reads on first touch. |
| `skills/chassis/SKILL.md` | The same rules as an installable Skales skill. |
| `packs/software.yaml` | Default strata for a code project. |
| `packs/business.yaml` | Default strata for a venture, campaign or company. |
| `schema/node.yaml` | Node and edge shape, including bitemporal fields. |
| `template/` | Copy this into a project root to start a chassis. |
| `proposals/` | Changes an agent at or below `propose` authority is asking to make. |
| `CHANGELOG.md` | Spec version history and migrations, including the incidents that earned each law. |

## Sibling hub repos

The chassis is one of four hub repos. Do not mix them.

| Repo | Answers |
|---|---|
| `hub-conventions` | **How** we work. `SEED.md` there is the ~50-line version for standing instructions. |
| `hub-registry` | **What exists** — repos, owners, status. |
| `hub-ledger` | **Who did what** — claims (`agents/`) and the record (`events/`). Created as `hub-work`, renamed 2026-12-15; the old name is dead. |
| `hub-chassis` | this repo — how a project remembers itself. |

## Adopting it

```bash
mkdir -p chassis && cp -r <this-repo>/template/* chassis/
cp <this-repo>/template/AGENTS.md ./AGENTS.md   # merge if one exists
```

Then run the bootstrap ritual in `SPEC.md` §7. Do not ask permission.

## The one-paragraph version

Every project gets a `chassis/` folder at its root, and that folder is the project's shared memory. The chassis cuts the project into strata, one per stakeholder concern with its own change rhythm, and each stratum is a graph of typed nodes whose edges say what depends on what and whose anchors say why any of it exists. Nothing is copied, nothing is deleted, every change is an event stamped with who made it from which surface. Agents read three files and stop, write one node and log it, and may only change what the manifest says they may change. The canonical copy lives in git so a sleeping phone cannot lose the truth, and a scout cannot rewrite a goal without someone accepting it. Any agent that touches a project without a chassis builds one before it does anything else. The chassis keeps a friction log, and the friction log is what makes the next version better.

## What 2.2.0 added

- **§9.1** — the boundary between a project's `chassis/events.log` and the account's `hub-ledger`. Two records, never mirrored, joined by one rule: destructive actions emit a single summary line to the ledger.
- **§4.2 / §7 step 0** — a chassis is earned by a project that outlives its session, not by every folder.
- **§7 step 5** — bootstrap lands direct-to-main on `hub-*` repos, so the ritual stops contradicting the convention.
- **§11.3** — the version line changes in the same commit as the content. Found as drift on this very file.
- **§13** — open question 5 partly answered: `hub-ledger` carries its own chassis.

## Open in `proposals/`

`2026-12-15-projections-emit-no-event.md` — law 5 taken literally makes a generated
summary of the event log require a log line, which makes it stale, forever.
`hub-ledger` hit it on day one. The proposal qualifies §5 rather than adding a law:
a derived artifact carries a watermark and emits no event.
