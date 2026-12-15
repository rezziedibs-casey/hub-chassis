# Chassis

**A portable, multi-layered, graph-shaped memory for any project. Written for agents first, humans second.**

Version 2.2.0 · 15 Dec 2026 · supersedes *project-protocol v1*

---

## 1. What it is

A chassis is a folder that lives at the root of a project and holds the project's **shared memory**: what it is for, how it is built, how it runs, what is true right now, and what changed and why.

It is called a chassis because it is the same frame whether you are mounting a codebase, a company, a campaign or a book. It never pretends to be the body.

Three properties define it:

- **Multi-layered.** Layers, called *strata*, are derived per project, never a fixed list.
- **Graph-shaped.** Each stratum holds its own graph of typed nodes and typed edges. Strata link to each other through *anchors*.
- **Agent-owned.** The primary reader and writer is an AI agent on a phone, a desktop, a scout, or a voice surface. Humans review.

The chassis is not documentation. Documentation explains the project to someone who has a choice about reading it. The chassis is the operating structure of a project that several agents navigate, update and maintain.

---

## 2. The eleven laws

**L1 — One truth, one home.**
Every fact lives in exactly one node. Other places *reference* it, never copy it. Two homes means two truths means rot.

**L2 — Strata are earned, not assumed.**
A stratum exists only when it answers a **distinct stakeholder concern** on a **distinct change cadence**. Two strata answering the same concern merge. A project may have two strata or twelve.

**L3 — Everything traces up.**
Every node must reach an intent node through anchors, directly or transitively. An orphan node is scope creep by definition, and the reconcile loop flags it.

**L4 — Lower strata propose, upper strata decide.**
A change at the bottom may never silently rewrite the top. It files a proposal. This is enforced physically: proposals are branches and pull requests, decisions are merges.

**L5 — Every mutation is an event.**
Nothing is edited in place without a record. Append-only event log, plus an architecture decision record for anything with a *why* that a future reader needs.

**L6 — Invalidate, never delete.**
Facts carry two clocks: when they were true, and when we learned them. A stale fact becomes `valid_to: <date>`, it does not vanish. The history of what was true is the only thing that explains why the present is the way it is.

**L7 — Read cheap, write precise.**
An agent orients in three reads and stops. Writes are targeted edits to a single node block, never a whole-file rewrite.

**L8 — The files are the memory.**
The chassis is the only shared truth across surfaces. An agent's own memory is a warm, disposable cache. Anything learned that matters must be written into a stratum before the session ends, or it never happened.

**L9 — An unchassised repo is a bug.**
The first thing any agent does on any project it touches is check for a chassis. If there is none, it creates one. See §7.

**L10 — The chassis is a node too.**
The spec has a version, the instance pins it, and the chassis improves through a friction log. A protocol that never changes is a protocol nobody uses.

**L11 — Absence of evidence is not evidence of absence.**
Before asserting that a thing does not exist, check the place it would exist. A remote repo, a device workspace and an agent's memory are three different places, and an object can live in one and not the others. "I have no record of this" describes your memory, not the world.

Three corollaries, each earned from a real incident on 2026-12-14:

- **Write it home the moment it is true.** A fact drafted and left on one device is a fact the organisation does not have. Twelve days of unpushed conventions were reinvented slightly wrong.
- **Read the file before you replace the file.** An overwrite performed from memory is a guess wearing confidence. `create_or_update_file` demanding a blob SHA is this law enforced by machinery; treat a stale-SHA refusal as a gift.
- **A directory listing is not a read.** Knowing a file exists, or that a repo has no commits, tells you nothing about content in either direction.

L11 is what makes L8 survivable. L8 says the files are the memory; L11 says you must actually consult all of them, and keep them where every surface can.

---

## 3. Vocabulary

| Term | Meaning |
|---|---|
| **Chassis** | The whole `chassis/` folder attached to a project. |
| **Stratum** (pl. strata) | One layer: a concern + a cadence + a graph schema. |
| **Node** | A single unit of information in a stratum. One block, one id. |
| **Edge** | A typed relation between two nodes. |
| **Anchor** | An edge that crosses strata, usually `realizes` or `dependsOn`. |
| **Manifest** | `chassis/manifest.yaml` — which strata exist, how stale, who may write. |
| **Nav** | `chassis/nav.md` — the 150-word signpost. Also mirrored as `AGENTS.md` at repo root. |
| **Drift** | A difference between what the chassis declares and what the project actually is. |
| **Reconcile** | The loop that finds drift and turns it into work items. |
| **Friction** | Any point where the chassis cost an agent time it should not have. |
| **Ledger** | The account-level record of who touched which repo. `hub-ledger`. Not a chassis file; see §9.1. |

