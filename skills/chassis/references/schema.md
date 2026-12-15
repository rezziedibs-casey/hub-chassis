# Node and edge schema

Reference for `skills/chassis`. Canonical source is `hub-chassis/schema/node.yaml`;
this is the readable form.

## Node

Backstage-flavoured YAML. One node per block, keys in deterministic order, so two
agents editing the same file rarely collide.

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

Two fields do the heavy lifting.

`confidence` is the honesty field. `verified` means an agent checked the artifact.
`inferred` means guessed from a filename or a memory. `claimed` means a human said it
and nobody checked. A chassis full of `verified` lies is worse than an empty one.

`why` is the anchor field. Every node states in one line what it serves. If it cannot,
it is orphaned and law 3 fires.

## Edges (closed set)

| Within a stratum | Across strata | Temporal |
|---|---|---|
| `dependsOn` | `realizes` | `supersedes` |
| `contains` | `constrains` | `derivedFrom` |
| `triggers` | `ownedBy` | `invalidates` |
| `produces` | `conflictsWith` | |
| `feeds` | `measuredBy` | |

`realizes` is the spine of the system: it answers "why does this thing exist".
`conflictsWith` is the most underused edge in project management and the one that saves
the most money.

Keep the set closed. Agents invent new relation types the moment the set is optional,
and a graph with twelve one-off edge kinds cannot be queried.

## Bitemporality

Every node and edge carries `valid_from`, `valid_to`, `observed_at`.

- `valid_to` set means this stopped being true in the world.
- `observed_at` older than the stratum's cadence means this is stale; do not trust it
  without checking.

Nothing is ever deleted. Query *what is true now* with `valid_to: null`. Query *what was
true in March* with a range. The second question is the one that saves you during a
post-mortem or a due diligence.
