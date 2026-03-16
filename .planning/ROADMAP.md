# Roadmap: GSD Meesterschap — Compleet Naslagwerk

## Overview

Het naslagwerk wordt opgebouwd van fundament naar distributie. Eerst de architectuur en commando's (het technische skelet), dan de toepassingen en recepten (het vlees), dan de geavanceerde patronen (de diepte), en tot slot distributie in alle formats en talen. Elke fase levert een coherent, verifieerbaar resultaat — broncode-geverifieerd.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Fundament** - Architectuur en commando-referentie — het technische skelet van het naslagwerk (completed 2026-03-16)
- [x] **Phase 2: Toepassingen & Recepten** - Software/niet-software walkthroughs en concrete stap-voor-stap recepten (completed 2026-03-16)
- [x] **Phase 3: Geavanceerde Patronen** - Expertkennis over optimalisatie, waves, hooks en recovery (completed 2026-03-16)
- [x] **Phase 4: Distributie** - Wiki-format, boekformat, PDF, Engelse vertaling en changelog (completed 2026-03-16, DIST-04 deferred to v2)

## Phase Details

### Phase 1: Fundament
**Goal**: Lezers begrijpen volledig hoe GSD architectureel werkt en kunnen elk commando opzoeken met interne werking
**Depends on**: Nothing (first phase)
**Requirements**: ARCH-01, ARCH-02, ARCH-03, ARCH-04, ARCH-05, ARCH-06, ARCH-07, ARCH-08, ARCH-09, ARCH-10, CMD-01, CMD-02, CMD-03, CMD-04, CMD-05
**Success Criteria** (what must be TRUE):
  1. Lezer kan de volledige flow van commando naar tool uitleggen zonder het naslagwerk te raadplegen
  2. Elk van de 30+ commando's is opzoekbaar met wanneer, waarom en interne werking — inclusief alle drie varianten
  3. Architectuursecties (state management, config, model selectie, git, hooks) zijn verifieerbaar correct tegen de broncode
  4. Lezer begrijpt phase numbering systeem en kan zelf integer/decimal/letter-suffix fasen toepassen
  5. Alle architectuur- en commandobeschrijvingen zijn cross-referenced met werkelijke gsd-tools.cjs code snippets
**Plans:** 5/5 plans complete

Plans:
- [x] 01-01-PLAN.md — Command flow en gsd-tools.cjs anatomie (ARCH-01, ARCH-02)
- [x] 01-02-PLAN.md — State management en config systeem (ARCH-03, ARCH-04)
- [x] 01-03-PLAN.md — Model selectie, context rot en @file: protocol (ARCH-05, ARCH-06, ARCH-07)
- [x] 01-04-PLAN.md — Phase numbering, git integratie en hooks (ARCH-08, ARCH-09, ARCH-10)
- [x] 01-05-PLAN.md — Volledige commando-referentie met categorieen en decision trees (CMD-01..05)

### Phase 2: Toepassingen & Recepten
**Goal**: Lezers kunnen GSD toepassen op concrete scenario's — zowel software als alles daarbuiten — via uitgewerkte walkthroughs en recepten
**Depends on**: Phase 1
**Requirements**: SW-01, SW-02, SW-03, SW-04, SW-05, NSW-01, NSW-02, NSW-03, NSW-04, NSW-05, NSW-06, NSW-07, REC-01, REC-02, REC-03, REC-04, REC-05, REC-06, REC-07
**Success Criteria** (what must be TRUE):
  1. Lezer kan een greenfield project van start tot complete-milestone uitvoeren via de walkthrough
  2. Niet-software sectie bevat minimaal drie volledig uitgewerkte scenario's (boek, wetenschappelijk paper, contentstrategie) die GSD's output-agnostische karakter aantonen
  3. Elk recept is uitvoerbaar als losstaande instructie — geen afhankelijkheid van eerder gelezen secties vereist
  4. NSW-06 wetenschappelijk onderzoek bevat de drie harde gates (data-integriteit, referentie-verificatie, conclusie-validatie) als expliciete checkpoints
