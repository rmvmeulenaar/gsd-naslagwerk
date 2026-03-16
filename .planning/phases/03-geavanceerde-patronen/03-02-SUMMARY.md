---
plan: 03-02
status: complete
completed: 2026-03-16
duration: ~5min
---

# Summary: 03-02 Waves Systeem & Auto-Advance Chains

## What Was Built

Twee wiki-bestanden in `naslagwerk/03-patronen/` die samen het executie-orkestratie verhaal van GSD documenteren:

1. **waves-systeem.md** (PAT-02, 1525 woorden) — Wave discovery via `phase-plan-index`, dependency-analyse, parallel vs sequentieel wanneer-keuze criteria tabel, concreet voorbeeld van foute vs goede wave-indeling, kopieerbaar PLAN.md frontmatter template, parallelisatie config.

2. **auto-advance-chains.md** (PAT-07, 644 woorden) — Exacte drie-lagen vlaglogica (`_auto_chain_active`, `workflow.auto_advance`, `--auto`), vlaglogica bij handmatige start, Skill vs Task rationale (runtime freeze preventie), stopconditie, kopieerbaar config.json template.

## Key Files

| Type | Path |
|------|------|
| created | naslagwerk/03-patronen/waves-systeem.md |
| created | naslagwerk/03-patronen/auto-advance-chains.md |

## Verification

- waves-systeem.md: 39 matches op kernbegrippen (PASS, drempel 5)
- auto-advance-chains.md: 18 matches op kernbegrippen (PASS, drempel 4)
- Woordenaantal waves-systeem: 1525 (>1500 requirement)
- Woordenaantal auto-advance: 644 (binnen 600-800 range)
- Cross-links naar command-flow.md, config-systeem.md, hooks.md aanwezig
- Drie-lagen vlaglogica exact overgenomen uit plan-phase.md stap 14

## Decisions

- Waves-systeem bevat drie voorbeelden (fout, goed, nog beter) in plaats van de gevraagde twee — het derde voorbeeld toont parallelle onafhankelijke werk gecombineerd met dependencies
- Auto-advance bevat expliciete uitleg waarom `_auto_chain_active` wordt gewist bij handmatige start — dit veiligheidsmechanisme is subtiel maar cruciaal

## Self-Check: PASSED
