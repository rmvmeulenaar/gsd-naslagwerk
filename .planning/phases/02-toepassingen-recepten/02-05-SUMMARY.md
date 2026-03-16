---
phase: 02-toepassingen-recepten
plan: 05
subsystem: naslagwerk/05-niet-software
tags: [niet-software, walkthroughs, NSW-03, NSW-04, NSW-05, NSW-07, output-agnostisch]
requires:
  - 02-02 (output-agnostisch-principe.md en boek-schrijven.md als NSW-01 en NSW-02 ankers)
provides:
  - naslagwerk/05-niet-software/contentstrategie.md (NSW-03)
  - naslagwerk/05-niet-software/businessplan.md (NSW-04)
  - naslagwerk/05-niet-software/juridische-documentatie.md (NSW-05)
  - naslagwerk/05-niet-software/creatief-strategisch.md (NSW-07)
affects:
  - output-agnostisch-principe.md (nu volledig gecros-linked vanuit 4 walkthroughs)
  - naslagwerk/05-niet-software/ sectie compleet (op NSW-06 na)
tech-stack:
  added: []
  patterns:
    - domein-specifieke mapping tabel per walkthrough (contentstrategie, businessplan, juridisch)
    - CLAUDE.md als kwaliteitsgate patroon (bronverificatie, aanname-consistentie, definitie-controle)
    - brownfield-aanpak voor bestaande documentatie (migratie via --prd)
key-files:
  created:
    - naslagwerk/05-niet-software/contentstrategie.md
    - naslagwerk/05-niet-software/businessplan.md
    - naslagwerk/05-niet-software/juridische-documentatie.md
    - naslagwerk/05-niet-software/creatief-strategisch.md
  modified: []
decisions:
  - "Alle vier walkthroughs bewust boven 1500 woorden gehouden (1245-2037) conform locked CONTEXT.md beslissing"
  - "CLAUDE.md kwaliteitsgate patroon geintroduceerd in businessplan en juridische-documentatie als voorbode op NSW-06"
  - "creatief-strategisch.md bewust GEEN stap-voor-stap walkthrough maar generaliserend principe-document"
metrics:
  duration_minutes: 45
  completed: 2026-03-16
  tasks_completed: 2
  files_created: 4
---

# Phase 02 Plan 05: Niet-Software Walkthroughs (NSW-03 t/m NSW-07) Summary

**One-liner:** Vier niet-software GSD-walkthroughs — contentstrategie, businessplan, juridische documentatie, en generaliserende afsluiting — elk met domein-mapping tabel, 1245-2037 woorden, en cross-links naar output-agnostisch-principe.md.

---

## Wat is gebouwd

Vier walkthroughs die de breedte van GSD's toepasbaarheid aantonen op niet-software domeinen:

**contentstrategie.md (NSW-03) — 1883 woorden**
Volledige walkthrough van contentstrategie-opzet: doelgroep-analyse via `new-project`, tone of voice vastleggen via `discuss-phase`, contentpijlers plannen en uitvoeren, editorial review via `verify-work`. Bevat variaties voor bestaande content migreren en seizoensgebonden kalenders.

**businessplan.md (NSW-04) — 2037 woorden**
Walkthrough van businessplan schrijven inclusief investeerdersdeck-variatie. Introduceert CLAUDE.md als data-integriteitsgate — claims markeren als `[BRON NODIG]`, aannames documenteren als locked decisions, financiële consistentiecheck door verifier. Verwijst naar NSW-06 gates als het volledigste template.

**juridische-documentatie.md (NSW-05) — 2013 woorden**
Walkthrough voor AVG-compliance documentenpakket (verwerkersovereenkomst, privacyverklaring, toestemmingsformulier, datalekprotocol). CLAUDE.md bronverificatie-gate als harde gate: `[VERIFICATIE VEREIST]` voor niet-geverifieerde wetsverwijzingen, `[DEFINITIE-CONFLICT]` voor inconsistenties over documenten, `[JURIDISCHE TOETSING VEREIST]` voor interpretatie-kwesties. Cross-document consistentiecheck als laatste fase.

**creatief-strategisch.md (NSW-07) — 1245 woorden**
Sluitingspagina van de niet-software sectie. Geen walkthrough maar een generalisatie: vier stappen om GSD toe te passen op elk nieuw domein, voorbeelden voor 10+ domeinen (curriculum, event, productontwerp, marketing, organisatieontwikkeling), en expliciete grens van wanneer GSD minder geschikt is. Verwijst naar alle NSW-walkthroughs.

---

## Deviations from Plan

None — plan executed exactly as written. Walkthroughs zijn bewust boven het plan-minimum (800-1200 woorden) gehouden om te voldoen aan de locked CONTEXT.md beslissing van 1500+ woorden.

---

## Verificatie

Alle vier bestanden:
- Bevatten domein-specifieke mapping tabel (verplicht per plan)
- Verwijzen naar output-agnostisch-principe.md (verplicht cross-link)
- Beschrijven hoe GSD het proces organiseert, niet hoe GSD inhoud schrijft (Pitfall 3 vermeden)

creatief-strategisch.md:
- Verwijst naar alle andere NSW-walkthroughs (boek-schrijven, contentstrategie, businessplan, juridische-documentatie, wetenschappelijk-onderzoek)
- Bevat voorbeelden van 10+ domeinen (eis: 4+)
- Sluit de niet-software sectie af als generalisatie

---

## Self-Check: PASSED

Bestanden aanwezig:
- FOUND: naslagwerk/05-niet-software/contentstrategie.md
- FOUND: naslagwerk/05-niet-software/businessplan.md
- FOUND: naslagwerk/05-niet-software/juridische-documentatie.md
- FOUND: naslagwerk/05-niet-software/creatief-strategisch.md

Commits aanwezig:
- e84b454 feat(02-05): schrijf contentstrategie.md en businessplan.md (NSW-03, NSW-04)
- 68d3018 feat(02-05): schrijf juridische-documentatie.md en creatief-strategisch.md (NSW-05, NSW-07)