---

## 4. Strata

### 4.1 The earning test

Ask two questions of any candidate group of information:

1. **Whose concern is this?** If the answer is the same person asking the same question, it is the same stratum.
2. **What makes it change, and how often?** If the trigger and the rhythm differ, it is a different stratum.

A stratum that fails both tests merges into its neighbour. A stratum nobody ever opens gets deleted, not archived.

### 4.2 Default packs

Two starting packs. Neither is a mandate; both are a place to begin cutting.

**Software pack** (`packs/software.yaml`)

| Stratum | Concern | Cadence |
|---|---|---|
| `intent` | Why does this exist, what is it for | quarterly |
| `structure` | What are the parts and who owns them | monthly |
| `tech` | What is it built from, at which versions | weekly |
| `ops` | How does work actually move through it | weekly |
| `state` | What is true right now: deploys, incidents, load | daily |
| `evolution` | What we decided and what we learned | on event |

**Business / venture pack** (`packs/business.yaml`)

| Stratum | Concern | Cadence |
|---|---|---|
| `intent` | Mission, thesis, non-goals, definition of winning | quarterly |
| `offer` | What is sold, to whom, at what price | monthly |
| `engine` | Acquisition, delivery, retention flows | weekly |
| `org` | Roles, accountability, capacity | monthly |
| `finance` | Cash in, cash out, runway, commitments | weekly |
| `state` | Live numbers, open risks, obligations | daily |
| `evolution` | Bets made, bets killed, lessons | on event |

A holding company adds a stratum per operating unit plus one `capital` stratum above them all. A weekend script may keep only `intent` and `structure`.

**Non-repo projects.** A chassis needs a git repo to be worth having, because its value is history plus cross-surface reach. A one-off task, a campaign week or a research question that will not outlive its session gets no folder; write it to notes and let it go. When it earns a repo, it earns a chassis.

### 4.3 The unmapped list

Anything real that has no stratum goes into `manifest.yaml` under `unmapped:` with one line of description. The unmapped list is the backlog of the protocol itself. When three unmapped items share a concern, that is evidence a new stratum has earned its place.

---

## 5. Nodes and edges

### 5.1 Node format

Backstage-flavoured YAML. One node per block, deterministic order, so two agents editing the same file rarely collide.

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
    - type: dependsOn
      to: infra:eu-west-1
    - type: realizes
      to: intent:goal-orders-truth
  valid_from: 2026-03-01
  valid_to: null
  observed_at: 2026-12-14
  source: docker-compose.yml
  stamped_by: desktop:casey:session-4a1f
