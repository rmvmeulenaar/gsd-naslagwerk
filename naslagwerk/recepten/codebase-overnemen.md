# Recept: Codebase Overnemen en Uitbreiden

**Wanneer:** Bij het overnemen van een bestaande codebase of het toevoegen van features aan een bestaand project.

---

## Stappen

1. `/gsd:map-codebase` — analyseer de bestaande code (spawnt 4 mapper agents, levert `.planning/codebase/`)
2. `/clear` — start een nieuwe chat voor frisse context
3. `/gsd:new-project` of `/gsd:new-milestone` — initialiseer project of start nieuwe milestone
   - GSD detecteert de codebase map automatisch en verwerkt die in de planning
4. `/gsd:discuss-phase 1` — (optioneel) leg richting vast voordat er gepland wordt
5. `/gsd:plan-phase 1` — GSD plant op basis van bestaande architectuur
6. `/gsd:execute-phase 1` — bouw de feature
7. `/gsd:verify-work 1` — test integratie met bestaande code
8. Herhaal stappen 4-7 voor volgende fasen
9. `/gsd:audit-milestone` — controleer of alle requirements gedekt zijn
10. `/gsd:complete-milestone` — sluit de milestone af

---

**Zie ook:** [Brownfield walkthrough](../04-software/brownfield-walkthrough.md) voor uitleg bij elke stap.
