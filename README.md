# MACHINA — Multi-Engine Build Machine

> A prompting framework for building complex, multi-domain projects with a team of specialized AI agents — each aspect of the project gets its own builder and critic, running on models matched to the work (vision, audio, code).

**MACHINA** is an evolution of the [Gauntlet Loop](https://github.com/mattshumer) prompting method (Matt Shumer, 2026) — "Claude of Duty" — fused with the collaborative design-first philosophy of [Superpowers](https://github.com/obra/superpowers) (obra). Where Gauntlet Loop runs a single builder + single critic, MACHINA assembles a **team of specialists** under a lead agent that plans, contracts, and integrates.

---

## The Idea

One builder + one critic works for single-domain artifacts (a website, a utility, a small game). But real projects have many domains: a game has mechanics, engine, graphics, audio, UI. A platform has backend, frontend, data, integrations. Each domain wants:

- a **specialist** who owns it,
- a **critic** with the right senses (vision to look at pixels, audio to listen to sound),
- a **model** matched to the work.

MACHINA is the orchestration layer that plans the whole, assigns the team, and loops until the whole thing is genuinely good — not just the parts.

## Roles

| Role | Function | Example model |
|---|---|---|
| **Lead (conductor)** | planning, dependency DAG, contract, integration | strongest model (e.g. deepseek-v4-pro) |
| **Specialist** ×N | builds one aspect | per capability (flash for fast, pro for hard) |
| **Aspect Critic** ×N | harsh blind A/B vs the bar, vision if visual, audio if sonic | vision model (e.g. qwen3.7-flash) |
| **Global Critic** | judges the INTEGRATED whole, fresh context | vision-capable model |
| *(optional)* **Audio Agent** | multimodal (Gemini / GPT-4o-audio via MCP) | per availability |

## Phases

1. **PLANNING** — lead picks an interaction mode (auto / ask on trade-offs / ask everything), generates the aspect list dynamically, and for each aspect defines: goal, bar (reference quality), required capability, builder model, critic model.
2. **CONTRACT** — lead writes `CONTRAKT.md`: file ownership per aspect, interface signatures, data formats — so aspects can run in parallel without collision.
3. **CONFIG** — lead appends agents to `opencode.json` (`machina_<aspect>`, `machina_<aspect>_critic`, `machina_global_critic`) with matched models.
4. **DAG EXECUTION** — lead detects dependencies between aspects; independent ones fan out in parallel, dependent ones wait. Each aspect loops builder → critic until its bar is met.
5. **INTEGRATION** — lead assembles the whole per the contract.
6. **FINAL CRITIQUE** — global critic judges the actual running artifact blind A/B vs the reference; the single biggest gap goes back to integration (or a specific aspect).
7. **LOOP** — until the bar is met or the human says stop.

## Key Rules

- **Critic never grades its own work** — separate agents, fresh context.
- **Critics inspect the ACTUAL artifact** — pixels, audio, tests, rendered output — never a builder summary.
- **Models matched to capability** — vision for visual judging, audio-capable for sound, fast models for grunt work.
- **Contract before parallelism** — aspects only touch their own files.
- **3–5 aspects max** — more means chaos and cost.
- **State lives in files** (`MACHINA_STATE.md`, `CONTRAKT.md`), not in context.

## Interaction Modes

Chosen at the start of planning, per project:

- **AUTO** — lead brainstorms aspects autonomously, presents the plan for approval.
- **TRADE-OFFS** — lead asks only about things with real trade-offs.
- **FULL** — full dialogue, lead asks about every aspect (superpowers-style brainstorming).

## Installation

MACHINA ships as an [OpenCode](https://opencode.ai) skill. Put it in your skills directory:

```bash
mkdir -p ~/.config/opencode/skills/machina
cp -r SKILL.md commands references ~/.config/opencode/skills/machina/
```

Then use it in a workspace:

```
/machina Build a retro space flight game at the level of the Death Star trench run
```

Or paste `references/prompt.md` directly into a fresh session and fill the `[PLACEHOLDERS]`.

## Repository Layout

```
machina/
├── SKILL.md                  — method documentation (roles, phases, rules)
├── commands/machina.md       — OpenCode slash command wrapper
└── references/
    ├── prompt.md             — the main lead prompt (with placeholders)
    ├── config-updater.md     — opencode.json agent templates + model matching guide
    └── state-template.md     — MACHINA_STATE.md template (plan, DAG, status)
```

## Credits

- **Gauntlet Loop** — prompting method by [Matt Shumer](https://twitter.com/mattshumer_) (@mattshumer_, somethingbig.ai): one prompt, a real harness, a critic that never grades its own work, and a loop that keeps going until the bar is met. This project is a direct evolution of that structure.
- **Superpowers** — skill framework by [obra](https://github.com/obra): design-first brainstorming before implementation, specs, and plans. MACHINA borrows the collaborative planning spirit and the "explore before you build" gate.
- Built by **Adam Siwek** with [Hermes](https://hermes-agent.nousresearch.com) as the orchestration buddy.

## License

MIT — use it, fork it, make it better.
