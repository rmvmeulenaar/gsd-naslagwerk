---
phase: 02-toepassingen-recepten
plan: 03
subsystem: naslagwerk/walkthroughs
tags: [brownfield, quick-tasks, recept, SW-02, SW-05, REC-06]
dependency_graph:
  requires: [02-01]
  provides: [brownfield-walkthrough, quick-tasks-walkthrough, codebase-overnemen-recept]
  affects: [naslagwerk/04-software/, naslagwerk/recepten/]
tech_stack:
  added: []
  patterns: [walkthrough-met-verwachte-output-blokken, procedureel-recept-zonder-uitleg, cross-links-via-zie-ook]
key_files:
  created:
    - naslagwerk/04-software/brownfield-walkthrough.md
    - naslagwerk/04-software/quick-tasks.md
    - naslagwerk/recepten/codebase-overnemen.md
  modified: []
decisions:
  - "brownfield-walkthrough verwijst naar greenfield-walkthrough voor de volledige lifecycle-flow, dupliceert die niet"
  - "quick-tasks alle vier varianten gedocumenteerd met exacte banners uit quick.md workflow"
  - "recept puur procedureel: 10 stappen, max annotatie, geen uitleg"
metrics:
  duration_minutes: 3
  completed_date: 2026-03-16
  tasks_completed: 3
  files_created: 3
---

# Phase 2 Plan 3: Brownfield + Quick Tasks + Recept Summary

Brownfield walkthrough (SW-02), quick tasks walkthrough (SW-05), en codebase-overnemen recept (REC-06) geschreven op basis van GSD-broncode (map-codebase.md, quick.md) en het greenfield ankerscenario als referentie.

---

## Wat er gedaan is

### Task 1: brownfield-walkthrough.md (SW-02) — commit ea30b36

Walkthrough van bestaande codebase naar feature via GSD. Drie stappen: `/gsd:map-codebase` (met verwachte output en uitleg van de zeven bestanden in `.planning/codebase/`), `/gsd:new-project` of `/gsd:new-milestone` (met brownfield-detectie flow), en de feature-bouw-cyclus. Verwijst naar greenfield-walkthrough.md voor de volledige plan/execute/verify lifecycle — geen duplicatie. Bevat vergelijkingstabel greenfield vs brownfield en randgevallen (codebase map updaten, nieuwe milestone, codebase zonder tests).

1268 woorden. Alle done criteria gehaald.

### Task 2: quick-tasks.md (SW-05) — commit 452c479

Walkthrough met alle vier varianten van `/gsd:quick`: base (direct uitvoeren), `--discuss` (met grijze gebieden discussie), `--full` (plan-check + verificatie), en `--discuss --full` (gecombineerd). Per variant: exacte banner uit quick.md broncode, wanneer te gebruiken, concrete use cases. Vuistregel <30 min = quick, meer = fase. STATE.md tracking uitgelegd. 20 treffers op de verificatieregex — ruim boven drempel.

### Task 3: codebase-overnemen.md recept (REC-06) — commit 4cf274c

Procedureel recept: 10 genummerde stappen van map-codebase tot complete-milestone. Puur uitvoerbaar zonder context van andere secties. Bevat `Zie ook` link naar brownfield-walkthrough.md voor wie meer wil begrijpen.

---

## Deviations from Plan

None — plan uitgevoerd exact zoals geschreven.

---

## Verificatie

```
PASS: 1268 woorden (brownfield-walkthrough.md)
PASS: alle varianten gedocumenteerd (20 treffers in quick-tasks.md)
PASS: kerncommandos en cross-link aanwezig (3 treffers in codebase-overnemen.md)
```

Cross-link check:
- brownfield-walkthrough.md → greenfield-walkthrough.md: aanwezig
- brownfield-walkthrough.md → recepten/codebase-overnemen.md: aanwezig
- codebase-overnemen.md → brownfield-walkthrough.md: aanwezig (via Zie ook)

---

## Self-Check: PASSED

- `naslagwerk/04-software/brownfield-walkthrough.md` — aanwezig (ea30b36)
- `naslagwerk/04-software/quick-tasks.md` — aanwezig (452c479)
- `naslagwerk/recepten/codebase-overnemen.md` — aanwezig (4cf274c)
