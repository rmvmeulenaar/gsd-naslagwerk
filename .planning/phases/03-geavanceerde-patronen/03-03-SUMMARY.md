---
plan: 03-03
status: complete
completed: 2026-03-16
duration: ~5min
---

# Summary: 03-03 Recovery Beslisboom & CLAUDE.md Stuurinstrument

## What Was Built

Twee wiki-bestanden in `naslagwerk/03-patronen/` die recovery-denkkaders en kwaliteitssturing documenteren:

1. **vastgelopen-fase-recovery.md** (PAT-05, 1610 woorden) — Tekstuele beslisboom bovenaan als navigatiehulp (<30 sec naar juiste strategie), 4 uitgewerkte scenario's (classifyHandoffIfNeeded false failure, gap-closure cyclus, hardnekkige gap escalatie, incomplete wave recovery), elk met exacte commandoreeksen. Kopieerbaar escalatietemplate. Analytische tegenhanger van het vastgelopen-fase recept (REC-02).

2. **claude-md-als-stuurinstrument.md** (PAT-03, 847 woorden) — Hoe CLAUDE.md doorwerkt in elke agentsessie met broncodebewijs (execute-phase.md regel 132). Drie praktische voorbeelden (wetenschappelijke gate, codeerkwaliteit, documentatiekwaliteit). REVIEW.md eerlijk als gebruikersconventie gedocumenteerd, niet als GSD-native feature. Kopieerbaar CLAUDE.md starter template.

## Key Files

| Type | Path |
|------|------|
| created | naslagwerk/03-patronen/vastgelopen-fase-recovery.md |
| created | naslagwerk/03-patronen/claude-md-als-stuurinstrument.md |

## Verification

- vastgelopen-fase-recovery.md: 39 matches op kernbegrippen (PASS, drempel 6)
- claude-md-als-stuurinstrument.md: 27 matches op kernbegrippen (PASS, drempel 4)
- Woordenaantal recovery: 1610 (>1500 requirement)
- Woordenaantal stuurinstrument: 847 (binnen 800-1200 range)
- Beslisboom staat bovenaan in recovery (per locked CONTEXT.md beslissing)
- CLAUDE.md vs REVIEW.md onderscheid expliciet gemaakt (native vs conventie)
- Cross-links naar recepten/vastgelopen-fase.md, 04-software/debug-scenario.md, 05-niet-software/wetenschappelijk-onderzoek.md correct

## Decisions

- Scenario-volgorde in beslisboom: runtime errors eerst, dan verify gaps, dan escalatie, dan systemisch — van meest voorkomend naar zeldzaamst
- classifyHandoffIfNeeded als apart scenario behandeld omdat het de meest verwarrende false failure is (lijkt ernstig, is cosmetisch)
- REVIEW.md behandeld als extensie-mechanisme via CLAUDE.md verwijzing, niet als GSD-feature
