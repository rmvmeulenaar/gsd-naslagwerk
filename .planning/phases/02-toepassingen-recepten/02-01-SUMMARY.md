---
phase: 02-toepassingen-recepten
plan: 01
subsystem: naslagwerk/04-software + naslagwerk/recepten
tags: [walkthrough, recept, greenfield, sw-01, rec-01, documentatie]
dependency_graph:
  requires: [01-fundament]
  provides: [SW-01, REC-01]
  affects: [alle andere sw-walkthroughs die naar sw-01 cross-linken]
tech_stack:
  added: []
  patterns: [walkthrough-structuur met verwachte-output blokken, procedureel recept formaat]
key_files:
  created:
    - naslagwerk/04-software/greenfield-walkthrough.md
    - naslagwerk/recepten/eerste-project.md
  modified: []
decisions:
  - Verwachte-output blokken gebruiken exacte GSD-banners (━━━ stijl) met [Placeholder] voor variabele content
  - STATE.md snapshots op twee momenten: na new-project initialisatie en na complete-milestone
  - ROADMAP.md snapshot na execute-phase 1 om progressietabel te illustreren
  - Recept bewust kort gehouden (175 woorden) — uitleg hoort in de walkthrough niet het recept
metrics:
  duration_minutes: 15
  completed_date: "2026-03-16"
  tasks_completed: 2
  files_created: 2
  files_modified: 0
---

# Phase 2 Plan 01: Greenfield Walkthrough & Eerste Project Recept Summary

**One-liner:** Volledige greenfield walkthrough (SW-01, 1854 woorden) met exacte GSD-banners en STATE.md-snapshots, plus procedureel eerste-project recept (REC-01, 175 woorden).

---

## Wat er gebouwd is

### naslagwerk/04-software/greenfield-walkthrough.md (SW-01)

Volledige walkthrough van `/gsd:new-project` tot `/gsd:complete-milestone`. Bevat:
- 6 genummerde stappen, elk met verwachte-output blok gebaseerd op exacte GSD-broncode (new-project.md, execute-phase.md)
- STATE.md snapshot na initialisatie (status: in_progress, progress: 0%) en na complete-milestone (status: complete, percent: 100%)
- ROADMAP.md snapshot na execute-phase 1 met progressietabel
- Variaties en randgevallen sectie: brownfield-detectie, mislukte plan-phase, persistente gaps, sessie-onderbreking, mid-project fase toevoegen
- Cross-links naar command-flow.md, commando-referentie.md en eerste-project.md recept
- 1854 woorden (boven de 1500-woordvereiste)

### naslagwerk/recepten/eerste-project.md (REC-01)

Procedureel recept met 7 kernstappen. Bevat:
- Stappen zonder narratief of achtergronduitleg (max 10 woorden per stap)
- Optionele stappen sectie (discuss-phase, research-phase, progress, pause/resume)
- Als het misgaat sectie (gap-herstelflow in 3 regels)
- Zie ook link naar greenfield-walkthrough.md
- 175 woorden (ruim onder de 300-woordlimiet)

---

## Verificatie resultaten

| Check | Resultaat |
|-------|-----------|
| greenfield-walkthrough.md aanwezig | PASS |
| eerste-project.md aanwezig | PASS |
| Woorden walkthrough >= 1500 | PASS (1854) |
| Woorden recept <= 300 | PASS (175) |
| Walkthrough bevat /gsd:new-project | PASS (2x) |
| Walkthrough bevat /gsd:plan-phase | PASS (4x) |
| Walkthrough bevat /gsd:execute-phase | PASS (4x) |
| Walkthrough bevat /gsd:verify-work | PASS (4x) |
| Walkthrough bevat /gsd:audit-milestone | PASS (1x) |
| Walkthrough bevat /gsd:complete-milestone | PASS (2x) |
| Cross-links naar commando-referentie | PASS (7x) |
| Walkthrough linkt naar recept | PASS (2x) |
| Recept linkt naar walkthrough | PASS (1x) |
| STATE.md snapshots aanwezig (min 2) | PASS (2) |
| ROADMAP.md snapshot aanwezig | PASS (1) |
| Phase 3 features niet als standaard beschreven | PASS |

---

## Deviations from Plan

None — plan executed exactly as written.

---

## Commits

- `c66f758` — feat(02-01): schrijf greenfield-walkthrough.md (SW-01)
- `b9e17f1` — feat(02-01): schrijf eerste-project.md recept (REC-01)

---

## Self-Check: PASSED

- naslagwerk/04-software/greenfield-walkthrough.md: FOUND
- naslagwerk/recepten/eerste-project.md: FOUND
- Commit c66f758: FOUND
- Commit b9e17f1: FOUND
