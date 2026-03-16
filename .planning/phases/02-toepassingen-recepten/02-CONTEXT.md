# Phase 2: Toepassingen & Recepten - Context

**Gathered:** 2026-03-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Software en niet-software walkthroughs, plus losstaande recepten. Levert drie wiki-secties op: `04-software/`, `05-niet-software/`, en `recepten/`. Samen dekken ze 19 requirements (SW-01..05, NSW-01..07, REC-01..07). Na deze fase kan de lezer GSD toepassen op elk scenario — van greenfield codebase tot boek schrijven — via volledige walkthroughs en procedurele recepten.

Niet in scope: geavanceerde patronen (waves, auto-advance, token management) — Phase 3. Distributie (wiki-format, boek, PDF, Engels) — Phase 4.

</domain>

<decisions>
## Implementation Decisions

### Walkthrough diepte
- **Volledige walkthroughs**: elk scenario wordt van begin tot eind uitgewerkt, van "ik start een nieuw GSD-project" tot het eindresultaat
- 1500+ woorden per scenario — genoeg om blind te kunnen volgen zonder na te denken
- Exacte commando's met verwachte outputs en tussenresultaten
- Waar relevant: schermvoorbeelden van STATE.md, ROADMAP.md, PLAN.md in tussenstadia
- Elk scenario toont de volledige levenscyclus: new-project → plan-phase → execute-phase → verify-work → complete-milestone

### Verhouding walkthroughs en recepten
- **Bewuste overlap met andere lens**: walkthroughs en recepten behandelen dezelfde scenario's maar met verschillende doelen
- **Walkthroughs** (in 04-software/ en 05-niet-software/): verhalend, educatief, uitleg bij elke stap — voor begrip
- **Recepten** (in recepten/): puur procedureel, stappenlijst zonder uitleg — voor als je het al weet en snel wilt handelen
- Recepten zijn losstaand uitvoerbaar — geen afhankelijkheid van eerder gelezen secties
- Cross-links: recept verwijst naar walkthrough voor achtergrond, walkthrough verwijst naar recept voor snelle referentie

### Wetenschappelijk onderzoek gates (NSW-06)
- **Als CLAUDE.md regels**: de drie harde gates (data-integriteit, referentie-verificatie, conclusie-validatie) worden gedocumenteerd als concrete CLAUDE.md instructies
- Toon exact welke regels je in CLAUDE.md zet en waarom ze werken
- Demonstreer hoe Claude deze gates automatisch afdwingt zonder dat de gebruiker eraan hoeft te denken
- Dit is het meest unieke deel van het naslagwerk — niemand anders heeft dit gedocumenteerd
- Voorbeeld CLAUDE.md blokken zijn copy-paste klaar

### Claude's Discretion
- Welke tussenresultaten (STATE.md, PLAN.md) het meest illustratief zijn per walkthrough
- Exacte volgorde van niet-software scenario's
- Hoe gedetailleerd de "verwachte output" blokken zijn per stap
- Welke recepten 1:1 mappen op walkthroughs en welke uniek zijn

</decisions>

<specifics>
## Specific Ideas

- SW-01 (greenfield) is het ankerscenario — het meest complete, alle andere verwijzen ernaar
- NSW-02 (boek schrijven) is het ankerscenario voor niet-software — toont de output-agnostische mapping het duidelijkst (code → proza, tests → peer review, deploy → publicatie)
- NSW-06 (wetenschappelijk) moet de drie gates als CLAUDE.md regels bevatten — dit is het differentiatormerk van het naslagwerk
- REC-01 (eerste project) en REC-04 (boek via GSD) zijn de procedurele tegenhangers van SW-01 en NSW-02
- De bestaande GSD-HANDLEIDING.md bevat al een "Snelstart: Je eerste project" en "De Levenscyclus van een Project" die als basis kunnen dienen voor SW-01
- Niet-software scenario's moeten de mapping code→proza expliciet maken: wat is de "test" bij een boek? Wat is "deploy" bij een paper?

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- **GSD-HANDLEIDING.md**: Snelstart sectie (regels 16-49) en levenscyclus diagram — basis voor SW-01 walkthrough
- **naslagwerk/01-architectuur/command-flow.md**: De 7-stappen flow — walkthroughs kunnen hier naar cross-linken
- **naslagwerk/02-commandos/commando-referentie.md**: 33 commando's met referentiekaarten — recepten verwijzen naar individuele commando's
- **naslagwerk/02-commandos/overzicht-en-categorieen.md**: Decision trees — walkthroughs kunnen deze gebruiken als navigatiehulp

### Established Patterns
- **Use-case driven** opbouw uit Phase 1 — walkthroughs zijn per definitie use-case driven
- **Twee-lagen format** — niet direct toepasbaar, maar het principe (scanbaar + diep) vertaalt naar walkthrough + recept
- **Cross-references via Zie ook blokken** — consistent doortrekken naar Phase 2 bestanden

### Integration Points
- Walkthroughs linken naar command-flow.md voor de architectuuruitleg
- Recepten linken naar commando-referentie.md voor individuele commando-documentatie
- NSW-06 CLAUDE.md regels linken naar hooks.md voor hoe Claude Code automatisering werkt

</code_context>

<deferred>
## Deferred Ideas

- Geavanceerde patronen (waves, auto-advance, token management, MCP) — Phase 3
- Wiki cross-link validatie en index — Phase 4
- Boekformat generatie — Phase 4
- PDF en Engelse vertaling — Phase 4

</deferred>

---

*Phase: 02-toepassingen-recepten*
*Context gathered: 2026-03-16*
