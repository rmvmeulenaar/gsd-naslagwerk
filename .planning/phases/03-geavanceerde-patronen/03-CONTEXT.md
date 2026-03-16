# Phase 3: Geavanceerde Patronen - Context

**Gathered:** 2026-03-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Expertkennis over optimalisatie, waves, auto-advance, token management, MCP-integratie, hooks patronen en recovery. Levert wiki-sectie `03-patronen/` op die 8 requirements dekt (PAT-01..08). Na deze fase beheerst de gevorderde gebruiker alle geavanceerde GSD-patronen en heeft kopieerbare templates voor elk.

Niet in scope: basis architectuur en commando's (Phase 1), toepassingen en recepten (Phase 2), distributie (Phase 4).

</domain>

<decisions>
## Implementation Decisions

### Diepte-verdeling over patronen
- **Gewogen naar complexiteit**: zware patronen krijgen 1500+ woorden met uitgebreide code excerpts, lichtere patronen krijgen compacte behandeling (~600-800 woorden)
- **Zwaar** (meer diepte): PAT-01 model selectie matrix, PAT-02 waves systeem, PAT-05 recovery beslisboom, PAT-06 token management
- **Compact** (beknopter): PAT-04 MCP-integratie, PAT-07 auto-advance chains
- **Medium**: PAT-03 CLAUDE.md/REVIEW.md als stuurinstrument, PAT-08 hooks patronen
- Gelijke behandeling is kunstmatig — complexiteit dicteert de diepte

### Recovery en troubleshooting structuur (PAT-05)
- **Gecombineerd format**: beslisboom bovenaan als navigatie, scenario-uitwerkingen eronder voor begrip
- Beslisboom in tekstuele if-then-else markdown (geen afbeeldingen nodig)
- Scenario's na de beslisboom: "Je zit vast bij X → doe Y" met concrete commando's
- Dit is hoe een naslagwerk werkt — snel vinden via de boom, diep begrijpen via het scenario

### Maximaal kopieerbare templates
- **Elk patroon levert minimaal één kopieerbaar blok**: config.json snippet, CLAUDE.md regel, workflow override, of commando-reeks
- Templates zijn copy-paste klaar — geen aanpassing nodig behalve projectspecifieke waarden
- Dit is het verschil tussen een naslagwerk dat je leest en een naslagwerk dat je gebruikt
- Voorbeelden: MODEL_PROFILES override in config.json, CLAUDE.md review-regels, waves configuratie, recovery commando-reeks

### Claude's Discretion
- Exacte clustering van patronen over wiki-bestanden (1 bestand per patroon of logische groepen)
- Welke code excerpts uit core.cjs/gsd-tools.cjs het meest illustratief zijn per patroon
- Volgorde van scenario's in de recovery beslisboom
- Hoe diep MCP-integratie gaat (beschrijvend vs hands-on — hangt af van wat er te documenteren valt)

</decisions>

<specifics>
## Specific Ideas

- PAT-01+PAT-06 delen veel overlap (model selectie en token management) — clustering als aparte maar cross-linked pagina's
- PAT-02+PAT-07 zijn gerelateerd (waves en auto-advance) — waves is het mechanisme, auto-advance is de mode
- PAT-03 (CLAUDE.md als stuurinstrument) bouwt voort op NSW-06 gates uit Phase 2 — cross-link naar wetenschappelijk-onderzoek.md
- PAT-05 recovery moet linken naar recept vastgelopen-fase.md (REC-02) uit Phase 2 — het recept is procedureel, het patroon is analytisch
- PAT-08 hooks: eerlijk documenteren wat er is (Claude Code SessionStart hook, STATE.md frontmatter) — niet wat we verwachtten (zie todo)
- De 12 agents × 3 profielen matrix uit core.cjs MODEL_PROFILES is de kern van PAT-01 — volledig opnemen met annotaties

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- **core.cjs MODEL_PROFILES**: Complete 12-agent × 3-profiel matrix — directe bron voor PAT-01/PAT-06
- **core.cjs resolveModelInternal()**: Override mechanisme — toont hoe config.json model keuzes overschrijft
- **execute-phase.md workflow**: Wave discovery, dependency analyse, parallel spawning — bron voor PAT-02
- **plan-phase.md workflow**: --auto flag handling — bron voor PAT-07
- **GSD-HANDLEIDING.md**: Sectie over model profielen en configuratie — baseline

### Established Patterns
- **Geannoteerde code excerpts** met `// ← uitleg` (Phase 1 beslissing)
- **Use-case driven opbouw** — concreet scenario eerst, dan systematische uitleg (Phase 1)
- **CLAUDE.md regels als copy-paste blokken** — bewezen in NSW-06 (Phase 2)
- **Twee-lagen format** — referentiekaart + deep dive waar toepasbaar

### Integration Points
- naslagwerk/01-architectuur/model-selectie.md — Phase 1 legde de basis, Phase 3 gaat dieper op optimalisatie
- naslagwerk/01-architectuur/hooks.md — Phase 1 documenteerde het systeem, Phase 3 toont patronen
- naslagwerk/04-software/debug-scenario.md — linkt naar PAT-05 recovery
- naslagwerk/recepten/vastgelopen-fase.md — procedurele tegenhanger van PAT-05
- naslagwerk/recepten/model-profiel-optimaliseren.md — procedurele tegenhanger van PAT-01/PAT-06

</code_context>

<deferred>
## Deferred Ideas

- Wiki cross-link validatie en index generatie — Phase 4
- Doorlopend boekformat samenstelling — Phase 4
- PDF generatie en Engelse vertaling — Phase 4
- Changelog met versienummer — Phase 4

</deferred>

---

*Phase: 03-geavanceerde-patronen*
*Context gathered: 2026-03-16*
