# Phase 2: Toepassingen & Recepten - Research

**Researched:** 2026-03-16
**Domain:** Technische documentatie — walkthrough en recept formats voor een CLI-workflow framework
**Confidence:** HIGH (broncode geverifieerd, Phase 1 output bestudeerd, workflow-bestanden gelezen)

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Walkthrough diepte**
- Volledige walkthroughs: elk scenario van begin tot eind uitgewerkt
- 1500+ woorden per scenario — genoeg om blind te kunnen volgen zonder na te denken
- Exacte commando's met verwachte outputs en tussenresultaten
- Waar relevant: schermvoorbeelden van STATE.md, ROADMAP.md, PLAN.md in tussenstadia
- Elk scenario toont de volledige levenscyclus: new-project → plan-phase → execute-phase → verify-work → complete-milestone

**Verhouding walkthroughs en recepten**
- Bewuste overlap met andere lens: walkthroughs en recepten behandelen dezelfde scenario's maar met verschillende doelen
- Walkthroughs (in 04-software/ en 05-niet-software/): verhalend, educatief, uitleg bij elke stap — voor begrip
- Recepten (in recepten/): puur procedureel, stappenlijst zonder uitleg — voor als je het al weet en snel wilt handelen
- Recepten zijn losstaand uitvoerbaar — geen afhankelijkheid van eerder gelezen secties
- Cross-links: recept verwijst naar walkthrough voor achtergrond, walkthrough verwijst naar recept voor snelle referentie

**Wetenschappelijk onderzoek gates (NSW-06)**
- Als CLAUDE.md regels: de drie harde gates (data-integriteit, referentie-verificatie, conclusie-validatie) worden gedocumenteerd als concrete CLAUDE.md instructies
- Toon exact welke regels je in CLAUDE.md zet en waarom ze werken
- Demonstreer hoe Claude deze gates automatisch afdwingt zonder dat de gebruiker eraan hoeft te denken
- Dit is het meest unieke deel van het naslagwerk — niemand anders heeft dit gedocumenteerd
- Voorbeeld CLAUDE.md blokken zijn copy-paste klaar

### Claude's Discretion
- Welke tussenresultaten (STATE.md, PLAN.md) het meest illustratief zijn per walkthrough
- Exacte volgorde van niet-software scenario's
- Hoe gedetailleerd de "verwachte output" blokken zijn per stap
- Welke recepten 1:1 mappen op walkthroughs en welke uniek zijn

