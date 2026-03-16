# Recept: Mid-Project Scope Change

**Wanneer:** Als je mid-project ontdekt dat er werk mist of de scope moet veranderen.

---

## Stappen

1. `/gsd:progress` — bekijk de huidige stand: welke fasen zijn klaar, welke lopen nog

2. Kies het juiste pad op basis van wat je nodig hebt:

   **Pad A — Nieuwe fase invoegen (blokkerend werk):**
   ```
   /gsd:insert-phase N "beschrijving van de nieuwe fase"
   ```
   Voegt fase `N.1` in direct na fase `N`, zonder bestaande fasenummers te wijzigen. Gebruik dit als het nieuwe werk blokkerend is voor een bestaande fase.

   **Pad B — Bestaande fase aanpassen (scope wijzigt):**
   ```
   /gsd:discuss-phase N
   ```
   Leg de gewijzigde scope uit. GSD slaat dit op als nieuwe locked decisions die de planner moet volgen bij herplanning.

3. `/gsd:plan-phase N` — herplan de fase op basis van de nieuwe scope of de ingevoegde fase

4. `/gsd:execute-phase N` — voer de fase uit

---

## Voorbeeld: insert-phase

```
/gsd:insert-phase 3 "API abstractielaag"
```

Fase 3.1 wordt toegevoegd na fase 3. Fasen 4, 5, 6 houden hun nummers.

---

## Zie ook

- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — `insert-phase` en `discuss-phase` met alle parameters en edge cases
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — `add-phase` als het nieuwe werk achteraan de roadmap past (niet blokkerend)
