---
name: machina
description: "MACHINA: multi-engine build machine. Whole-project planning → team of specialist agents per aspect (builder+critic with models matched to capability) → DAG execution → integration + global critic. For large projects where gauntlet-loop is not enough."
---

# MACHINA — Multi-Engine Build Machine

An evolution of the Gauntlet Loop for projects with multiple independent domains (games, apps with engine+graphics+audio+UI+network, multi-module systems). Instead of one builder and one critic, MACHINA assembles a **team of specialists** for the specific project: each aspect gets its own builder agent + its own critic running a model matched to the required capability (vision, audio, code).

**Name:** MACHINA, because it's a multi-engine build machine — each engine (aspect) runs on its own fuel (model), and the lead wires them together into a working whole.

## When to use

- The project has 3+ distinct domains (e.g. game: mechanics, graphics, audio, UI)
- Each domain needs a different model capability (vision critic for graphics, multimodal audio agent, etc.)
- Gauntlet Loop with a single builder is not enough (queue, context, domain mixing)

For simple projects (1-2 files, one domain) use plain gauntlet-loop — MACHINA is overkill.

## Roles (5)

| Role | Function | Model (example) |
|---|---|---|
| **Lead (conductor)** | planning, dependency DAG, contract, integration | strongest model (e.g. deepseek-v4-pro) |
| **Specialist** ×N | builds its aspect | per aspect capability |
| **Aspect Critic** ×N | harsh, blind A/B vs bar, vision if visual | vision-capable model (e.g. qwen3.7-flash) |
| **Global Critic** | judges the WHOLE after integration | vision-capable model, fresh context |
| *(optional)* **Audio Agent** | multimodal (Gemini/GPT-4o-audio via MCP) | per availability |

## Phases

1. **PLANNING** — lead picks the interaction mode, dynamically generates the aspect list; for each: goal, bar (reference), capability, builder model, critic model
2. **CONTRACT** — lead writes `CONTRACT.md`: interfaces, signatures, formats, file ownership
3. **CONFIG** — lead appends agents to `opencode.json`
4. **DAG EXECUTION** — dependencies between aspects; independent ones run in parallel (fan-out), each in a builder→critic loop
5. **INTEGRATION** — lead assembles the whole per the contract
6. **FINAL CRITIQUE** — global critic judges the whole, blind A/B vs reference, names the single biggest gap
7. **LOOP** — until the bar is met or Adam says stop

## Interaction mode (chosen at the start of planning)

Lead picks ONE of three modes (or asks Adam if unclear):

- **AUTO** — lead brainstorms aspects on its own, no questions; presents the plan for approval
- **TRADE-OFFS** — lead asks only about things that are genuinely ambiguous / have a real trade-off
- **FULL** — full dialogue, lead asks about every aspect (superpowers-style brainstorming)

Choice depends on the project: small and well-defined → AUTO; large and creative → FULL.

## Dependencies (DAG)

Lead detects dependencies between aspects (e.g. audio ← mechanics, graphics ← engine) and builds a graph:
- **independent aspects** → run in parallel (subagent fan-out)
- **dependent** → only after their dependencies
- An aspect starts when its dependencies have a closed contract + working draft

## Contract (CONTRACT.md)

Written by the lead before execution. Contains:
- file ownership list per aspect (no collisions)
- function signatures / interfaces between aspects
- data formats (e.g. JSON state, asset paths)
- quality bar per aspect (what the critic compares against)

## opencode.json config

Lead appends agents in phase CONFIG using the pattern:
`machina_<aspect>` (specialist) and `machina_<aspect>_critic` (critic), plus `machina_global_critic`.

⚠️ **Editing opencode.json requires an opencode session restart.** The skill must handle this cycle:
1. Lead appends agents to the config
2. Adam restarts the opencode session (new session in the same workspace)
3. `/machina continue` — lead reads state from `MACHINA_STATE.md` and continues

## Limits and costs

- Skill proposes **3-5 aspects max** (more = chaos + cost)
- Before the full fan-out the lead asks for approval (if the mode allows)
- Token budget: lead keeps `MACHINA_STATE.md` as external memory so it doesn't hold everything in context

## State files (in the project workspace)

- `MACHINA_STATE.md` — plan, DAG, status of each aspect (planned/active/done/blocked), model per agent
- `CONTRACT.md` — the contract between aspects

## Critique

- An aspect critic NEVER grades its own work (separate agent, fresh context)
- Critics inspect the ACTUAL artifact (pixels, audio, tests, rendered page) — never a builder summary
- Blind A/B vs the bar, names the SINGLE biggest gap, sends it back to the builder
- The global critic does the same at the WHOLE level after integration

## Pitfalls

- Don't mix roles in one agent (specialist ≠ critic)
- Don't let aspects write to each other's files (contract!)
- Multimodal audio may not work through opencode.json → fallback LLM + tools (MusicGen, Suno API)
- Session restart needed after config edits — without it the new agents don't exist
- Don't test on an active project