### Deferred Ideas (OUT OF SCOPE)
- Geavanceerde patronen (waves, auto-advance, token management, MCP) — Phase 3
- Wiki cross-link validatie en index — Phase 4
- Boekformat generatie — Phase 4
- PDF en Engelse vertaling — Phase 4
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| SW-01 | Greenfield project walkthrough: van /gsd:new-project tot /gsd:complete-milestone | new-project.md workflow volledig gelezen; GSD-HANDLEIDING.md snelstart-sectie bruikbaar als basis |
| SW-02 | Brownfield walkthrough: /gsd:map-codebase → /gsd:new-milestone → feature toevoegen | map-codebase.md workflow gelezen; brownfield-detectie in init new-project gedocumenteerd |
| SW-03 | Debug scenario: /gsd:debug met parallelle agents, systematisch oorzaak vinden | diagnose-issues.md workflow gelezen; parallel gap-agent patroon begrepen |
| SW-04 | TDD patronen: /gsd:validate-phase voor test-architectuur | validate-phase workflow bestaat; nyquist_validation in config.json bevestigd |
| SW-05 | Quick tasks: /gsd:quick voor <30 min werk, met varianten (--discuss, --full) | quick.md workflow volledig gelezen; drie varianten en hun volgorde gedocumenteerd |
| NSW-01 | Principe uitgelegd: GSD is output-agnostisch, code → proza, tests → peer review, deploy → publicatie | Mapping tabel is afleidbaar uit GSD's agent-architectuur; geen eigen GSD-documentatie hierover |
| NSW-02 | Boek schrijven: van outline naar manuscript via GSD milestones, volledig uitgewerkt scenario | Ankerscenario voor niet-software; mapping code→proza het duidelijkst hier |
| NSW-03 | Contentstrategie: redactionele kalender, tone of voice, distributie via GSD fasen | Afgeleid van NSW-01 principe; geen speciale GSD-functionaliteit nodig |
| NSW-04 | Businessplan/investeerdersdeck: structuur, data-onderbouwing, iteratie via GSD | Afgeleid van NSW-01 principe; NSW-06 gates deels toepasbaar |
| NSW-05 | Juridische documentatie/rapportages: structuur, nauwkeurigheid, bronverificatie | NSW-06 gates toepasbaar; CLAUDE.md als kwaliteitsgate uitlegbaar |
| NSW-06 | Wetenschappelijk onderzoek: drie harde gates als CLAUDE.md regels | CLAUDE.md mechanisme volledig begrepen; copy-paste blokken vereist |
| NSW-07 | Creatieve/strategische output: elk domein waar structuur en kwaliteitscontrole telt | Samenvatting van NSW-01 t/m NSW-06; principes generaliseren |
| REC-01 | Recept: Eerste project opzetten (stap-voor-stap) | Procedurele versie van SW-01; commando-referentie.md als bron |
| REC-02 | Recept: Vastgelopen fase diagnosticeren en fixen | diagnose-issues + plan-phase --gaps stroom begrepen |
| REC-03 | Recept: Mid-project scope change afhandelen | insert-phase en discuss-phase patronen begrepen |
| REC-04 | Recept: Boek schrijven via GSD (volledig uitgewerkt) | Procedurele versie van NSW-02 |
| REC-05 | Recept: Wetenschappelijk paper via GSD (met verificatie gates) | Procedurele versie van NSW-06 inclusief CLAUDE.md blokken |
| REC-06 | Recept: Bestaande codebase overnemen en uitbreiden | Procedurele versie van SW-02 |
| REC-07 | Recept: Model profiel optimaliseren voor jouw project | /gsd:set-profile en /gsd:settings gedocumenteerd in commando-referentie |
</phase_requirements>

---

## Summary

Phase 2 is een puur schrijftaak: geen nieuwe code, geen nieuwe tools. De enige kennisbron is de GSD-broncode zelf (al geverifieerd in Phase 1) en de walkthrough-structuren die hieruit afleidbaar zijn. De centrale uitdaging is niet technisch maar redactioneel: hoe schrijf je een walkthrough die educatief genoeg is voor begrip EN precies genoeg voor blinde uitvoering?

Het fundament is gelegd. Phase 1 heeft alle architectuurpagina's en commando-referentie opgeleverd. Phase 2 bouwt daar bovenop: walkthroughs cross-linken naar command-flow.md en commando-referentie.md, recepten linken naar individuele commandopagina's. De drie mappen (04-software/, 05-niet-software/, recepten/) leveren samen 19 requirements — gemiddeld 1-3 requirements per deliverable bestand.

Het meest kritieke inzicht voor de planner: niet alle 19 requirements zijn gelijkwaardig complex. SW-01 (greenfield walkthrough) en NSW-02 (boek schrijven) zijn ankerscenario's van 1500+ woorden met STATE.md-snapshots. NSW-06 (wetenschappelijk onderzoek) vereist concrete CLAUDE.md copy-paste blokken — uniek en differentiërend. REC-01 t/m REC-07 zijn procedurele samenvattingen die afleidbaar zijn uit de walkthroughs maar bewust andere toon hebben.

**Primary recommendation:** Plan de ankerscenario's (SW-01, NSW-02, NSW-06) als eerste tasks per wave. Alle andere walkthroughs en recepten zijn korter en sneller te schrijven als de ankers klaar zijn om naar te cross-linken.

---

## Standard Stack

### Core
| Gereedschap | Versie | Doel | Waarom standaard |
|-------------|--------|------|-----------------|
| Markdown (.md) | — | Alle deliverables | Bestaand format van Phase 1; wiki-target in Phase 4 |
| GSD-broncode | Huidig | Primaire kennisbron voor alle walkthroughs | Enige autoritatieve bron voor exacte commando-outputs |
| Phase 1 naslagwerk | Huidig | Cross-link bestemming voor walkthroughs en recepten | Architectuurpagina's en commando-referentie zijn al af |

