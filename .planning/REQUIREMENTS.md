# Requirements: GSD Meesterschap — Compleet Naslagwerk

**Defined:** 2026-03-16
**Core Value:** Technisch correcte, broncode-geverifieerde documentatie die elke GSD-gebruiker in staat stelt het framework volledig te benutten.

## v1 Requirements

### Architectuur

- [x] **ARCH-01**: Lezer begrijpt de volledige command flow: commando → workflow → agent → tool
- [x] **ARCH-02**: gsd-tools.cjs anatomie uitgelegd met relevante code snippets uit de broncode
- [x] **ARCH-03**: State management uitgelegd: STATE.md structuur, YAML frontmatter sync, progression engine
- [x] **ARCH-04**: Config systeem uitgelegd: config.json, dot-notation set/get, global defaults, migraties
- [x] **ARCH-05**: Model selectie matrix: 12 agents × 3 profielen, met override mechanisme
- [x] **ARCH-06**: Context rot mechanisme uitgelegd: waarom /clear werkt, hoe frisse context windows de kwaliteit verbeteren
- [x] **ARCH-07**: @file: protocol voor grote payloads uitgelegd
- [x] **ARCH-08**: Phase numbering systeem: integer, letter suffix (12A), decimal (12.1), sorting logica
- [x] **ARCH-09**: Git integratie: commit wrapper, gitignore check, branch strategieën (none/phase/milestone)
- [x] **ARCH-10**: Hooks systeem gedocumenteerd: event-driven automatisering, beschikbare events, configuratie

### Commando Referentie

- [x] **CMD-01**: Alle 30+ commando's individueel gedocumenteerd met wanneer, waarom, en wat het intern doet
- [x] **CMD-02**: Drie varianten per commando uitgelegd: base, -team, -review-teamagents, -review-codexcli
- [x] **CMD-03**: Interne werking per commando: wat gsd-tools.cjs init doet, welke context het laadt
- [x] **CMD-04**: Decision trees: welk commando in welke situatie, met concrete scenario's
- [x] **CMD-05**: Commando categorieën geordend: projectstart, fase-voorbereiding, plannen/uitvoeren, testen/debuggen, roadmap beheer, milestone, sessie management, configuratie

### Geavanceerde Patronen

- [x] **PAT-01**: Model selectie optimalisatie: wanneer opus vs sonnet vs haiku per fase en taaktype
- [x] **PAT-02**: Waves systeem: parallel vs sequentieel, plan indexing, wanneer wat
- [x] **PAT-03**: CLAUDE.md en REVIEW.md als stuurinstrument voor GSD-gedrag
- [x] **PAT-04**: MCP server combinaties met GSD workflows
- [x] **PAT-05**: Vastgelopen fase recovery: escalatie, alternatieve aanpak, fallback patronen
- [x] **PAT-06**: Token management: model profiles, haiku voor mechanische taken, cost optimalisatie
- [x] **PAT-07**: Auto-advance chains (--auto mode) uitgelegd met workflow
- [x] **PAT-08**: Hooks systeem patronen: automatische acties bij events, praktische voorbeelden

### Software Toepassingen

- [x] **SW-01**: Greenfield project walkthrough: van /gsd:new-project tot /gsd:complete-milestone
- [x] **SW-02**: Brownfield walkthrough: /gsd:map-codebase → /gsd:new-milestone → feature toevoegen
- [x] **SW-03**: Debug scenario: /gsd:debug met parallelle agents, systematisch oorzaak vinden
- [x] **SW-04**: TDD patronen: /gsd:validate-phase voor test-architectuur
- [x] **SW-05**: Quick tasks: /gsd:quick voor <30 min werk, met varianten (--discuss, --full)

### Niet-Software Toepassingen

- [x] **NSW-01**: Principe uitgelegd: GSD is output-agnostisch, code → proza, tests → peer review, deploy → publicatie
- [x] **NSW-02**: Boek schrijven: van outline naar manuscript via GSD milestones, volledig uitgewerkt scenario
- [x] **NSW-03**: Contentstrategie: redactionele kalender, tone of voice, distributie via GSD fasen
- [x] **NSW-04**: Businessplan/investeerdersdeck: structuur, data-onderbouwing, iteratie via GSD
- [x] **NSW-05**: Juridische documentatie/rapportages: structuur, nauwkeurigheid, bronverificatie
- [x] **NSW-06**: Wetenschappelijk onderzoek: hypothese → experiment → data → analyse → paper, met drie harde gates (data-integriteit, referentie-verificatie, conclusie-validatie)
- [x] **NSW-07**: Creatieve/strategische output: elk domein waar structuur en kwaliteitscontrole telt

### Recepten

