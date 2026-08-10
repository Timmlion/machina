# MACHINA_STATE.md — szablon stanu projektu

Lead prowadzi ten plik w workspace projektu przez cały cykl MACHINA.

```markdown
# MACHINA STATE — <PROJEKT>

## Plan
- **Cel:** <co budujemy>
- **Reference/bar:** <wzorzec>
- **Tryb interakcji:** AUTO / SPORNE / WSZYSTKO

## Aspekty

### <ASPECT 1>
- **Cel:** ...
- **Bar:** ...
- **Capability:** code | vision | audio | multimodal
- **Model buildera:** ...
- **Model krytyka:** ...
- **Zależności:** (nic / <ASPECT 2>)
- **Status:** planowany | aktywny | done | blocked
- **Pliki:** (wg kontraktu)
- **Ostatnia runda:** (wynik krytyka, luka)

### <ASPECT 2>
...

## DAG (kolejność wykonania)
1. <ASPECT 1> (start: od razu)
2. <ASPECT 2> (start: po ASPECT 1)
...

## Globalny krytyk
- **Ostatnia ocena:** ...
- **Największa luka:** ...
- **Rundy:** ...

## Log
- <data>: faza 1 planowanie — 4 aspekty, DAG ustalony
- <data>: faza 3 konfiguracja — agenci dopisani, czekam na restart sesji
- ...
```