### Bestandsstructuur deliverables
```
naslagwerk/
├── 03-toepassingen-inleiding/   # NSW-01: output-agnostisch principe
├── 04-software/                  # SW-01, SW-02, SW-03, SW-04, SW-05
│   ├── greenfield-walkthrough.md
│   ├── brownfield-walkthrough.md
│   ├── debug-scenario.md
│   ├── tdd-patronen.md
│   └── quick-tasks.md
├── 05-niet-software/             # NSW-01..07
│   ├── output-agnostisch-principe.md
│   ├── boek-schrijven.md
│   ├── contentstrategie.md
│   ├── businessplan.md
│   ├── juridische-documentatie.md
│   ├── wetenschappelijk-onderzoek.md
│   └── creatief-strategisch.md
└── recepten/                     # REC-01..07
    ├── eerste-project.md
    ├── vastgelopen-fase.md
    ├── scope-change.md
    ├── boek-schrijven.md
    ├── wetenschappelijk-paper.md
    ├── codebase-overnemen.md
    └── model-profiel-optimaliseren.md
```

---

## Architecture Patterns

### Pattern 1: Walkthrough structuur (SW-01 als template)

Elke walkthrough volgt deze vaste opbouw — bewezen uit Phase 1's commando-referentie format.

**Secties:**
1. **Scenario** — 2-3 zinnen die de startpositie beschrijven ("Je wilt een webapp bouwen. Je hebt nog geen code.")
2. **Wat je nodig hebt** — Precondities (GSD actief, leeg project directory)
3. **Volledige walkthrough** — Stap-voor-stap met exacte commando's
4. **Verwachte output blokken** — Wat je in de terminal ziet na elk commando
5. **Tussenstand snapshots** — STATE.md of ROADMAP.md na sleutelmomenten
6. **Variaties en randgevallen** — Wat te doen als X niet klopt
7. **Zie ook** — Links naar commando-referentie.md en relevante architectuurpagina's

**Verwachte output blok format (uit GSD-HANDLEIDING.md patroon):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Mijn Webapp**

| Artifact       | Location                    |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Config         | `.planning/config.json`     |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**4 phases** | **12 requirements** | Ready to build ✓
```

### Pattern 2: Recept structuur (procedureel, geen uitleg)

Recepten zijn beknopt en direct uitvoerbaar. Geen narratief, geen achtergrond.

**Secties:**
1. **Wanneer te gebruiken** — 1 zin
2. **Stappen** — Genummerde commandolijst met minimale annotaties
3. **Zie ook** — Link naar bijbehorende walkthrough voor context

**Voorbeeld recept-fragment:**
```markdown
## Recept: Eerste project opzetten

**Wanneer:** Bij een nieuw project in een lege of nieuwe directory.

1. `/gsd:new-project` — beantwoord de vragen over je project
2. `/gsd:plan-phase 1` — GSD maakt een gedetailleerd plan
3. `/gsd:execute-phase 1` — agents voeren het plan uit
4. `/gsd:verify-work 1` — test of alles werkt
5. Herhaal stappen 2-4 voor elke volgende fase
6. `/gsd:audit-milestone` — check of alle requirements gedekt zijn
7. `/gsd:complete-milestone` — afsluiten en taggen

**Zie ook:** [Greenfield walkthrough](../04-software/greenfield-walkthrough.md) voor uitleg bij elke stap.
```

### Pattern 3: Output-agnostische mapping tabel (NSW-01 als inleiding)

Voor niet-software toepassingen heeft elke walkthrough een expliciete mapping-tabel die GSD-begrippen vertaalt naar het domein.

```markdown
| GSD concept | Software equivalent | Boek equivalent | Paper equivalent |
|-------------|--------------------|-----------------|--------------------|
| Fase        | Feature set        | Hoofdstuk cluster | Onderzoeksfase   |
| Plan        | Module of component | Sectie of hoofdstuk | Subsectie      |
| Commit      | Git commit         | Draft versie    | Data snapshot      |
| Test        | Unit/integration test | Peer review | Data-integriteitscheck |
| Deploy      | Release/publish    | Publicatie      | Indiening / preprint |
| Milestone   | Versie (v1.0)      | Manuscript v1   | Paper v1           |
```

Dit is de spil van de niet-software sectie. Elk NSW-scenario hergebruikt deze mapping en geeft domein-specifieke invulling.

### Pattern 4: CLAUDE.md gates (NSW-06 kernpatroon)

Voor NSW-06 (wetenschappelijk onderzoek) worden drie harde gates als CLAUDE.md-instructies geformuleerd. Dit is het meest unieke deel van Phase 2.

**Gate 1 — Data-integriteit:**
```markdown
## Wetenschappelijke Data Integriteit

