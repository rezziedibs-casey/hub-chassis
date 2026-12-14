# Changelog

## 2.0.0 — 2026-12-14

First canonical release. Supersedes *project-protocol v1* (the five-layer `PROTOCOL/` folder).

**Added**
- Law 6, bitemporality: `valid_from` / `valid_to` / `observed_at` on every node and edge. Facts are invalidated, never deleted. *(from Zep / Graphiti temporal knowledge graphs)*
- Law 9, bootstrap on first touch: an unchassised repo is a bug.
- `confidence: verified | inferred | claimed` on every node.
- The `unmapped:` list as the protocol's own backlog.
- Actor stamps `surface:agent:session`, and per-stratum authority (`read` / `propose` / `mutate` / `decide`).
- Participation tiers so an ephemeral surface still contributes.
- Reconcile loop replacing calendar cadences. *(from GitOps)*
- Decision records as the file form of the evolution stratum. *(from ADRs)*
- `AGENTS.md` mirror of the signpost. *(from the AGENTS.md convention)*
- Scorecards listed as an open question. *(from Backstage)*

**Changed**
- Layers are no longer a fixed five. Strata are earned by a distinct stakeholder concern on a distinct cadence. *(concern test from ISO 42010, strata shape from ArchiMate)*
- Node shape is Backstage-flavoured YAML: one node per block, deterministic key order, merge-friendly.
- Navigation is explicitly tiered with a stop rule. *(zoom discipline from C4)*
- Chassis files are reference-only; explanation moves to decision records. *(Diátaxis)*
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
