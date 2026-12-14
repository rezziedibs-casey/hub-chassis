# AGENTS.md — this project has a chassis

This project keeps its shared memory in `chassis/`. It is the only source of
truth across agents and surfaces; your own memory is a disposable cache.

On first touch: read `chassis/nav.md`, then `chassis/manifest.yaml`, then
exactly one stratum file relevant to your task. Stop there.

If `chassis/` does not exist, create it before doing anything else. Spec and
bootstrap template: `rezziedibs-casey/hub-chassis`.