- [x] **REC-01**: Recept: Eerste project opzetten (stap-voor-stap)
- [x] **REC-02**: Recept: Vastgelopen fase diagnosticeren en fixen
- [x] **REC-03**: Recept: Mid-project scope change afhandelen
- [x] **REC-04**: Recept: Boek schrijven via GSD (volledig uitgewerkt)
- [x] **REC-05**: Recept: Wetenschappelijk paper via GSD (met verificatie gates)
- [x] **REC-06**: Recept: Bestaande codebase overnemen en uitbreiden
- [x] **REC-07**: Recept: Model profiel optimaliseren voor jouw project

### Distributie

- [x] **DIST-01**: Wiki-format: losse .md bestanden met cross-links en index
- [x] **DIST-02**: Doorlopend boek format: lineair leesbaar document
- [x] **DIST-03**: PDF versie van het doorlopende boek (instructies opgenomen, geen tooling)
- [ ] **DIST-04**: Engelse vertaling van het complete naslagwerk — **deferred naar v2**
- [x] **DIST-05**: Changelog sectie: versie-tracking, wat recent veranderd is

## v2 Requirements

### Verdieping
- **V2-01**: Interactieve voorbeelden of playground concepten
- **V2-02**: Community bijdrage richtlijnen
- **V2-03**: GSD plugin/skill development handleiding
- **V2-04**: Performance benchmarks (tokens/kosten per workflow)
- **V2-05**: Engelse vertaling van het complete naslagwerk (oorspronkelijk DIST-04)

## Out of Scope

| Feature | Reason |
|---------|--------|
| Beginnersgids / Getting Started | Doelgroep kent GSD al |
| GSD broncode wijzigingen | We documenteren, niet refactoren |
| Video/interactieve content | Alleen tekst en code |
| Framework vergelijkingen | GSD staat centraal |
| GSD installatie instructies | Wordt elders gedocumenteerd |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| ARCH-01 | Phase 1 | Complete |
| ARCH-02 | Phase 1 | Complete |
| ARCH-03 | Phase 1 | Complete |
| ARCH-04 | Phase 1 | Complete |
| ARCH-05 | Phase 1 | Complete |
| ARCH-06 | Phase 1 | Complete |
| ARCH-07 | Phase 1 | Complete |
| ARCH-08 | Phase 1 | Complete |
| ARCH-09 | Phase 1 | Complete |
| ARCH-10 | Phase 1 | Complete |
| CMD-01 | Phase 1 | Complete |
| CMD-02 | Phase 1 | Complete |
| CMD-03 | Phase 1 | Complete |
| CMD-04 | Phase 1 | Complete |
| CMD-05 | Phase 1 | Complete |
| PAT-01 | Phase 3 | Complete (03-01) |
| PAT-02 | Phase 3 | Complete (03-02) |
| PAT-03 | Phase 3 | Complete (03-03) |
| PAT-04 | Phase 3 | Complete (03-04) |
| PAT-05 | Phase 3 | Complete (03-03) |
| PAT-06 | Phase 3 | Complete (03-01) |
| PAT-07 | Phase 3 | Complete (03-02) |
| PAT-08 | Phase 3 | Complete (03-04) |
| SW-01 | Phase 2 | Complete (02-01) |
| SW-02 | Phase 2 | Complete (02-03) |
| SW-03 | Phase 2 | Complete |
| SW-04 | Phase 2 | Complete |
| SW-05 | Phase 2 | Complete (02-03) |
| NSW-01 | Phase 2 | Complete (02-02) |
| NSW-02 | Phase 2 | Complete (02-02) |
| NSW-03 | Phase 2 | Complete |
| NSW-04 | Phase 2 | Complete |
| NSW-05 | Phase 2 | Complete |
| NSW-06 | Phase 2 | Complete (02-06) |
| NSW-07 | Phase 2 | Complete |
| REC-01 | Phase 2 | Complete (02-01) |
| REC-02 | Phase 2 | Complete |
| REC-03 | Phase 2 | Complete (02-06) |
| REC-04 | Phase 2 | Complete (02-02) |
| REC-05 | Phase 2 | Complete (02-06) |
| REC-06 | Phase 2 | Complete (02-03) |
| REC-07 | Phase 2 | Complete (02-06) |
| DIST-01 | Phase 4 | Complete (04-01) |
| DIST-02 | Phase 4 | Complete (04-02) |
| DIST-03 | Phase 4 | Complete (04-02) |
| DIST-04 | Phase 4 | Deferred to v2 |
| DIST-05 | Phase 4 | Complete (04-02) |

**Coverage:**
- v1 requirements: 42 total
- Mapped to phases: 42
- Unmapped: 0 ✓

---
*Requirements defined: 2026-03-16*
*Last updated: 2026-03-16 after roadmap creation*
