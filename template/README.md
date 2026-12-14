chassis/
  nav.md              # 150-word signpost. Read second.
  manifest.yaml       # strata, cadences, authority, unmapped. Read third.
  strata/
    intent.yaml       # one file per earned stratum
    structure.yaml
  events.log          # append-only. Every mutation, one line.
  friction.log        # append-only. Where the chassis wasted your time.
  decisions/          # ADRs — the evolution stratum in file form
  proposals/          # writes above your authority land here

Copy this folder to <project>/chassis/ and mirror template/AGENTS.md to the
repo root. Then run the bootstrap ritual: SPEC.md §7.
