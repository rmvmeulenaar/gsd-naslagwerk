# Phase 4: Distributie - Context

**Gathered:** 2026-03-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Distributie van het complete naslagwerk in meerdere formats. Levert op: wiki met index en gevalideerde cross-links, doorlopend boekformat (NL), doorlopend boekformat (EN), en changelog. Dekt 5 requirements (DIST-01..05). Na deze fase is het naslagwerk publiceerbaar in alle gevraagde formats.

Niet in scope: content-wijzigingen aan bestaande bestanden (die zijn af). Alleen assemblage, vertaling en metadata.

</domain>

<decisions>
## Implementation Decisions

### Boekformat structuur
- **Directory-volgorde met geïntegreerde recepten**: het boek volgt de wiki-directory structuur (01-architectuur → 02-commandos → 03-patronen → 04-software → 05-niet-software) maar recepten worden geïntegreerd NA hun bijbehorende walkthrough
- Greenfield walkthrough → eerste-project recept → brownfield walkthrough → codebase-overnemen recept, etc.
- Recepten die geen directe walkthrough-tegenhanger hebben (scope-change, model-profiel) komen als appendix achteraan
- Het boek krijgt een inhoudsopgave bovenaan en sectiescheidingen tussen de hoofdstukken

### Engelse vertaling scope
- **Alleen het boekformat wordt vertaald voor v1** — de wiki blijft Nederlands-only
- Eén goed vertaald doorlopend boek is meer waard dan 39 halfbakken vertaalde wiki-bestanden
- Vertaling door Claude met consistente termendictionary (GSD-specifieke termen, commando's blijven onvertaald)
- Het Engelse boek is een zelfstandig bestand, geen referentie naar de Nederlandse wiki

### PDF generatie
- **Geen tooling in het project** — lever het markdown boekformat en documenteer hoe de gebruiker zelf PDF genereert
- Boekformat is zo geschreven dat het direct renderbaar is via pandoc, mdbook, of een online markdown-to-PDF tool
- Een korte "PDF genereren" sectie in het boek zelf met drie opties (pandoc, VS Code extensie, online tool)
- Minder dependencies, minder onderhoud, zelfde resultaat

### Claude's Discretion
- Exacte volgorde van recepten-integratie in het boek (welk recept na welke walkthrough)
- Hoe sectiescheidingen eruitzien in het doorlopende boek
- Welke cross-links in de wiki-index als "primary" vs "see also" worden behandeld
- Hoe de termendictionary voor de Engelse vertaling eruitziet
- Changelog format en inhoud

</decisions>

<specifics>
## Specific Ideas

- De wiki-index (DIST-01) is deels al aanwezig — de 39 bestanden in `naslagwerk/` MET hun directory-structuur zijn de wiki. Wat ontbreekt is een `index.md` met navigatie en cross-link validatie
- Het boekformat (DIST-02) kan gegenereerd worden door de 39 bestanden in de juiste volgorde te concateneren met sectiescheidingen — geen handmatig herschrijven nodig
- Cross-link validatie: alle `[tekst](pad.md)` links in de wiki moeten verwijzen naar bestanden die bestaan
- De changelog (DIST-05) bevat: versienummer (v1.0), GSD versie (1.22.4), datum, verificatiestatus, en een "toekomstige richting" sectie
- Engelse vertaling: GSD-commando's (/gsd:plan-phase etc.) blijven onvertaald, technische termen (waves, agents, plans) worden niet vertaald, alleen de verhalende tekst

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- **39 markdown bestanden** in `naslagwerk/` — dit IS de wiki-content
- **Directory structuur** — al georganiseerd in logische secties (01-architectuur t/m recepten)
- **Cross-links** — bestanden bevatten al relatieve pad-links naar elkaar

### Established Patterns
- Geannoteerde code excerpts met `// ← uitleg`
- Twee-lagen format (referentie + deep dive)
- Use-case driven opbouw
- CLAUDE.md regels als copy-paste blokken
- Cross-links via "Zie ook" blokken

### Integration Points
- Alle 39 bestanden moeten ongewijzigd in de wiki blijven — het boekformat is een AFGELEIDE
- Cross-link validatie kan via grep op `](` patronen in alle .md bestanden
- Het boekformat hergebruikt de content letterlijk — geen herschrijving

</code_context>

<deferred>
## Deferred Ideas

- Video/interactieve content — out of scope
- Wiki als website (static site generator) — v2
- Automatische PDF build pipeline — v2
- Nederlandse wiki vertalen naar Engels — v2

</deferred>

---

*Phase: 04-distributie*
*Context gathered: 2026-03-16*
