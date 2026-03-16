# GSD Meesterschap — Compleet Naslagwerk

## What This Is

Een diepgaand, publiceerbaar naslagwerk over het GSD (Get Shit Done) framework voor Claude Code. 39 wiki-bestanden met 193 cross-links, een doorlopend boek van 8.678 regels, en 7 stap-voor-stap recepten. Broncode-geverifieerd tegen gsd-tools.cjs v1.22.4.

## Core Value

Technisch correcte, broncode-geverifieerde documentatie die elke GSD-gebruiker in staat stelt het framework volledig te benutten — voor software én voor alles daarbuiten.

## Current State

**Shipped:** v1.0 (2026-03-16)
**Stats:** 41 markdown bestanden, 25.859 regels, 69 commits
**Requirements:** 41/42 satisfied (DIST-04 Engelse vertaling deferred naar v2)

Het naslagwerk is compleet en publiceerbaar in twee formats:
- **Wiki:** `naslagwerk/index.md` → 39 bestanden met werkende cross-links
- **Boek:** `naslagwerk/GSD-Naslagwerk-v1.0.md` → lineair leesbaar

## Requirements

### Validated

- ✓ Vijf hoofdstukken: Architectuur, Commando-arsenaal, Geavanceerde patronen, Software toepassingen, Niet-software toepassingen — v1.0
- ✓ Twee outputformats: wiki-stijl en doorlopend boek — v1.0
- ✓ Code snippets uit GSD-broncode als illustratie bij concepten — v1.0
- ✓ Concrete recepten (stap-voor-stap workflows) bij elk hoofdstuk — v1.0
- ✓ Changelog-sectie: wat recent veranderd is en waar GSD naartoe gaat — v1.0
- ✓ Technisch geverifieerd tegen werkelijke GSD-broncode — v1.0
- ✓ Publiceerbare kwaliteit — geschikt voor externe distributie — v1.0
- ✓ PDF-versie instructies opgenomen (3 opties) — v1.0

### Active

- [ ] Engelse vertaling van het complete naslagwerk (deferred uit v1.0)
- [ ] Interactieve voorbeelden of playground concepten
- [ ] Community bijdrage richtlijnen
- [ ] GSD plugin/skill development handleiding
- [ ] Performance benchmarks (tokens/kosten per workflow)

### Out of Scope

- Beginnersgids / "Getting Started" tutorial — de lezer kent GSD al
- GSD-broncode wijzigen of verbeteren — we documenteren, niet refactoren
- Video- of interactieve content — alleen tekst en code
- Vergelijking met andere frameworks — GSD staat centraal

## Context

Shipped v1.0 met 25.859 regels Nederlands markdown.
Tech stack: Pure markdown, geen build tooling.
GSD framework versie: v1.22.4 (gsd-tools.cjs).
Drie doelgroepen: Rogier, team (Romy/Moumen), GSD-community.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Wiki + boek als twee onafhankelijke formats | Wiki voor snel opzoeken, boek voor lezen en overdragen | ✓ Good — beide formats geleverd |
| Nederlands als basistaal, Engels als vertaling | Werktaal is NL, community is internationaal | ⚠️ Revisit — EN vertaling deferred, te groot voor single session |
| Code snippets met annotaties (niet volledige code) | Balans tussen begrijpelijkheid en diepte | ✓ Good — 12x3 matrix, comparePhaseNum, resolveModelInternal etc. |
| Recepten als losstaande procedurele instructies | Praktische toepasbaarheid zonder context-afhankelijkheid | ✓ Good — 7 recepten, elk <200 woorden |
| Output-agnostisch principe als NSW-01 anker | Voorkomt duplicatie van GSD→domein mapping in elke walkthrough | ✓ Good — alle NSW-walkthroughs verwijzen ernaar |
| CLAUDE.md gates als kwaliteitsmechanisme | Formalisatie van domein-specifieke kwaliteitscontroles | ✓ Good — wetenschappelijk, juridisch, businessplan |
| DIST-04 EN vertaling deferred naar v2 | 8.678 regels te groot voor single agent session | — Pending v2 |

## Constraints

- **Bron**: Alles gebaseerd op werkelijke GSD-broncode — geen aannames
- **Verificatie**: Elk commando en elke architectuurbeschrijving geverifieerd tegen de code
- **Structuur**: Wiki voor opzoekbaarheid, boek voor overdracht
- **Taal**: Nederlands als basis, Engels als toekomstige vertaling

---
*Last updated: 2026-03-16 after v1.0 milestone*
