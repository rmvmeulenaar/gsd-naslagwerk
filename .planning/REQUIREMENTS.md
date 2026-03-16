# Requirements: GSD Meesterschap — Compleet Naslagwerk

**Defined:** 2026-03-16
**Core Value:** Technisch correcte, broncode-geverifieerde documentatie die elke GSD-gebruiker in staat stelt het framework volledig te benutten.

## v1 Requirements

### Architectuur

- [ ] **ARCH-01**: Lezer begrijpt de volledige command flow: commando → workflow → agent → tool
- [ ] **ARCH-02**: gsd-tools.cjs anatomie uitgelegd met relevante code snippets uit de broncode
- [ ] **ARCH-03**: State management uitgelegd: STATE.md structuur, YAML frontmatter sync, progression engine
- [ ] **ARCH-04**: Config systeem uitgelegd: config.json, dot-notation set/get, global defaults, migraties
- [ ] **ARCH-05**: Model selectie matrix: 12 agents × 3 profielen, met override mechanisme
- [ ] **ARCH-06**: Context rot mechanisme uitgelegd: waarom /clear werkt, hoe frisse context windows de kwaliteit verbeteren
- [ ] **ARCH-07**: @file: protocol voor grote payloads uitgelegd
- [ ] **ARCH-08**: Phase numbering systeem: integer, letter suffix (12A), decimal (12.1), sorting logica
- [ ] **ARCH-09**: Git integratie: commit wrapper, gitignore check, branch strategieën (none/phase/milestone)
- [ ] **ARCH-10**: Hooks systeem gedocumenteerd: event-driven automatisering, beschikbare events, configuratie

### Commando Referentie

- [ ] **CMD-01**: Alle 30+ commando's individueel gedocumenteerd met wanneer, waarom, en wat het intern doet
- [ ] **CMD-02**: Drie varianten per commando uitgelegd: base, -team, -review-teamagents, -review-codexcli
- [ ] **CMD-03**: Interne werking per commando: wat gsd-tools.cjs init doet, welke context het laadt
- [ ] **CMD-04**: Decision trees: welk commando in welke situatie, met concrete scenario's
- [ ] **CMD-05**: Commando categorieën geordend: projectstart, fase-voorbereiding, plannen/uitvoeren, testen/debuggen, roadmap beheer, milestone, sessie management, configuratie

### Geavanceerde Patronen

- [ ] **PAT-01**: Model selectie optimalisatie: wanneer opus vs sonnet vs haiku per fase en taaktype
- [ ] **PAT-02**: Waves systeem: parallel vs sequentieel, plan indexing, wanneer wat
- [ ] **PAT-03**: CLAUDE.md en REVIEW.md als stuurinstrument voor GSD-gedrag
- [ ] **PAT-04**: MCP server combinaties met GSD workflows
- [ ] **PAT-05**: Vastgelopen fase recovery: escalatie, alternatieve aanpak, fallback patronen
- [ ] **PAT-06**: Token management: model profiles, haiku voor mechanische taken, cost optimalisatie
- [ ] **PAT-07**: Auto-advance chains (--auto mode) uitgelegd met workflow
- [ ] **PAT-08**: Hooks systeem patronen: automatische acties bij events, praktische voorbeelden

### Software Toepassingen

- [ ] **SW-01**: Greenfield project walkthrough: van /gsd:new-project tot /gsd:complete-milestone
- [ ] **SW-02**: Brownfield walkthrough: /gsd:map-codebase → /gsd:new-milestone → feature toevoegen
- [ ] **SW-03**: Debug scenario: /gsd:debug met parallelle agents, systematisch oorzaak vinden
- [ ] **SW-04**: TDD patronen: /gsd:validate-phase voor test-architectuur
- [ ] **SW-05**: Quick tasks: /gsd:quick voor <30 min werk, met varianten (--discuss, --full)

### Niet-Software Toepassingen

