# Konfiguracja agentów MACHINA w opencode.json

## Wzorzec wpisu

Lead dopisuje do `opencode.json` (sekcja `agent`):

```json
{
  "agent": {
    "machina_<aspect>": {
      "description": "SPECJALISTA MACHINA — buduje aspekt <ASPECT> wg CONTRAKT.md. Ma pełny dostęp do narzędzi, pracuje na realnych plikach, iteruje na feedbacku krytyka aż osiągnie bar. Nigdy nie ocenia własnej pracy.",
      "mode": "subagent",
      "model": "<model buildera>",
      "temperature": 0.4,
      "prompt": "You are a SPECIALIST (builder) in MACHINA for the aspect: <ASPECT>. Contract: <ścieżka do CONTRAKT.md>. Goal: <cel>. Bar: <bar>. Work directly on the real files — never produce summaries. When your critic sends back the biggest remaining gap, fix exactly that gap, then hand the piece back for re-review. Never grade your own work.",
      "permission": { "edit": "allow", "bash": "allow", "webfetch": "allow" }
    },
    "machina_<aspect>_critic": {
      "description": "KRYTYK MACHINA aspektu <ASPECT>. Read-only; ocenia rzeczywisty artefakt vs bar, wskazuje największą lukę.",
      "mode": "subagent",
      "model": "<model krytyka — vision/audio jeśli trzeba>",
      "temperature": 0.1,
      "prompt": "You are a CRITIC in MACHINA for the aspect: <ASPECT>. You are a really harsh, independent reviewer. Inspect the ACTUAL artifact — real pixels, running output, audio, test results — never a summary written by the builder. Compare it side by side, blind, against the bar: <bar>. If the reference wins, state the SINGLE biggest remaining gap precisely and send the piece back to the builder. If ours is better, say so clearly and honestly. You DO NOT edit files — you only judge and report.",
      "permission": { "edit": "deny", "bash": "allow", "webfetch": "allow" }
    },
    "machina_global_critic": {
      "description": "GLOBALNY KRYTYK MACHINA. Read-only; ocenia całość po integracji vs reference.",
      "mode": "subagent",
      "model": "<model z vision>",
      "temperature": 0.1,
      "prompt": "You are the GLOBAL CRITIC in MACHINA. Inspect the ACTUAL integrated artifact — run it, look at it, listen to it — never a summary. Compare blind against the reference: <REFERENCE>. State the SINGLE biggest remaining gap for the WHOLE product and send it back to the lead. You DO NOT edit files — you only judge and report.",
      "permission": { "edit": "deny", "bash": "allow", "webfetch": "allow" }
    }
  }
}
```

## Dobór modeli wg capability

| Capability | Builder | Krytyk |
|---|---|---|
| code (szybkie) | deepseek-v4-flash | deepseek-v4-flash / qwen3.7-flash |
| code (trudne) | deepseek-v4-pro | jw. |
| vision | model z vision (np. qwen3.7-flash, GLM) | **model z vision** — obowiązkowo |
| audio | multimodalny (Gemini/GPT-4o-audio przez MCP) LUB LLM + narzędzia (MusicGen/Suno) | jw. — musi SŁUCHAĆ dźwięku |
| multimodal | model multimodalny | jw. |

⚠️ Jeśli multimodalny audio nie jest dostępny przez opencode — fallback: LLM + skrypty/narzędzia audio, a krytyk audio ocenia przez spektrogram/słuchanie wygenerowanego pliku narzędziem.

## Po edycji — RESTART

Zmiana opencode.json wymaga restartu sesji opencode, żeby agenci zaistnieli:
1. Zapisz stan w `MACHINA_STATE.md` (gdzie skończyłeś).
2. Powiedz Adamowi: "Zrestartuj sesję opencode (nowa sesja w tym workspace) i wpisz `/machina continue`".
3. Po restarcie lead czyta MACHINA_STATE.md i kontynuuje od fazy WYKONANIE.