Voordat je conclusies trekt uit data:
- STOP als ruwe data niet beschikbaar is als bestand (JSON/CSV/tsv) — vraag het op
- STOP als de data niet reproduceerbaar is — documenteer hoe je het gegenereerd hebt
- STOP als n < 30 voor kwantitatieve claims zonder expliciete vermelding van de beperking
```

**Gate 2 — Referentie-verificatie:**
```markdown
## Referentie Verificatie

Bij elke wetenschappelijke claim met een bron:
- VERIFIEER elke referentie bestaat via WebSearch of Context7 voordat je hem opneemt
- MARKEER niet-geverifieerde claims met [ONBEVESTIGD] en noteer waarom
- GEBRUIK NOOIT training-data als primaire bron voor wetenschappelijke feiten — verifieer altijd
- Ghost references zijn verboden: bibliografie bevat ALLEEN bronnen die in de tekst voorkomen
```

**Gate 3 — Conclusie-validatie:**
```markdown
## Conclusie Validatie

Voordat je conclusies formuleert:
- Toets elke conclusie: welke data onderbouwt dit precies?
- Onderscheid correlatie en causaliteit expliciet in de tekst
- Documenteer beperkingen van het onderzoek voor elke kwantitatieve claim
- Een onafhankelijke agent reviewt de conclusies — nooit self-review
```

**Waarom dit werkt:** CLAUDE.md wordt gelezen door ELKE agent die spawnt (execute-phase laadt CLAUDE.md expliciet als `./CLAUDE.md` in files_to_read). De gates zijn dus automatisch actief zonder dat de gebruiker eraan denkt.

### Pattern 5: Ankerscenario-structuur (SW-01 en NSW-02)

SW-01 (greenfield) en NSW-02 (boek schrijven) zijn ankerscenario's. Ze zijn het meest volledig en worden door andere walkthroughs geciteerd.

**SW-01 structuur:**
- Volgt de volledige GSD lifecycle: new-project → discuss-phase → research-phase → plan-phase → execute-phase → verify-work → complete-milestone
- Toont STATE.md snapshot na elk sleutelmoment
- Toont ROADMAP.md progressie na elke fase
- 1500-2000 woorden

**NSW-02 structuur (boek):**
- Begint met de output-agnostische mapping tabel
- Vertaalt GSD lifecycle naar boek-lifecycle
- Toont hoe een "fase" een hoofdstukcluster is, hoe een "commit" een draft-versie is
- Concrete woordtelling en output-blokken die boek-specifiek zijn
- 1500-2000 woorden

### Anti-Patterns to Avoid

- **Walkthrough die commands aanneemt zonder output te tonen:** Elke commando moet een "verwachte output" blok hebben. Lezers moeten weten of ze op de goede plek zijn.
- **Recept met uitleg:** Recepten zijn puur procedureel. Uitleg hoort in de walkthrough. Als je wil uitleggen waarom een stap bestaat, link naar de walkthrough.
- **NSW walkthrough zonder mapping tabel:** Niet-software walkthroughs die de mapping (code→proza etc.) niet expliciet maken, verliezen hun didactische waarde.
- **NSW-06 gates als proza in plaats van CLAUDE.md blokken:** De gates moeten copy-paste klaar zijn als CLAUDE.md instructies, niet als uitleg over wat gates zijn.
- **Cross-links naar niet-bestaande Phase 3 pagina's:** Phase 3 (waves, auto-advance, token management) is nog niet geschreven. Walkthroughs mogen hier naar verwijzen als "zie ook (toekomstig)" maar niet ervan afhangen.

---

## Don't Hand-Roll

| Probleem | Niet zelf bouwen | Gebruik in plaats | Waarom |
|----------|-----------------|-------------------|--------|
| Verwachte terminal output | Zelf verzinnen wat GSD output | Bestaande GSD-HANDLEIDING.md en workflow-bestanden | Exacte banners staan in workflow .md files; incorrect verzinnen ondermijnt vertrouwen |
| Commando-documentatie | Opnieuw samenvatten per walkthrough | Cross-link naar commando-referentie.md | Duplicatie maakt onderhoud onmogelijk; commando-referentie is al af |
| Architectuuruitleg | Opnieuw uitleggen in walkthrough | Cross-link naar command-flow.md | Phase 1 heeft dit al gedaan; herhaling vergroot bestand zonder waarde |
| Output-agnostisch principe | Per NSW-scenario opnieuw uitleggen | NSW-01 als inleidingspagina, andere scenario's linken ernaar | DRY principe; NSW-01 is de centrale uitleg |
| CLAUDE.md gate structuur | Custom format verzinnen | Copy-paste format uit de bestaande Rogier CLAUDE.md stijl | Consistentie met hoe gebruikers CLAUDE.md al kennen |

---

## Common Pitfalls

### Pitfall 1: Walkthrough te abstract — geen concrete outputs
**Wat er misgaat:** Auteur schrijft "GSD vraagt naar je project en maakt een roadmap" zonder te tonen wat de vragen zijn of hoe de roadmap eruit ziet.
**Waarom het gebeurt:** Schrijven over een tool die je kent leidt tot het overslaan van stappen die vanzelfsprekend lijken.
**Hoe te vermijden:** Elk commando krijgt een "verwachte output" blok. STATE.md en ROADMAP.md worden getoond als snapshot na sleutelmomenten.
**Waarschuwingsteken:** Als een walkthrough-sectie geen enkel code/terminal blok heeft, ontbreekt de concreetheid.

### Pitfall 2: Recept bevat uitleg
**Wat er misgaat:** Recept begint als een stappenlijst maar degenereert in uitleg over waarom stap 3 bestaat.
**Waarom het gebeurt:** Schrijver wil zeker zijn dat de lezer begrijpt wat ze doen.
**Hoe te vermijden:** Alle uitleg gaat naar de bijbehorende walkthrough. Het recept verwijst ernaar via "Zie ook". Recepten zijn maximaal 50 woorden exclusief de commandolijst.
**Waarschuwingsteken:** Als een recept-stap meer dan 10 woorden annotatie heeft.

### Pitfall 3: NSW walkthroughs die GSD-specifiek doen wat niet zo is
**Wat er misgaat:** NSW-02 (boek) beschrijft hoe "de gsd-executor een hoofdstuk schrijft" alsof GSD een boekeditor is.
**Waarom het gebeurt:** Overeager mapping van GSD-concepten naar het domein.
**Hoe te vermijden:** GSD's rol is structuur en kwaliteitscontrole. De inhoud (het boek schrijven) doet Claude op instructie van de gebruiker. Walkthroughs tonen de structuurlaag, niet de schrijflaag.
**Waarschuwingsteken:** Als een NSW-walkthrough beschrijft wat GSD schrijft in plaats van hoe GSD het proces organiseert.

### Pitfall 4: NSW-06 CLAUDE.md gates zijn instructies voor Claude, niet voor de gebruiker
**Wat er misgaat:** Gates worden geformuleerd als "jij moet data-integriteit checken" — aangesproken aan de gebruiker.
**Waarom het gebeurt:** Verwarring over wie de gates uitvoert.
**Hoe te vermijden:** CLAUDE.md gates zijn instructies aan Claude (de agent). Formuleer als "STOP als..." of "VERIFIEER elke...". De gebruiker hoeft niets te doen; Claude doet het automatisch.
**Waarschuwingsteken:** Als een CLAUDE.md gate "jij" gebruikt als subject.

### Pitfall 5: Recepten zonder cross-links naar walkthroughs
**Wat er misgaat:** Lezer volgt recept, loopt vast op stap 4, heeft geen context en weet niet waar te kijken.
**Waarom het gebeurt:** Recept is zelfstandig geschreven zonder nagedacht te hebben over de lezer die vastloopt.
**Hoe te vermijden:** Elk recept eindigt met een "Zie ook" sectie die naar de bijbehorende walkthrough linkt.

### Pitfall 6: Walkthrough neemt Phase 3 features aan
**Wat er misgaat:** SW-01 walkthrough beschrijft "waves" of "auto-advance" als standaard GSD-features zonder dat Phase 3 die documenteert.
**Waarom het gebeurt:** Walkthroughs worden geschreven met kennis van het volledige GSD framework.
**Hoe te vermijden:** Walkthroughs in Phase 2 beschrijven de basisflow. Waves en auto-advance worden aangestipt als "geavanceerde opties — zie later" maar niet uitgewerkt.

---

## Code Examples

Geverifieerde patronen direct uit GSD-broncode en bestaand naslagwerk:

### SW-01: GSD lifecycle — de volledige commandovolgorde
```bash
# Bron: GSD-HANDLEIDING.md regels 224-234 (geverifieerd)
/gsd:new-project                    # beschrijf je idee, GSD maakt roadmap
/gsd:plan-phase 1                   # plan de eerste fase
/gsd:execute-phase 1                # bouw het
/gsd:verify-work 1                  # test het
/gsd:progress                       # volgende fase?
# ... herhaal voor elke fase ...
/gsd:audit-milestone                # alles af?
/gsd:complete-milestone             # afsluiten, v1.0 tag
```

### SW-02: Brownfield startpunt
```bash
# Bron: GSD-HANDLEIDING.md regels 236-240 (geverifieerd)
/gsd:map-codebase                   # begrijp de bestaande code
/gsd:new-milestone                  # v2.0 milestone starten
/gsd:plan-phase 1                   # plan eerste feature
```

### SW-03: Debug stroom
```bash
# Bron: GSD-HANDLEIDING.md regels 244-248 (geverifieerd) + diagnose-issues.md
/gsd:verify-work 3                  # UAT: wat is kapot?
# GSD toont gaps → automatisch:
/gsd:diagnose-issues                # spawnt parallel debug-agents per gap
/gsd:plan-phase 3 --gaps            # plan fixes op basis van diagnose
/gsd:execute-phase 3 --gaps-only    # alleen de fixes uitvoeren
```

### SW-05: Quick tasks alle varianten
```bash
# Bron: quick.md workflow volledig gelezen (geverifieerd)
/gsd:quick "voeg date formatter utility toe"           # direct uitvoeren
/gsd:quick --discuss "voeg date formatter utility toe" # met korte discussie eerst
/gsd:quick --full "voeg date formatter utility toe"    # met plan-check + verificatie
/gsd:quick --discuss --full "..."                      # alles gecombineerd
```

### NSW-06: CLAUDE.md gate template (copy-paste klaar)
```markdown
## Wetenschappelijke Kwaliteitsregels

