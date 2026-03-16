---
phase: 03-geavanceerde-patronen
plan: 01
status: complete
completed_at: "2026-03-16"
duration: ~8min
tasks_completed: 2
files_created: 2
---

# 03-01 Summary: Model Selectie Optimalisatie + Token Management

## Wat is gedaan

### Task 1: model-selectie-optimalisatie.md (PAT-01)
- Volledige 12 agents x 3 profielen matrix, verbatim uit `core.cjs:18-31`
- Drie geannoteerde opvallende keuzes (planner=opus in balanced, mapper=haiku in balanced, synthesizer nooit opus)
- Beslisregels per fasetype als tabel (research/architectuur, standaard, bulk, gerichte override)
- Concreet beslispad (drie vragen)
- Override mechanisme met verwijzing naar Phase 1 basis (niet gedupliceerd)
- Profielfilosofie sectie: quality/balanced/budget onderbouwing
- Twee kopieerbare config.json templates + CLI override commando
- Veelgemaakte fouten sectie
- Cross-links naar model-selectie.md, token-management.md, model-profiel-optimaliseren.md

### Task 2: token-management.md (PAT-06)
- Haiku-geschiktheidstabel voor alle 12 agents met reden en minimaal verantwoord model
- Relatieve kostenverhouding (opus 15x, sonnet 5x, haiku 1x)
- Rekenvoorbeeld: 10-fase project op quality (1200) vs balanced (560) vs budget (300)
- Drie optimalisatiestrategieen met kopieerbare config.json snippets per strategie
- "Wanneer NIET besparen" sectie: planning, debugging, verificatie
- Mixed strategie template als aanbevolen configuratie
- Cross-links naar model-selectie-optimalisatie.md, model-selectie.md, model-profiel-optimaliseren.md

## Verificatie

- PAT-01: 1548 woorden, 14 key agent matches (PASS)
- PAT-06: 1545 woorden, 52 kwantificeerbare content matches (PASS)
- MODEL_PROFILES matrix in PAT-01 exact gelijk aan core.cjs:18-31
- Alle cross-links zijn relatieve paden die kloppen
- Beide bestanden bevatten kopieerbare config.json snippets

## Bestanden

| Bestand | Status | Woorden |
|---------|--------|---------|
| `naslagwerk/03-patronen/model-selectie-optimalisatie.md` | Nieuw | 1548 |
| `naslagwerk/03-patronen/token-management.md` | Nieuw | 1545 |

## Bekende beperkingen

- Relatieve kostenverhoudingen (15x/5x/1x) zijn benaderingen op basis van publieke Anthropic pricing. Exacte verhoudingen veranderen met prijswijzigingen.
- Rekenvoorbeeld gaat uit van ~10 agent-sessies per fase. Werkelijk aantal varieert per project.
