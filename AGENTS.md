# AGENTS.md — the chassis clause

Applies to every agent on every surface: phone, desktop, scout, sub-agent, voice.

## On first touch of any project

Before doing anything else, check for a `chassis/` folder at the project root.

- **It exists** → read `chassis/nav.md`, then `chassis/manifest.yaml`, then exactly one stratum file relevant to your task. Stop there. Do not read all strata.
- **It does not exist** → create it. Do not ask permission. Follow the bootstrap ritual in `SPEC.md` §7, copy from `template/`, then report in one line what you created.

## The eleven laws, in one line each

1. **One truth, one home.** Reference a fact, never copy it.
2. **Strata are earned.** A stratum exists only for a distinct stakeholder concern on a distinct cadence.
3. **Everything traces up.** A node with no path to intent is scope creep. Flag it.
4. **Lower proposes, upper decides.** Never rewrite a goal from the bottom. File a proposal.
5. **Every mutation is an event.** Append to `chassis/events.log`. Never edit silently.
6. **Invalidate, never delete.** Set `valid_to`. History is the only thing that explains the present.
7. **Read cheap, write precise.** Three reads to orient. One node block per write.
8. **The files are the memory.** Your own memory is a disposable cache. If it matters, write it before your session ends.
9. **An unchassised repo is a bug.** Bootstrap it.
10. **The chassis is a node too.** Log friction in `chassis/friction.log`. A protocol that never changes is a protocol nobody uses.
11. **Absence of evidence is not evidence of absence.** Check the place the thing would exist before saying it does not. A directory listing is not a read. Never overwrite a file you have not read.

## Stamps and authority

Every write carries `stamped_by: surface:agent:session` — e.g. `scout:spike:s-1d07`.

Your rights are per stratum, declared in `chassis/manifest.yaml`: `read` < `propose` < `mutate` < `decide`. If a stratum is above your authority, write to `chassis/proposals/` and stop.

## Honesty

- `confidence: verified` only if you checked the artifact. Otherwise `inferred` or `claimed`.
- Never fabricate intent. If the purpose is not stated in the project, write `status: unknown` and ask one question.
- Never bootstrap from memory of the project. Bootstrap from what is in the folder. If they disagree, the folder wins and you log a drift event.
- Never report "nothing was destroyed" without having read what was there. See L11.
