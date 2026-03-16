# REC-01: Eerste project opzetten

**Wanneer:** Bij een nieuw project in een lege of nieuwe directory.

---

## Stappen

1. `/gsd:new-project` — beantwoord de vragen, kies instellingen
2. `/gsd:plan-phase 1` — GSD maakt uitvoerbare plannen voor fase 1
3. `/gsd:execute-phase 1` — agents bouwen het plan uit, commit per taak
4. `/gsd:verify-work 1` — controleert elke requirement; gaps worden automatisch gefixd
5. Herhaal stappen 2-4 voor elke volgende fase
6. `/gsd:audit-milestone` — cross-check alle requirements tegen uitgevoerde fasen
7. `/gsd:complete-milestone` — archiveer, maak git-tag, schrijf retrospective

---

## Optionele stappen

- `/gsd:discuss-phase N` — vooraf richting meegeven (technologiekeuze, constraints)
- `/gsd:research-phase N` — diep domeinonderzoek bij onbekende technologie
- `/gsd:progress` — startpunt elke sessie; toont status en suggestie volgende stap
- `/gsd:pause-work` / `/gsd:resume-work` — context opslaan en hervatten

---

## Als het misgaat

`verify-work` toont gaps en start automatisch de herstelcyclus. Bij aanhoudende fouten: `/gsd:diagnose-issues` voor root-cause analyse, dan `/gsd:plan-phase N --gaps` en `/gsd:execute-phase N --gaps-only`.

---

## Zie ook

[Greenfield walkthrough](../04-software/greenfield-walkthrough.md) — volledige uitleg met verwachte outputs en STATE.md snapshots bij elke stap.