### Gate 1 — Data Integriteit
Voordat je conclusies trekt:
- STOP als ruwe data niet beschikbaar is als bestand (JSON/CSV) — vraag het op
- STOP als resultaten niet reproduceerbaar zijn — documenteer de generatiemethode
- VERMELD altijd n en beperkingen bij kwantitatieve claims

### Gate 2 — Referentie Verificatie
Bij elke claim met een bron:
- VERIFIEER elke referentie bestaat (via WebSearch) voordat je hem opneemt
- MARKEER onverifieerbare claims als [ONBEVESTIGD]
- Ghost references zijn verboden — bibliografie bevat ALLEEN bronnen uit de tekst

### Gate 3 — Conclusie Validatie
Voordat je conclusies schrijft:
- Welke data onderbouwt deze conclusie precies?
- Is dit correlatie of causaliteit? Benoem het expliciet.
- Een onafhankelijke agent reviewt conclusies — nooit self-review
```

### Tussenstand snapshot format (STATE.md)
```markdown
# Tussenstand na /gsd:execute-phase 1

STATE.md toont nu:
---
status: in_progress
stopped_at: Phase 1 complete — ready for Phase 2
progress:
  total_phases: 4
  completed_phases: 1
  percent: 25
---
```

### Output-agnostische mapping tabel
```markdown
| GSD concept | Software      | Boek              | Wetenschappelijk paper |
|-------------|---------------|-------------------|------------------------|
| Fase        | Feature set   | Hoofdstukcluster  | Onderzoeksfase         |
| Plan        | Module        | Sectie/hoofdstuk  | Subsectie              |
| Commit      | Git commit    | Draft versie      | Data snapshot          |
| Test        | Unit test     | Peer review       | Data-integriteitscheck |
| Deploy      | Release       | Publicatie        | Indiening/preprint     |
| Milestone   | v1.0 release  | Manuscript v1     | Paper v1               |
```

---

## State of the Art

| Oud patroon | Huidig patroon | Wanneer gewijzigd | Impact voor Phase 2 |
|-------------|---------------|-------------------|---------------------|
| Walkthroughs tonen alleen commando's | Walkthroughs tonen commando's + verwachte output + STATE.md snapshots | Phase 1 beslissing | Elke walkthrough heeft output-blokken |
| Recepten zijn korte versies van walkthroughs | Recepten zijn een bewust andere lens: procedureel zonder uitleg | CONTEXT.md beslissing | Recepten mogen walkthrough-inhoud niet dupliceren |
| NSW scenarios worden ad-hoc uitgelegd | NSW-01 als inleidingspagina + domein-specifieke walkthroughs die ernaar linken | CONTEXT.md beslissing | Schrijf NSW-01 als eerste NSW task |

**Deprecated/verouderd:**
- GSD-HANDLEIDING.md snelstart sectie: dit was de eerste versie van SW-01. Phase 2 bouwt hierop maar is substantieel dieper en breder.

---

## Open Questions

1. **Bestandsnamen in naslagwerk/**
   - Wat we weten: Phase 1 gebruikt `01-architectuur/` en `02-commandos/`
   - Wat onduidelijk is: Worden de nieuwe mappen `03-toepassingen-inleiding/`, `04-software/`, `05-niet-software/`, `recepten/`? Of andere naamgeving?
   - Aanbeveling: Gebruik `03-toepassingen-inleiding.md` (enkelvoudig bestand voor NSW-01 principe), `04-software/`, `05-niet-software/`, `recepten/` — consistent met Phase 1 nummering en wiki-voorbereiding voor Phase 4.

2. **STATE.md snapshot granulariteit**
   - Wat we weten: STATE.md has frontmatter met progress percentages en stopped_at
   - Wat onduidelijk is: Hoeveel STATE.md snapshots zijn illustratief per walkthrough zonder saai te worden?
   - Aanbeveling: Maximaal 2 snapshots per walkthrough — na de eerste execute-phase en na complete-milestone.

3. **Verwachte output blokken: exact of schematisch?**
   - Wat we weten: GSD banners zijn exact gedefinieerd in workflow-bestanden (bv. `━━━ GSD ► PROJECT INITIALIZED ✓`)
   - Wat onduidelijk is: De projectspecifieke output (projectnaam, aantal requirements) varieert per gebruiker
   - Aanbeveling: Toon exact de banner-structuur maar gebruik `[Projectnaam]` en `[N]` als placeholders voor variabele content.

---

## Validation Architecture

> `workflow.nyquist_validation` is `true` in `.planning/config.json` — sectie is van toepassing.

### Test Framework

| Property | Value |
|----------|-------|
| Framework | Geen geautomatiseerde tests — dit is een documentatieproject |
| Config file | n.v.t. |
| Quick run command | Handmatige review: "Zijn alle cross-links valid?" |
| Full suite command | Handmatige review: "Kan een nieuwe GSD-gebruiker SW-01 blindelings volgen?" |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|--------------|
| SW-01 | Lezer kan greenfield project van start tot complete-milestone uitvoeren | manual | — blind-follow test door reviewer | ❌ Wave 0 |
| SW-02 | Lezer kan brownfield walkthrough volgen en feature toevoegen | manual | — blind-follow test door reviewer | ❌ Wave 0 |
| SW-03 | Lezer begrijpt debug stroom met parallelle agents | manual | — review door GSD-kenner | ❌ Wave 0 |
| SW-04 | TDD patronen uitgelegd en correct | manual | — cross-check met validate-phase workflow | ❌ Wave 0 |
| SW-05 | Quick task varianten correct gedocumenteerd | manual | — cross-check met quick.md workflow | ❌ Wave 0 |
| NSW-01 | Output-agnostisch principe helder uitgelegd | manual | — mapping tabel aanwezig | ❌ Wave 0 |
| NSW-02 | Boek-walkthrough volgt GSD lifecycle correct | manual | — mapping tabel aanwezig en volledig | ❌ Wave 0 |
| NSW-06 | Drie harde gates aanwezig als CLAUDE.md blokken | manual | — copy-paste test: blokken in CLAUDE.md werken? | ❌ Wave 0 |
| REC-01 t/m REC-07 | Elk recept zelfstandig uitvoerbaar zonder andere secties | manual | — losstaande leestest per recept | ❌ Wave 0 |

**Sampling Rate:**
- Per task commit: Auteur verifieert dat elk commando in de walkthrough bestaat in commando-referentie.md
- Per wave merge: Alle cross-links werken (relatieve paden kloppen)
- Phase gate: Lezer kan SW-01 volledig uitvoeren zonder externe kennis

### Wave 0 Gaps

- [ ] Geen testframework — dit is intentioneel voor een documentatieproject
- [ ] Kwaliteitsgate per deliverable: "bevat elk commando een verwachte output blok?"
- [ ] Kwaliteitsgate NSW: "heeft elk NSW-scenario een mapping tabel?"
- [ ] Kwaliteitsgate REC: "is elk recept losstaand uitvoerbaar (geen verplichte afhankelijkheden van eerder gelezen secties)?"

---

## Sources

### Primary (HIGH confidence)
- GSD broncode: `/Users/pviminimac/.claude/get-shit-done/workflows/new-project.md` — volledige new-project workflow gelezen
- GSD broncode: `/Users/pviminimac/.claude/get-shit-done/workflows/execute-phase.md` — volledige execute-phase workflow gelezen
- GSD broncode: `/Users/pviminimac/.claude/get-shit-done/workflows/quick.md` — volledige quick workflow gelezen
- GSD broncode: `/Users/pviminimac/.claude/get-shit-done/workflows/diagnose-issues.md` — debug workflow gelezen
- GSD broncode: `/Users/pviminimac/.claude/get-shit-done/workflows/map-codebase.md` — brownfield workflow gelezen
- GSD broncode: `/Users/pviminimac/.claude/get-shit-done/GSD-HANDLEIDING.md` — bestaande handleiding volledig gelezen
- Phase 1 output: `naslagwerk/01-architectuur/command-flow.md` — volledige Phase 1 output gelezen
- Phase 1 output: `naslagwerk/02-commandos/commando-referentie.md` — format en conventies bestudeerd
- `.planning/phases/02-toepassingen-recepten/02-CONTEXT.md` — alle locked decisions gelezen
- `.planning/config.json` — nyquist_validation en project settings geverifieerd

### Secondary (MEDIUM confidence)
- Redactionele principes voor walkthrough-kwaliteit: gebaseerd op analyse van Phase 1 output kwaliteit + CONTEXT.md eisen (1500+ woorden, blind-follow kwaliteit)

### Tertiary (LOW confidence)
- Geen — alle claims zijn geverifieerd tegen broncode of Phase 1 output

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — Markdown + GSD broncode; geen externe bibliotheken nodig
- Architecture patterns: HIGH — Afleidbaar uit bestaande Phase 1 output en GSD workflow-bestanden
- Pitfalls: HIGH — Direct afgeleid uit locked decisions (1500+ woorden, geen uitleg in recepten, CLAUDE.md gates als instructies aan Claude)

**Research date:** 2026-03-16
**Valid until:** Onbeperkt (geen externe afhankelijkheden; geldig zolang GSD-broncode ongewijzigd blijft)