```

Two fields do the heavy lifting.

`confidence` is the honesty field. `verified` means an agent checked it against the artifact. `inferred` means it was guessed from a filename or a memory. `claimed` means a human said it and nobody checked. A chassis full of `verified` lies is worse than an empty one.

`why` is the anchor field. Every node states, in one line, what it serves. If it cannot, it is orphaned and L3 fires.

### 5.2 Edge types

Keep the set small and closed. Agents invent new relation types the moment the set is optional.

| Within a stratum | Across strata | Temporal |
|---|---|---|
| `dependsOn` | `realizes` | `supersedes` |
| `contains` | `constrains` | `derivedFrom` |
| `triggers` | `ownedBy` | `invalidates` |
| `produces` | `conflictsWith` | |
| `feeds` | `measuredBy` | |

`realizes` is the spine of the whole system: it is the answer to "why does this thing exist". `conflictsWith` is the most underused edge in project management and the one that saves the most money.

### 5.3 Bitemporality

Every node and every edge carries `valid_from`, `valid_to`, `observed_at`.

- `valid_to` set means: this stopped being true in the world.
- `observed_at` older than the stratum's cadence means: this is stale, do not trust it without checking.

Nothing is ever deleted. Query "what is true now" by filtering `valid_to: null`. Query "what was true in March" by filtering the range. The second question is the one that saves you during a post-mortem or a due diligence.

---

## 6. Navigation

### 6.1 The tiered read

An agent orienting in an unknown project reads, in order, and stops as soon as it has enough:

1. **`AGENTS.md`** at repo root — three lines, points at the chassis.
2. **`chassis/nav.md`** — under 150 words. What this is, what matters right now, where the bodies are.
3. **`chassis/manifest.yaml`** — which strata exist, their staleness, your authority on each.
4. **Exactly one stratum file** — the one relevant to the task.

Never read all strata to do one job. This is the C4 discipline: descend only as far as the question requires, and stop.

### 6.2 The tiered write

- Locate the node by `id`.
- Edit that one block. Never rewrite a whole file from memory.
- Append one line to `chassis/events.log`: timestamp, actor stamp, node id, action, reason.
- If the write touches a stratum above your authority, write to `chassis/proposals/` instead and stop.
- If the write was **destructive**, also append one summary line to `hub-ledger`. See §9.1.

### 6.3 Diátaxis discipline

Chassis files are **reference** only. No tutorials, no narrative, no opinion prose. The moment a stratum file becomes an essay, agents stop parsing it and humans stop updating it. Explanation belongs in `evolution`, as a decision record with a title and a date.

---

## 7. Bootstrap: first touch

This is law nine, and it is the ritual.

**Trigger.** Any agent on any surface touches a project — cloned, opened, handed a path, pointed at a repo — and there is no `chassis/` folder.

**Rule.** Do not ask permission to bootstrap. Do not ask permission to read. Create it, then report what you created in one line.

### The ritual

**Step 0 — Decide whether it earns a chassis.**
The project must outlive the session and be reachable by more than one surface. A throwaway script or a one-week question does not. Skip, and say so in one line.

**Step 1 — Probe (read-only, no writes).**
Read the signposts that exist: `README`, `AGENTS.md`, `CLAUDE.md`, package manifests and lockfiles, `docker-compose`, CI config, `pyproject` / `package.json` / `go.mod`, directory tree to depth two, the last fifty commits, open issues and their labels, any `docs/` index. For a non-code project: the pitch deck, the ledger export, the org chart, the contract list, the last meeting notes.

**Step 2 — Name the concerns.**
From the probe, write down who cares about what, and what makes each group of facts change. Group them. Cut anything nobody will ever open. Two or three strata is a normal answer for a small repo; six is a smell if nobody asked for six.

**Step 3 — Seed the minimum.**
Copy `template/` to `chassis/` and fill in:
- `nav.md` — the signpost, written from evidence, not aspiration.
- `manifest.yaml` — strata, cadences, authority, and the `unmapped:` list.
- `strata/intent.yaml` — goals, non-goals, constraints, success measures.
- `strata/structure.yaml` — the parts as you found them.
- `events.log` — one line: `chassis created`.

Everything else stays **unmapped** until it earns a file. An empty stratum file is worse than no stratum file: it looks authoritative and contains nothing.

**Step 4 — Mark the gaps as nodes.**
Every question the probe could not answer becomes a node with `status: unknown, confidence: inferred`. These are the first work items, and they are the most valuable thing the bootstrap produces.

**Step 5 — Land it.**
On a project repo: branch `agent/<name>/chassis-bootstrap`, commit, open a pull request. On a `hub-*` repo: direct to main is permitted by `hub-conventions`, because bootstrap ceremony on infra nobody is reviewing is friction with no safety gain. The chassis obeys its repo's branch rules, because it *is* part of the code.

### Two honesty rules

**Never fabricate intent.** If the project's purpose is not stated anywhere in the artifacts, write `status: unknown, confidence: inferred` and ask one question. A plausible invented goal is the single most damaging thing an agent can do to a project, because everything downstream will be built on it and look reasonable while it is wrong.

**Never bootstrap from a memory of the project.** Bootstrap from what is actually in the folder. If your memory disagrees with the repo, the repo wins and the disagreement is a drift event.

---

## 8. Identity and authority

### 8.1 Actor stamps

Every write carries `surface:agent:session`. Examples:

`phone:casey:s-4a1f` · `desktop:casey:s-88c2` · `scout:spike:s-1d07` · `iris:voice:s-9f3b`

The event log is one continuous audit trail regardless of who was holding the pen. Without this, "who changed the pricing model" is unanswerable.

### 8.2 Authority is per stratum, never per agent

Declared in the manifest. Four levels:

| Level | May do |
|---|---|
| `read` | Open it, cite it |
| `propose` | Append to `proposals/`, file a change request |
| `mutate` | Edit nodes, append events |
| `decide` | Merge proposals, change the manifest, bump the spec |

A typical shape:

```yaml
strata:
  - id: state
    authority: { phone: mutate, desktop: mutate, scout: mutate, iris: mutate }
  - id: tech
    authority: { phone: mutate, desktop: mutate, scout: propose, iris: propose }
  - id: intent
    authority: { phone: decide, desktop: decide, scout: propose, iris: propose }
