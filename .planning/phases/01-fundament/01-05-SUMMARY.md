---
phase: 01-fundament
plan: 05
subsystem: documentatie
tags: [commando-referentie, decision-trees, init-commands, categorieen, varianten]

requires:
  - phase: 01-01
    provides: command-flow.md en gsd-tools-anatomie.md als cross-referentie basis

provides:
  - Volledige commando-referentie voor alle ~33 GSD user-facing commando's
  - Overzichtspagina met 9 categorieen, drie-varianten tabel, en 4 decision trees
  - Deep dives voor alle 12 init compound commands met geannoteerde code snippets

affects:
  - 02-toepassingen
  - 03-patronen
  - alle toekomstige naslagwerk-secties die commando's beschrijven

tech-stack:
  added: []
  patterns:
    - "Twee-laags commando-documentatie: referentiekaart (15 regels) + deep dive"
    - "Init JSON velden gedocumenteerd als geannoteerde JavaScript code snippets"
    - "Decision trees als ASCII-nested lijsten voor vier use-case scenario's"

key-files:
  created:
    - naslagwerk/02-commandos/overzicht-en-categorieen.md
    - naslagwerk/02-commandos/commando-referentie.md
  modified: []

key-decisions:
  - "Twee-laags format gehanteerd: referentiekaart (max 15 regels, scanbaar) + deep dive (interne werking)"
  - "Alle 33 commando's gedocumenteerd — correctheid boven volledigheid van deep dives"
  - "9 categorieen (Projectstart t/m Configuratie) volgen de projectlevenscyclus als logische leesvolgorde"
  - "Code snippets zijn geannoteerde excerpts uit init.cjs met // <- uitleg commentaar"
  - "Cross-references consequent naar command-flow.md (werking) en gsd-tools-anatomie.md (techniek)"

requirements-completed: [CMD-01, CMD-02, CMD-03, CMD-04, CMD-05]

duration: 7min
completed: 2026-03-16
---

# Phase 1 Plan 05: Commando Referentie Summary

**Twee wiki-pagina's geschreven met 33 gedocumenteerde GSD-commando's: overzichtspagina met decision trees en varianten-tabel, plus uitgebreide referentie met referentiekaart + deep dive per commando inclusief 12 init compound command JSON-velden.**

## Performance

- **Duration:** 7 min
- **Started:** 2026-03-16T14:14:33Z
- **Completed:** 2026-03-16T14:20:53Z
- **Tasks:** 2
- **Files modified:** 2

## Accomplishments

- `overzicht-en-categorieen.md`: 9 categorieen met commandotabellen, drie-varianten uitleg tabel, 4 decision trees (nieuw project, fase uitvoeren, foutopsporing, kleine taken)
- `commando-referentie.md`: 33 commando's individueel gedocumenteerd in twee lagen; 12 init compound commands met volledige deep dive inclusief geannoteerde code snippets uit init.cjs
- Decision trees dekken de vier meest voorkomende scenario's: via geneste ASCII-lijsten die scanbaar en begrijpelijk zijn

## Task Commits

1. **Task 1: overzicht-en-categorieen.md** - `f746fa9` (feat)
2. **Task 2: commando-referentie.md** - `0814df1` (feat)

## Files Created/Modified

- `naslagwerk/02-commandos/overzicht-en-categorieen.md` — Overzichtspagina: 9 categorieen, drie-varianten tabel, 4 decision trees, cross-links
- `naslagwerk/02-commandos/commando-referentie.md` — Volledige referentie: 33 commando's elk met referentiekaart (Wanneer/Waarom/Wat/Varianten/Voorbeeld) + deep dive

## Decisions Made

- Twee-laags format (referentiekaart + deep dive) gehanteerd zoals vastgelegd in CONTEXT.md locked decisions
- 9 categorieen in levenscyclus-volgorde: bevordert begrip van wanneer elk commando past
- Init JSON velden documentatie direct uit init.cjs broncode — garandeert broncode-geverifieerde juistheid
- `/gsd:validate-phase` en aanvullende commando's (discovery-phase, verify-phase, etc.) opgenomen hoewel ze geen eigen init compound command hebben — volledigheid vereiste

## Deviations from Plan

Geen — plan uitgevoerd precies zoals geschreven.

## Issues Encountered

Geen.

## Next Phase Readiness

- Alle CMD requirements (CMD-01 t/m CMD-05) zijn nu gedekt
- Phase 01-fundament volledig: ARCH-01 t/m ARCH-10 en CMD-01 t/m CMD-05 gedocumenteerd
- Gereed voor Phase 02: Toepassingen & Recepten (use-case gerichte documentatie)

---
*Phase: 01-fundament*
*Completed: 2026-03-16*
