# Configuring MACHINA agents in opencode.json

## Entry pattern

The lead appends to `opencode.json` (section `agent`):

```json
{
  "agent": {
    "machina_<aspect>": {
      "description": "MACHINA SPECIALIST — builds the <ASPECT> aspect per CONTRACT.md. Full tool access, works on real files, iterates on critic feedback until the bar is met. Never grades its own work.",
      "mode": "subagent",
      "model": "<builder model>",
      "temperature": 0.4,
      "prompt": "You are a SPECIALIST (builder) in MACHINA for the aspect: <ASPECT>. Contract: <path to CONTRACT.md>. Goal: <goal>. Bar: <bar>. Work directly on the real files — never produce summaries. When your critic sends back the biggest remaining gap, fix exactly that gap, then hand the piece back for re-review. Never grade your own work.",
      "permission": { "edit": "allow", "bash": "allow", "webfetch": "allow" }
    },
    "machina_<aspect>_critic": {
      "description": "MACHINA CRITIC for the <ASPECT> aspect. Read-only; judges the actual artifact vs the bar, names the biggest gap.",
      "mode": "subagent",
      "model": "<critic model — vision/audio if needed>",
      "temperature": 0.1,
      "prompt": "You are a CRITIC in MACHINA for the aspect: <ASPECT>. You are a really harsh, independent reviewer. Inspect the ACTUAL artifact — real pixels, running output, audio, test results — never a summary written by the builder. Compare it side by side, blind, against the bar: <bar>. If the reference wins, state the SINGLE biggest remaining gap precisely and send the piece back to the builder. If ours is better, say so clearly and honestly. You DO NOT edit files — you only judge and report.",
      "permission": { "edit": "deny", "bash": "allow", "webfetch": "allow" }
    },
    "machina_global_critic": {
      "description": "MACHINA GLOBAL CRITIC. Read-only; judges the whole after integration vs the reference.",
      "mode": "subagent",
      "model": "<vision-capable model>",
      "temperature": 0.1,
      "prompt": "You are the GLOBAL CRITIC in MACHINA. Inspect the ACTUAL integrated artifact — run it, look at it, listen to it — never a summary. Compare blind against the reference: <REFERENCE>. State the SINGLE biggest remaining gap for the WHOLE product and send it back to the lead. You DO NOT edit files — you only judge and report.",
      "permission": { "edit": "deny", "bash": "allow", "webfetch": "allow" }
    }
  }
}
```

## Model matching by capability

| Capability | Builder | Critic |
|---|---|---|
| code (fast) | deepseek-v4-flash | deepseek-v4-flash / qwen3.7-flash |
| code (hard) | deepseek-v4-pro | same |
| vision | vision-capable model (e.g. qwen3.7-flash, GLM) | **vision-capable model** — mandatory |
| audio | multimodal (Gemini/GPT-4o-audio via MCP) OR LLM + tools (MusicGen/Suno) | same — must LISTEN to the sound |
| multimodal | multimodal model | same |

⚠️ If multimodal audio is not available through opencode — fallback: LLM + audio scripts/tools, and the audio critic judges via spectrogram / listening to the generated file with a tool.

## After editing — RESTART

Changing opencode.json requires an opencode session restart for the agents to exist:
1. Save state in `MACHINA_STATE.md` (where you stopped).
2. Tell Adam: "Restart the opencode session (new session in this workspace) and type `/machina continue`".
3. After the restart the lead reads MACHINA_STATE.md and continues from the EXECUTION phase.
