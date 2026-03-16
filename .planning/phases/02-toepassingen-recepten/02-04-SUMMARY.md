---
phase: 02-toepassingen-recepten
plan: 04
subsystem: documentatie
tags: [tdd, debug, diagnose-issues, verify-work, validate-phase, gap-closure, recepten]

requires:
  - phase: 02-01
    provides: greenfield-walkthrough.md als ankerscenario voor cross-links

provides:
  - debug-scenario.md — volledige gap-closure walkthrough met parallelle debug-agents
  - tdd-patronen.md — RED-GREEN-REFACTOR cyclus en validate-phase als Nyquist-audit
  - recepten/vastgelopen-fase.md — procedureel noodrecept voor vastgelopen fasen

affects:
  - 02-05 (quick-tasks)
  - fase 3 (geavanceerde patronen)

tech-stack:
  added: []
  patterns:
    - "Debug-stroom: verify-work → diagnose-issues → plan --gaps → execute --gaps-only → verify"
    - "TDD commit-patroon: test({fase}-{plan}) → feat({fase}-{plan}) → refactor({fase}-{plan})"
    - "validate-phase als post-executie Nyquist-compliance audit"

key-files:
  created:
    - naslagwerk/04-software/debug-scenario.md
    - naslagwerk/04-software/tdd-patronen.md
    - naslagwerk/recepten/vastgelopen-fase.md
  modified: []

key-decisions:
  - "validate-phase gedocumenteerd als Nyquist-audit instrument (post-executie), niet als pre-executie test-validatie"
  - "/gsd:debug als alternatief voor /gsd:diagnose-issues beschreven met verschiltabel"
  - "Escalatie-grens van 3 pogingen expliciet opgenomen in vastgelopen-fase recept"

requirements-completed:
  - SW-03
  - SW-04
  - REC-02

duration: 4min
completed: 2026-03-16
---

# Phase 2 Plan 4: Debug, TDD en Vastgelopen Fase Summary

**Debug walkthrough met parallelle gap-agents, TDD RED-GREEN-REFACTOR cyclus met validate-phase Nyquist-audit, en procedureel noodrecept voor vastgelopen fasen**

## Performance

- **Duration:** 4 min
- **Started:** 2026-03-16T15:07:33Z
- **Completed:** 2026-03-16T15:10:54Z
- **Tasks:** 3
- **Files modified:** 3

## Accomplishments

- debug-scenario.md gedocumenteerd: volledige 5-staps gap-closure flow met verwachte outputs bij elke stap, plus /gsd:debug als alternatief en variaties voor edge cases
- tdd-patronen.md gedocumenteerd: TDD heuristic, RED-GREEN-REFACTOR cyclus in GSD-context, validate-phase als Nyquist-audit (wat het werkelijk doet op basis van broncode), concreet formatPrice-voorbeeld
- vastgelopen-fase.md recept: puur procedureel, 6 stappen, escalatie-instructie, losstaand uitvoerbaar

## Task Commits

1. **Task 1: debug-scenario.md (SW-03)** — `52683a5` (feat)
2. **Task 2: tdd-patronen.md (SW-04)** — `4e02e8f` (feat)
3. **Task 3: vastgelopen-fase.md recept (REC-02)** — `c8d518c` (feat)

## Files Created/Modified

- `naslagwerk/04-software/debug-scenario.md` — gap-closure walkthrough van verify → diagnose → plan --gaps → execute --gaps-only → verify
- `naslagwerk/04-software/tdd-patronen.md` — TDD patronen met validate-phase Nyquist-audit en formatPrice voorbeeld
- `naslagwerk/recepten/vastgelopen-fase.md` — procedureel noodrecept

## Decisions Made

- validate-phase gedocumenteerd als wat het echt is (Nyquist-compliance audit op basis van broncode `validate-phase.md`), niet als pre-executie test-validatie. Het controleert COVERED/PARTIAL/MISSING status na executie.
- /gsd:debug als alternatief expliciet vergeleken met /gsd:diagnose-issues via verschiltabel — beide commando's bestaan en hebben verschillende use cases.
- Escalatiedrempel van 3 pogingen opgenomen in zowel debug-scenario.md als vastgelopen-fase.md recept, consistent met CLAUDE.md "Faal-escalatie" regel.

## Deviations from Plan

Geen — plan exact uitgevoerd zoals geschreven. Bronbestanden geverifieerd voor nauwkeurigheid.

## Issues Encountered

Geen.

## Next Phase Readiness

- SW-03 en SW-04 zijn klaar als cross-link-bestemmingen voor latere walkthroughs
- REC-02 is losstaand bruikbaar als noodprocedure
- Overige 02-xx plannen kunnen de debug-scenario.md gebruiken als cross-link bij verify-work beschrijvingen

---
*Phase: 02-toepassingen-recepten*
*Completed: 2026-03-16*