```

A scout may keep the state stratum current all day and never touch intent. Same identity, different rights, because the risk is different.

### 8.3 Participation tiers by surface

Not every surface can reach the filesystem. The chassis degrades gracefully instead of failing.

- **Full** — reads and writes files, commits, pushes. Desktop, phone with the workspace bound.
- **Propose** — appends to `proposals/` and files a change request through an API or a message. Most scouts.
- **Ephemeral** — reads `nav.md` only, emits one event line. A voice round in the middle of a sentence.

An ephemeral contribution is still a contribution. A thing said out loud to a voice surface that changes the project must land in the log, or L8 says it never happened.

---

## 9. Home and transport

**The canonical copy is in git, on the remote.** Not on a device.

The reason is empirical: a scout lost access to a calendar for days because the only copy of the truth lived on a sleeping phone. A device sleeps. A remote does not. And a workspace folder that was never pushed is a memory only one agent has, which L11 says is not a memory, it is a rumour.

Git gives the chassis four things no folder on a device gives it:

1. **History as a first-class feature.** L5 for free — who, when, why, and a diff.
2. **Physical enforcement of L4.** A pull request *is* propose-then-decide.
3. **Offline tolerance.** A scout with no signal commits locally and pushes when it finds a bar.
4. **Zero-friction legibility.** Plain text, readable by every agent, no API, no token dance.

### Three rules that keep it alive

**Merge-friendly storage.** One node per block, keys in deterministic order, event log append-only, no reformatting passes. Otherwise two agents editing the same state file fight forever and the loser's work evaporates.

**Spec and instance are separate repos.** The laws, the edge vocabulary and the default packs live in this hub (`hub-chassis`). Each project carries its own strata and pins a spec version in its manifest. When the spec improves, projects upgrade deliberately rather than discovering mid-task that the ground moved.

**Ledgers split by cadence, never by topic.** Rules, inventory, and the account's record of work are three different churn rates sharing one account. Mixing them guarantees a conflict on the highest-churn one. See `hub-conventions` for the split.

### Where the chassis sits

- **Code project:** `chassis/` at the repo root, beside `src/`. Same branch, same review, same CI.
- **Non-code project:** the chassis *is* the repo. There is no code to keep it beside.
- **Holding company:** one chassis per unit, one chassis above them whose `structure` stratum is a graph of the other chassis.

### 9.1 The chassis and the hub ledger

Two records exist, and confusing them corrupts both.

| | `chassis/events.log` | `hub-ledger` |
|---|---|---|
| scope | one project | the whole account |
| answers | *why did this node change* | *who touched which repo* |
| unit | a node | a task |
| reader | whoever works on this project | whoever is debugging the account |
| lives in | the project repo | `hub-ledger` |

**Never mirror them.** Copying node events into the ledger is a second home for the same fact (L1), and the copy is stale before it is read.

**One edge joins them.** Any **destructive** action inside a project — `!delete`, `!force`, `!revert`, `!overwrite`, `!schema-drop` — emits exactly one summary line to `hub-ledger/events/`. An account-level black box must not be blind to a dropped database, and one line is cheap enough that agents will actually write it.

**Claims are not chassis events.** The ledger's `agents/<name>.yaml` records intent to work, present tense. A chassis records what became true. A claim with no matching chassis event and no matching commit is how you spot a task that died mid-flight, and that gap is a feature of having two registers rather than one.

---

## 10. Maintenance: the reconcile loop

Calendar cadences fail because nobody reconciles on a Sunday. Replace them with a **reconcile**: compare declared state to observed state, and emit the difference as work.

```
for each stratum:
    read what the chassis declares
    read what the project actually is
    diff
    drift  ->  event + work item
    stale  ->  mark observed_at overdue, lower confidence
