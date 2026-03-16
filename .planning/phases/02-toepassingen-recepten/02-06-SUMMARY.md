---
phase: 02-toepassingen-recepten
plan: 06
subsystem: documentatie
tags: [wetenschappelijk-onderzoek, CLAUDE.md, gates, recepten, model-profiel, scope-change]

requires:
  - phase: 02-02
    provides: boek-schrijven.md walkthrough en output-agnostisch principe als stijlreferentie

provides:
  - wetenschappelijk-onderzoek.md (NSW-06) met drie copy-paste CLAUDE.md gates
  - wetenschappelijk-paper.md recept (REC-05) met beknopte gate-samenvatting
  - scope-change.md recept (REC-03) met insert-phase en discuss-phase paden
  - model-profiel-optimaliseren.md recept (REC-07) met accurate model-keuzes per profiel

affects:
  - Phase 3 (geavanceerde patronen) — CLAUDE.md gate patroon is uitbreidbaar naar andere domeinen
  - Phase 4 (distributie) — NSW-06 is het differentierende ankerscenario voor marketing

tech-stack:
  added: []
  patterns:
    - "CLAUDE.md gates als preventieve kwaliteitscontrole (instructies aan Claude, niet aan gebruiker)"
    - "Recept structuur: voorbereiding + genummerde stappen + gate-tabel + Zie ook"
    - "Model-profiel tabel rechtstreeks uit broncode core.cjs MODEL_PROFILES"

key-files:
  created:
    - naslagwerk/05-niet-software/wetenschappelijk-onderzoek.md
    - naslagwerk/recepten/wetenschappelijk-paper.md
    - naslagwerk/recepten/scope-change.md
    - naslagwerk/recepten/model-profiel-optimaliseren.md
  modified: []

key-decisions:
  - "CLAUDE.md gates zijn instructies aan Claude geformuleerd als STOP als / VERIFIEER / MARKEER — nooit als jij-instructies"
  - "Gate 2 verbiedt expliciet trainingsdata als primaire bron voor wetenschappelijke claims"
  - "Model-profiel tabel gebouwd uit core.cjs broncode (niet uit commando-referentie.md die afwijkende waarden had)"
  - "scope-change recept biedt twee expliciete paden: insert-phase voor blokkerend werk, discuss-phase voor scope-aanpassing"

patterns-established:
  - "CLAUDE.md gate patroon: gate = waarom + copy-paste blok + hoe het werkt"
  - "Recept structuur: voorbereiding sectie voor handmatige setup (gates kopiëren) vóór de stappennlijst"

requirements-completed: [NSW-06, REC-05, REC-03, REC-07]

duration: 45min
completed: 2026-03-16
---

# Phase 2 Plan 06: NSW-06 en Recepten Summary

**Drie harde CLAUDE.md gates voor wetenschappelijk onderzoek (data-integriteit, referentie-verificatie, conclusie-validatie) plus drie procedurele recepten (scope-change, wetenschappelijk-paper, model-profiel)**

## Performance

- **Duration:** ~45 min
- **Started:** 2026-03-16T14:30:00Z
- **Completed:** 2026-03-16T15:11:30Z
- **Tasks:** 3
- **Files modified:** 4 (alle nieuw aangemaakt)

## Accomplishments

- NSW-06 wetenschappelijk-onderzoek.md geschreven (1971 woorden) met drie harde gates als copy-paste CLAUDE.md blokken, technische uitleg waarom het automatisch werkt, en volledige walkthrough van hypothese tot paper v1
- REC-05 wetenschappelijk-paper.md recept: beknopte procedurele versie met gate-samenvatting als tabel
- REC-03 scope-change.md recept: twee paden (insert-phase voor blokkerend werk, discuss-phase voor scope-aanpassing)
- REC-07 model-profiel-optimaliseren.md recept: drie profielen met accurate model-keuzes uit core.cjs broncode

## Task Commits

1. **Task 1: wetenschappelijk-onderzoek.md (NSW-06)** - `6d375ca` (feat)
2. **Task 2: wetenschappelijk-paper.md recept (REC-05)** - `c564be4` (feat)
3. **Task 3: scope-change.md + model-profiel-optimaliseren.md (REC-03, REC-07)** - `b141e0e` (feat)

## Files Created/Modified

- `naslagwerk/05-niet-software/wetenschappelijk-onderzoek.md` — NSW-06 walkthrough met drie CLAUDE.md gates, domein-mapping tabel, volledige 6-stappen walkthrough, variaties
- `naslagwerk/recepten/wetenschappelijk-paper.md` — REC-05 procedureel recept met gate-voorbereiding als stap 0
- `naslagwerk/recepten/scope-change.md` — REC-03 procedureel recept met insert-phase en discuss-phase paden
- `naslagwerk/recepten/model-profiel-optimaliseren.md` — REC-07 procedureel recept met accurate model-profiel tabel

## Decisions Made

- Model-profiel tabel gebouwd uit broncode `core.cjs` MODEL_PROFILES (quality/balanced/budget per agent) in plaats van de commando-referentie.md die afwijkende waarden had — broncode is autoritatief
- Gate-formulering consistent met CLAUDE.md van Rogier zelf: imperatieve instructies aan Claude (STOP als, VERIFIEER, MARKEER, GEBRUIK NOOIT)
- Gate 2 voegt expliciete instructie toe om nooit trainingsdata als primaire wetenschappelijke bron te gebruiken — dit was niet in het plan maar is essentieel voor de doelstelling van de gate
- REC-07 bevat complete model-keuze tabel per agent per profiel (niet alleen samenvatting) — meer informatief voor de gebruiker

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Model-profiel waarden gecorrigeerd op basis van broncode**
- **Found during:** Task 3 (model-profiel-optimaliseren.md)
- **Issue:** commando-referentie.md toonde voor `gsd-executor` bij `quality` profiel "sonnet" maar de broncode core.cjs toont "opus"
- **Fix:** Model-profiel tabel gebouwd direct uit core.cjs broncode — alle waarden exact overgenomen
- **Files modified:** naslagwerk/recepten/model-profiel-optimaliseren.md
- **Verification:** Waarden geverifieerd tegen core.cjs regels 19-31
- **Committed in:** b141e0e (Task 3 commit)

---

**Total deviations:** 1 auto-fixed (correctie van afwijkende waarden)
**Impact on plan:** Correctie noodzakelijk voor inhoudelijke accuraatheid. Geen scope creep.

## Issues Encountered

Geen. Alle vier bestanden zijn aangemaakt conform plan.

## User Setup Required

Geen — geen externe services of configuratie vereist.

## Next Phase Readiness

- NSW-06, REC-03, REC-05, REC-07 compleet
- Phase 2 Wave 2 is nu volledig afgerond (NSW-06 en de resterende recepten)
- Cross-links werken naar output-agnostisch-principe.md, boek-schrijven.md, hooks.md, commando-referentie.md
- Phase 3 (geavanceerde patronen) kan beginnen als Phase 2 volledig af is

## Self-Check: PASSED

- FOUND: naslagwerk/05-niet-software/wetenschappelijk-onderzoek.md
- FOUND: naslagwerk/recepten/wetenschappelijk-paper.md
- FOUND: naslagwerk/recepten/scope-change.md
- FOUND: naslagwerk/recepten/model-profiel-optimaliseren.md
- FOUND commit: 6d375ca (NSW-06)
- FOUND commit: c564be4 (REC-05)
- FOUND commit: b141e0e (REC-03, REC-07)

---

*Phase: 02-toepassingen-recepten*
*Completed: 2026-03-16*