**Plans:** 6/6 plans complete

Plans:
- [x] 02-01-PLAN.md — Greenfield walkthrough + eerste-project recept (SW-01, REC-01)
- [x] 02-02-PLAN.md — Output-agnostisch principe + boek walkthrough + boek recept (NSW-01, NSW-02, REC-04)
- [x] 02-03-PLAN.md — Brownfield walkthrough + quick tasks + codebase-overnemen recept (SW-02, SW-05, REC-06)
- [x] 02-04-PLAN.md — Debug scenario + TDD patronen + vastgelopen-fase recept (SW-03, SW-04, REC-02)
- [x] 02-05-PLAN.md — Contentstrategie, businessplan, juridisch, creatief-strategisch (NSW-03, NSW-04, NSW-05, NSW-07)
- [x] 02-06-PLAN.md — Wetenschappelijk onderzoek + gates + resterende recepten (NSW-06, REC-03, REC-05, REC-07)

### Phase 3: Geavanceerde Patronen
**Goal**: Gevorderde gebruikers beheersen optimalisatie, waves, auto-advance, token management, MCP-integratie en recovery patronen
**Depends on**: Phase 2
**Requirements**: PAT-01, PAT-02, PAT-03, PAT-04, PAT-05, PAT-06, PAT-07, PAT-08
**Success Criteria** (what must be TRUE):
  1. Model selectie sectie bevat de volledige 12 agents × 3 profielen matrix met concreet override mechanisme
  2. Waves sectie legt parallel vs sequentieel uit met wanneer-keuze criteria en plan indexing voorbeelden
  3. Vastgelopen fase recovery bevat een bruikbaar beslisboom-diagram of stappenplan
  4. Token management sectie bevat kwantificeerbare richtlijnen (niet alleen "gebruik haiku voor bulk")
**Plans:** 4/4 plans complete

Plans:
- [x] 03-01-PLAN.md — Model selectie optimalisatie + token management (PAT-01, PAT-06)
- [x] 03-02-PLAN.md — Waves systeem + auto-advance chains (PAT-02, PAT-07)
- [x] 03-03-PLAN.md — Vastgelopen fase recovery + CLAUDE.md als stuurinstrument (PAT-05, PAT-03)
- [x] 03-04-PLAN.md — MCP integratie + hooks patronen (PAT-04, PAT-08)

### Phase 4: Distributie
**Goal**: Het complete naslagwerk is beschikbaar in wiki-format, doorlopend boekformat, PDF, Engelse vertaling en met changelog
**Depends on**: Phase 3
**Requirements**: DIST-01, DIST-02, DIST-03, DIST-04, DIST-05
**Success Criteria** (what must be TRUE):
  1. Wiki-format bestaat uit losse .md bestanden met werkende cross-links en een navigeerbare index
  2. Doorlopend boekformat is lineair leesbaar als een document zonder wiki-specifieke fragmentatie
  3. PDF-versie van het boek is gegenereerd en renderbaar
  4. Engelse vertaling dekt 100% van de Nederlandse content — geen secties overgeslagen
  5. Changelog sectie bevat versienummer, datum van verificatie en aanduiding van toekomstige richting
**Plans:** 2/3 plans complete (04-03 deferred)

Plans:
- [x] 04-01-PLAN.md — Wiki-index en cross-link validatie (DIST-01)
- [x] 04-02-PLAN.md — Nederlands boekformat assemblage + PDF-instructies + changelog (DIST-02, DIST-03, DIST-05)
- [ ] 04-03-PLAN.md — Engelse vertaling van het boekformat (DIST-04) — **deferred naar v2**

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Fundament | 5/5 | Complete    | 2026-03-16 |
| 2. Toepassingen & Recepten | 6/6 | Complete   | 2026-03-16 |
| 3. Geavanceerde Patronen | 4/4 | Complete | 2026-03-16 |
| 4. Distributie | 2/3 | Complete (DIST-04 deferred) | 2026-03-16 |