```

**What "observed" means per stratum.**
Code: parse lockfiles, imports, CI configs, deploy targets, error budgets. Business: read the ledger export, the CRM, the ad account, the headcount. Intent: read the last decision records and ask whether anything realized still traces up.

**Drift is never auto-fixed upward.** A reconcile may update `state` on its own. A reconcile that finds the tech stratum disagreeing with `structure` files a proposal. A reconcile that finds a node with no path to intent flags an orphan and stops.

**Reconcile triggers, in priority order:**
- On write to a stratum (cheap, immediate, catches contradictions)
- On a scheduled tick per stratum cadence
- On a human saying "check the chassis"
- Before any agent starts a task that will mutate a stratum

---

## 11. Self-improvement

### 11.1 The friction log

`chassis/friction.log`. An agent appends a line whenever the chassis cost it time it should not have: a stratum that was the wrong cut, a node id it could not find, a schema field that never gets used, a bootstrap step that was impossible.

Friction is the only honest signal that a protocol is being used. Zero friction lines means nobody is reading it.

### 11.2 Decision records

`chassis/decisions/` holds architecture decision records in the standard shape: title, status, context, decision, consequences. Append only. A new record may `supersedes` an old one; it never edits it.

This is the `evolution` stratum in file form, and it is the part of the project that explains itself to a stranger in two years.

### 11.3 Version bumps

Monthly, or when the friction log gets long enough to hurt.

| Class | Scope | Effect |
|---|---|---|
| **Instance fix** | One project's strata | No bump. Edit, log the event. |
| **Pack fix** | A default stratum pack | Minor bump. Projects adopt at leisure. |
| **Spec fix** | Laws, edge vocabulary, node schema | Major bump. Requires a migration note in the hub. |

A spec change must answer one question before it is accepted: **which friction line in which project proves this is needed?** A protocol improvement with no friction behind it is a relitigation.

Additive changes take a minor bump even though they touch the spec, because no instance has to change to remain valid. 2.1.0 added L11 this way. 2.2.0 added §9.1 and the non-repo exemption this way: nothing written under 2.1.0 is wrong today.

**The version line must be changed in the same commit as the content.** A header that lags the body is drift the spec itself caused, and it was found on this file on 2026-12-15: the header said 2.1.0 while the changelog had no matching entry.

---

## 12. Prior art map

Nothing here was invented from nothing. What was taken, and from where:

| Borrowed from | What was taken | Why it is trustworthy |
|---|---|---|
| **ISO 42010** | View / concern as the unit of a layer | The formal standard for architecture description |
| **ArchiMate** | Business / application / technology strata, typed relations, the `realizes` relation | Twenty years of enterprise use |
| **C4 model** | Zoom discipline: descend only as far as the question needs, then stop | Simon Brown, widely adopted |
| **Backstage catalog** | Entities as small YAML with kind, owner, metadata, typed relations; scorecards over the graph | CNCF, running Spotify-scale catalogs |
| **Architecture Decision Records** | Append-only decision log, `supersedes` | Nygard's pattern, industry default |
| **Zep / Graphiti** | Bitemporal nodes and edges; invalidate rather than delete | Current best work on agent memory graphs |
| **GitOps** | Declared vs observed, drift as a work item | How infrastructure has been maintained for a decade |
| **AGENTS.md** | The signpost convention, cascading global → repo → folder | Open convention, tens of thousands of repos |
| **Diátaxis** | Reference-only files; never mix tutorial and reference | The standard for docs structure |
| **A-MEM** | Memory notes that link and evolve | Recent agentic-memory research |
| **Audit logs / black boxes** | Append-only, one actor per stream, gaps as signal | How every operations team reconstructs an incident |

**What is genuinely new:** the combination, and that the same chassis fits a codebase and a company. Layered views, typed graphs and agent navigation are each solved elsewhere. Cross-surface identity and per-stratum authority, in one portable artifact, are not.

---

## 13. Open questions

1. **Scorecards.** Backstage runs rules over its graph — "every service has an owner", "no orphan nodes". The chassis should have the same, run at reconcile time. Which rules are law and which are advisory?
2. **Query layer.** Once strata exceed a handful, agents will want to ask the graph questions rather than read files. A tiny local index, or a script answering `why <node>` and `blast-radius <node>`?
3. **Multi-project view.** For a holding structure, the parent chassis's `structure` stratum is a graph of child chassis. How does a parent read a child it does not own, and who arbitrates a conflict between two children?
4. **Cost of honesty.** `confidence: inferred` everywhere is accurate and unreadable. Where is the line between a useful chassis and an audit document?
5. **The hub's own chassis.** *Partly answered 2026-12-15.* `hub-ledger` now carries a chassis with three earned strata, which proved the ritual works on a five-file repo and produced two real friction lines. `hub-chassis` and `hub-conventions` still do not. Do they earn one, or is a spec its own instance?
6. **Phone-only limits.** Two hub operations need a desktop or a browser: renaming a repo, and anything requiring raw `PATCH` outside the MCP tool set. Discovered mid-task on 2026-12-15. Should the spec declare which operations need which surface, so agents stop discovering it by failing?
