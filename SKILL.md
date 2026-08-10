---
name: machina
description: "MACHINA: wielosilnikowa maszyna do budowania. Planowanie całości → zespół specjalistów per aspekt (builder+critic z dobranymi modelami) → DAG execution → integracja + globalny krytyk. Dla dużych projektów gdzie gauntlet-loop to za mało."
---

# MACHINA — wielosilnikowa maszyna do budowania

Ewolucja Gauntlet Loop dla projektów z wieloma niezależnymi domenami (gry, aplikacje z silnikiem+grafiką+audio+UI+siecią, systemy wielomodułowe). Zamiast jednego buildera i jednego krytyka — MACHINA buduje **zespół specjalistów** pod konkretny projekt: każdy aspekt ma własnego agenta budującego + własnego krytyka z modelem dobranym pod capability (vision, audio, code).

**Nazwa:** MACHINA, bo to wielosilnikowa maszyna do budowania — każdy silnik (aspekt) pracuje na swoim paliwie (model), a dyrygent spina je w działającą całość.

## Kiedy używać

- Projekt ma 3+ wyraźnych domen (np. gra: mechanika, grafika, audio, UI)
- Każda domena wymaga innego capability modelu (krytyk z vision do oceny grafiki, agent audio multimodalny itd.)
- Gauntlet Loop z jednym builderem nie wystarcza (kolejka, kontekst, mieszanie domen)

Dla prostych projektów (1-2 pliki, jedna domena) użyj zwykłego gauntlet-loop — MACHINA to overkill.

## Role (5)

| Rola | Funkcja | Model (przykład) |
|---|---|---|
| **Lead (dyrygent)** | planowanie, DAG, kontrakt, integracja | najmocniejszy model (np. deepseek-v4-pro) |
| **Specjalista** ×N | buduje swój aspekt | wg capability aspektu |
| **Krytyk aspektu** ×N | harsh, blind A/B vs reference, vision jeśli trzeba | model z vision (np. qwen3.7-flash) |
| **Globalny krytyk** | ocenia CAŁOŚĆ po integracji | model z vision, świeży kontekst |
| *(opcjonalnie)* **Agent audio** | multimodalny (Gemini/GPT-4o-audio) przez MCP | wg dostępności |

## Fazy

1. **PLANNING** — lead wybiera tryb interakcji, dynamicznie generuje listę aspektów, dla każdego: cel, bar (wzorzec), capability, model buildera i krytyka
2. **CONTRACT** — lead pisze `CONTRAKT.md`: interfejsy, sygnatury, formaty, ścieżki plików
3. **CONFIG** — lead dopisuje agentów do `opencode.json`
4. **DAG EXECUTION** — zależności między aspektami, niezależne lecą równolegle (fan-out), każdy w pętli builder→critic
5. **INTEGRATION** — lead składa całość wg kontraktu
6. **FINAL CRITIQUE** — globalny krytyk ocenia całość blind vs reference, wskazuje największą lukę
7. **LOOP** — aż bar osiągnięty lub Adam mówi stop

## Tryb interakcji (wybierany na starcie planowania)

Lead wybiera JEDEN z trzech trybów (lub pyta Adama, jeśli niejasne):

- **AUTO** — lead sam brainstormuje aspekty, bez pytań; prezentuje plan do akceptacji
- **SPORNE** — lead pyta tylko o rzeczy niejednoznaczne / z realnym trade-offem
- **WSZYSTKO** — pełny dialog, lead pyta o każdy aspekt (jak superpowers brainstorming)

Wybór zależy od projektu: mały, dobrze zdefiniowany → AUTO; duży, kreatywny → WSZYSTKO.

## Zależności (DAG)

Lead wykrywa zależności między aspektami (np. audio ← mechanika, grafika ← silnik) i tworzy graf:
- **niezależne aspekty** → równolegle (fan-out subagentów)
- **zależne** → dopiero po swoich zależnościach
- Aspekt startuje gdy jego zależności mają zamknięty kontrakt + wersję roboczą

## Kontrakt (CONTRAKT.md)

Pisany przez lead przed wykonaniem. Zawiera:
- listę plików per aspekt (żeby nie było kolizji)
- sygnatury funkcji / interfejsy między aspektami
- formaty danych (np. JSON state, ścieżki assetów)
- bar jakości per aspekt (co krytyk porównuje)

## Konfiguracja opencode.json

Lead na starcie fazy CONFIG dopisuje agentów wg wzorca:
`machina_<aspect>` (specjalista) i `machina_<aspect>_critic` (krytyk), plus `machina_global_critic`.

⚠️ **Zmiana opencode.json wymaga restartu sesji opencode.** Skill musi obsłużyć ten cykl:
1. Lead dopisuje agentów do configu
2. Adam restartuje sesję opencode (nowa sesja w tym samym workspace)
3. `/machina continue` — lead czyta stan z `MACHINA_STATE.md` i kontynuuje

## Limity i koszty

- Skill proponuje **3-5 aspektów max** (więcej = chaos + koszt)
- Przed pełnym fan-outem lead pyta o zgodę (jeśli tryb na to pozwala)
- Budżet tokenów: lead trzyma MACHINA_STATE.md jako zewnętrzną pamięć, żeby nie trzymać wszystkiego w kontekście

## Pliki stanu (w workspace projektu)

- `MACHINA_STATE.md` — plan, DAG, status każdego aspektu (planowany/aktywny/done/blocked), model per agent
- `CONTRAKT.md` — kontrakt między aspektami

## Krytyka

- Krytyk aspektu NIGDY nie ocenia własnej pracy (oddzielny agent, świeży kontekst)
- Krytyk sprawdza RZECZYWISTY artefakt (piksele, dźwięk, testy, rendered page) — nie summary buildera
- Blind A/B vs reference, wskazuje JEDNĄ największą lukę, odsyła do buildera
- Globalny krytyk robi to samo na poziomie CAŁOŚCI po integracji

## Pitfalls

- Nie mieszaj ról w jednym agencie (specjalista ≠ krytyk)
- Nie pozwól aspektom pisać do cudzych plików (kontrakt!)
- Audio multimodalne może nie działać przez opencode.json → fallback LLM + narzędzia (MusicGen, Suno API)
- Restart sesji po edycji configu — bez tego nowi agenci nie istnieją
- Arcade_game jest w trakcie — nie testować na aktywnym projekcie