- [ ] **NSW-01**: Principe uitgelegd: GSD is output-agnostisch, code → proza, tests → peer review, deploy → publicatie
- [ ] **NSW-02**: Boek schrijven: van outline naar manuscript via GSD milestones, volledig uitgewerkt scenario
- [ ] **NSW-03**: Contentstrategie: redactionele kalender, tone of voice, distributie via GSD fasen
- [ ] **NSW-04**: Businessplan/investeerdersdeck: structuur, data-onderbouwing, iteratie via GSD
- [ ] **NSW-05**: Juridische documentatie/rapportages: structuur, nauwkeurigheid, bronverificatie
- [ ] **NSW-06**: Wetenschappelijk onderzoek: hypothese → experiment → data → analyse → paper, met drie harde gates (data-integriteit, referentie-verificatie, conclusie-validatie)
- [ ] **NSW-07**: Creatieve/strategische output: elk domein waar structuur en kwaliteitscontrole telt

### Recepten

- [ ] **REC-01**: Recept: Eerste project opzetten (stap-voor-stap)
- [ ] **REC-02**: Recept: Vastgelopen fase diagnosticeren en fixen
- [ ] **REC-03**: Recept: Mid-project scope change afhandelen
- [ ] **REC-04**: Recept: Boek schrijven via GSD (volledig uitgewerkt)
- [ ] **REC-05**: Recept: Wetenschappelijk paper via GSD (met verificatie gates)
- [ ] **REC-06**: Recept: Bestaande codebase overnemen en uitbreiden
- [ ] **REC-07**: Recept: Model profiel optimaliseren voor jouw project

### Distributie

- [ ] **DIST-01**: Wiki-format: losse .md bestanden met cross-links en index
- [ ] **DIST-02**: Doorlopend boek format: lineair leesbaar document
- [ ] **DIST-03**: PDF versie van het doorlopende boek
- [ ] **DIST-04**: Engelse vertaling van het complete naslagwerk
- [ ] **DIST-05**: Changelog sectie: versie-tracking, wat recent veranderd is

## v2 Requirements

### Verdieping
- **V2-01**: Interactieve voorbeelden of playground concepten
- **V2-02**: Community bijdrage richtlijnen
- **V2-03**: GSD plugin/skill development handleiding
- **V2-04**: Performance benchmarks (tokens/kosten per workflow)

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
| ARCH-01 | TBD | Pending |
| ARCH-02 | TBD | Pending |
| ARCH-03 | TBD | Pending |
| ARCH-04 | TBD | Pending |
| ARCH-05 | TBD | Pending |
| ARCH-06 | TBD | Pending |
| ARCH-07 | TBD | Pending |
| ARCH-08 | TBD | Pending |
| ARCH-09 | TBD | Pending |
| ARCH-10 | TBD | Pending |
| CMD-01 | TBD | Pending |
| CMD-02 | TBD | Pending |
| CMD-03 | TBD | Pending |
| CMD-04 | TBD | Pending |
| CMD-05 | TBD | Pending |
| PAT-01 | TBD | Pending |
| PAT-02 | TBD | Pending |
| PAT-03 | TBD | Pending |
| PAT-04 | TBD | Pending |
| PAT-05 | TBD | Pending |
| PAT-06 | TBD | Pending |
| PAT-07 | TBD | Pending |
| PAT-08 | TBD | Pending |
| SW-01 | TBD | Pending |
| SW-02 | TBD | Pending |
| SW-03 | TBD | Pending |
| SW-04 | TBD | Pending |
| SW-05 | TBD | Pending |
| NSW-01 | TBD | Pending |
| NSW-02 | TBD | Pending |
| NSW-03 | TBD | Pending |
| NSW-04 | TBD | Pending |
| NSW-05 | TBD | Pending |
| NSW-06 | TBD | Pending |
| NSW-07 | TBD | Pending |
| REC-01 | TBD | Pending |
| REC-02 | TBD | Pending |
| REC-03 | TBD | Pending |
| REC-04 | TBD | Pending |
| REC-05 | TBD | Pending |
| REC-06 | TBD | Pending |
| REC-07 | TBD | Pending |
| DIST-01 | TBD | Pending |
| DIST-02 | TBD | Pending |
| DIST-03 | TBD | Pending |
| DIST-04 | TBD | Pending |
| DIST-05 | TBD | Pending |

**Coverage:**
- v1 requirements: 42 total
- Mapped to phases: 0
- Unmapped: 42 ⚠️

---
*Requirements defined: 2026-03-16*
*Last updated: 2026-03-16 after initial definition*
