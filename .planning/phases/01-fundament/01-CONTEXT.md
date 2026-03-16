# Phase 1: Fundament - Context

**Gathered:** 2026-03-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Architectuur en commando-referentie — het technische skelet van het naslagwerk. Levert twee wiki-secties op (`01-architectuur/` en `02-commandos/`) die samen 15 requirements dekken (ARCH-01..10, CMD-01..05). Na deze fase kan de lezer de volledige GSD command flow uitleggen en elk commando opzoeken met interne werking.

Niet in scope: toepassingen, recepten, geavanceerde patronen, distributie — die komen in Phase 2-4.

</domain>

<decisions>
## Implementation Decisions

### Code snippet strategie
- **Geannoteerde excerpts**: sleutelregels (3-15 regels) uit de werkelijke broncode met inline `// ← uitleg` annotaties
- Niet te kort (dan snap je de werking niet), niet hele functies (dan verdrinkt de lezer)
- Elke snippet bevat bestandsnaam + regelnummers als referentie: `// core.cjs:42-58`
- Pseudocode alleen als de werkelijke code te complex is voor inline uitleg
- Bij architectuurconcepten: minstens één snippet per subsysteem die het mechanisme illustreert

### Commando-documentatie format
- **Twee lagen per commando**:
  1. **Referentiekaart** (scanbaar): vast format met Wanneer / Waarom / Wat het doet / Varianten / Voorbeeld — maximaal 15 regels
  2. **Deep dive** (verdieping): uitgebreid blok met interne werking, code snippets, edge cases, en hoe het samenhangt met andere commando's
- Referentiekaart staat altijd bovenaan, deep dive eronder
- Lezer die snel wil opzoeken leest alleen de kaart; lezer die wil begrijpen leest door

### Architectuur-secties opbouw
- **Use-case driven**: elk subsysteem begint met een concreet scenario ("Wat gebeurt er als je `/gsd:plan-phase 1` typt?") en ontravel van daaruit
- Van concreet naar abstract, niet andersom
- Na het scenario: systematische uitleg van het subsysteem met code snippets
- Cross-references naar andere subsystemen waar de flow overlapt (bijv. state management linkt naar config systeem)
- De command flow sectie (ARCH-01) fungeert als de "rode draad" waar alle andere secties op inhaken

### Claude's Discretion
- Exacte keuze welke code snippets per concept het meest illustratief zijn
- Hoe cross-links tussen wiki-pagina's gestructureerd worden (inline links vs "Zie ook" blokken)
- Volgorde van commando-categorieën binnen de commandosectie
- Keuze van scenario's per architectuursectie (welk commando als voorbeeld)

</decisions>

<specifics>
## Specific Ideas

- De bestaande GSD-HANDLEIDING.md (318 regels) dient als referentie voor toon en structuur — maar het naslagwerk gaat veel dieper
- MODEL_PROFILES tabel uit core.cjs is een ideaal voorbeeld voor een geannoteerd excerpt: compact, informatierijk, direct bruikbaar
- De `comparePhaseNum()` functie illustreert het phase numbering systeem perfect — integer, decimal, letter suffix sortering in één functie
- `buildStateFrontmatter()` en `writeStateMd()` zijn de kern van state management — altijd samen tonen
- init commands (cmdInitExecutePhase, cmdInitPlanPhase) zijn de beste instappunten voor use-case driven architectuuruitleg

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- **GSD-HANDLEIDING.md**: Bestaande handleiding met command lifecycle diagram en alle commando's — baseline voor structuur
- **gsd-tools.cjs header comments**: Volledige command listing met korte beschrijvingen — basis voor CMD-01/CMD-05
- **core.cjs MODEL_PROFILES**: Complete 12-agent × 3-profiel matrix — directe bron voor ARCH-05

### Established Patterns
- **gsd-tools.cjs router pattern**: switch/case op command → handler functie. Dit is de command flow die ARCH-01 moet uitleggen
- **init compound commands**: laden alle context voor een workflow — perfecte use-case voor architectuuruitleg
- **output() met @file: protocol**: >50KB payloads naar temp file — illustreert context management (ARCH-07)
- **State machine in state.cjs**: frontmatter sync, field extraction, progression — kern van ARCH-03

### Integration Points
- Alle broncode in `~/.claude/get-shit-done/bin/` — moet gelezen worden vanuit de working directory
- Workflows in `~/.claude/get-shit-done/workflows/` — bevatten de orchestrator-instructies die commando's aansturen
- Templates in `~/.claude/get-shit-done/templates/` — tonen de output-structuren

</code_context>

<deferred>
## Deferred Ideas

- Recepten (stap-voor-stap walkthroughs) — Phase 2
- Niet-software toepassingen en scenario's — Phase 2
- Geavanceerde patronen (waves, auto-advance, token management) — Phase 3
- Wiki cross-link validatie en boekformat generatie — Phase 4

</deferred>

---

*Phase: 01-fundament*
*Context gathered: 2026-03-16*
