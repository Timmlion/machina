# MACHINA_STATE.md — project state template

The lead maintains this file in the project workspace for the whole MACHINA cycle.

```markdown
# MACHINA STATE — <PROJECT>

## Plan
- **Goal:** <what we are building>
- **Reference/bar:** <reference>
- **Interaction mode:** AUTO / TRADE-OFFS / FULL

## Aspects

### <ASPECT 1>
- **Goal:** ...
- **Bar:** ...
- **Capability:** code | vision | audio | multimodal
- **Builder model:** ...
- **Critic model:** ...
- **Dependencies:** (none / <ASPECT 2>)
- **Status:** planned | active | done | blocked
- **Files:** (per contract)
- **Last round:** (critic result, gap)

### <ASPECT 2>
...

## DAG (execution order)
1. <ASPECT 1> (start: immediately)
2. <ASPECT 2> (start: after ASPECT 1)
...

## Global critic
- **Last review:** ...
- **Biggest gap:** ...
- **Rounds:** ...

## Log
- <date>: phase 1 planning — 4 aspects, DAG defined
- <date>: phase 3 config — agents appended, waiting for session restart
- ...
```
