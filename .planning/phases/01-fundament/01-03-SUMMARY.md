---
phase: 01-fundament
plan: "03"
subsystem: documentatie
tags: [model-selectie, model-profiles, context-rot, file-protocol, core.cjs]

# Dependency graph
requires:
  - phase: 01-fundament
    provides: architectuur naslagwerk structuur (01-01, 01-02)
provides:
  - model-selectie.md — MODEL_PROFILES 12x3 matrix, resolveModelInternal() logica, inherit vs opus, override mechanisme
  - context-rot.md — context rot uitleg, drie mechanismen, /clear strategie
  - file-protocol.md — @file: protocol, 50KB drempel, afhandelpatroon
affects: [02-commandos, 03-geavanceerd, 04-distributie]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Scenario-opening: elke pagina start met concreet use-case scenario"
    - "Geannoteerde code snippets: bestandsnaam + regelnummer als referentie"
    - "Zie ook links: expliciete cross-references naar gerelateerde pagina's"

key-files:
  created:
    - naslagwerk/01-architectuur/model-selectie.md
    - naslagwerk/01-architectuur/context-rot.md
    - naslagwerk/01-architectuur/file-protocol.md
  modified: []

key-decisions:
  - "MODEL_PROFILES tabel als wiki-tabel, niet als code block — beter leesbaar als naslagwerk"
  - "inherit vs opus uitleg inclusief organisatie-context als concrete reden, niet alleen abstracte formulering"
  - "context-rot drie mechanismen expliciet genummerd voor scanbaarheid"

patterns-established:
  - "Scenario opening: gebruik concreet commando als startpunt, ontrafel de flow stap voor stap"
  - "Geannoteerde snippets: inline // ← uitleg per relevante regel, niet alleen blokcommentaar"

requirements-completed: [ARCH-05, ARCH-06, ARCH-07]

# Metrics
duration: 10min
completed: 2026-03-16
---

# Phase 1 Plan 03: Runtime-architectuur Summary

**Drie wiki-pagina's over GSD's runtime-mechanismen: 12x3 MODEL_PROFILES matrix met resolveModelInternal() annotatie, context rot met drie mechanismen en /clear strategie, en @file: protocol met 50KB drempel en afhandelpatroon**

## Performance

- **Duration:** ~10 min
- **Started:** 2026-03-16T14:07:23Z
- **Completed:** 2026-03-16T14:09:56Z
- **Tasks:** 2
- **Files modified:** 3

## Accomplishments

- model-selectie.md met volledige 12x3 matrix tabel, geannoteerde resolveModelInternal() snippet (core.cjs 367-382), inherit vs opus uitleg met organisatie-context, override mechanisme, en profiel filosofie
- context-rot.md met drie mechanismen (lean orchestrator, /clear, frisse subagents), broncode citaat uit execute-phase.md, en praktisch /clear advies
- file-protocol.md met geannoteerde output() snippet (core.cjs 35-51), exacte 50.000 bytes drempel, en het standaard afhandelpatroon uit workflows

## Task Commits

Elke taak atomisch gecommit:

1. **Task 1: Schrijf model-selectie.md (ARCH-05)** - `44a459b` (feat)
2. **Task 2: Schrijf context-rot.md en file-protocol.md (ARCH-06, ARCH-07)** - `41c958e` (feat)

## Files Created/Modified

- `naslagwerk/01-architectuur/model-selectie.md` — MODEL_PROFILES matrix, resolveModelInternal() logica, inherit vs opus, override mechanisme
- `naslagwerk/01-architectuur/context-rot.md` — context rot uitleg, drie mechanismen, /clear strategie
- `naslagwerk/01-architectuur/file-protocol.md` — @file: protocol, 50KB drempel, afhandelpatroon

## Decisions Made

- MODEL_PROFILES tabel als wiki-tabel weergegeven (niet als code block) — beter leesbaar als naslagwerk voor mensen die snel willen opzoeken
- inherit vs opus uitleg inclusief de concrete organisatie-context (oudere opus-versies kunnen geblokkeerd zijn) — geeft de lezer de echte reden, niet alleen "GSD doet dit zo"
- context-rot drie mechanismen expliciet genummerd — maakt scannen en verwijzen makkelijker

## Deviations from Plan

Geen — plan exact uitgevoerd zoals geschreven.

## Issues Encountered

Geen.

## User Setup Required

Geen — documentatiebestanden, geen externe services.

## Next Phase Readiness

- Drie runtime-architectuurpagina's volledig gedocumenteerd met broncode-geverifieerde code snippets
- Cross-references naar command-flow.md en config-systeem.md aanwezig (beide nog te schrijven in later plan)
- Klaar voor verdere architectuurpagina's (01-04, 01-05) of commandopagina's (fase 2)

---
*Phase: 01-fundament*
*Completed: 2026-03-16*

## Self-Check: PASSED

- FOUND: naslagwerk/01-architectuur/model-selectie.md
- FOUND: naslagwerk/01-architectuur/context-rot.md
- FOUND: naslagwerk/01-architectuur/file-protocol.md
- FOUND commit: 44a459b feat(01-03): schrijf model-selectie.md (ARCH-05)
- FOUND commit: 41c958e feat(01-03): schrijf context-rot.md en file-protocol.md (ARCH-06, ARCH-07)
