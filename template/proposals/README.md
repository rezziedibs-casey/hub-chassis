# proposals

Where a surface writes when a stratum is above its authority (L4).

One file per proposal, named `<YYYY-MM-DD>-<slug>.md`:

```markdown
# <what you want to change>
proposed_by: <surface:agent:session>
date: <YYYY-MM-DD>
target: <node-id or stratum>
action: add | update | invalidate | new-stratum
reason: <one paragraph — evidence, not opinion>
evidence: <file path, URL, log line, measurement>
impact: <what breaks if this is not done, and what breaks if it is>
```

A proposal becomes real only through a merge by someone with `decide` on that
stratum. Never edit the target stratum directly from here.
