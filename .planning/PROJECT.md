# GSD Meesterschap — Compleet Naslagwerk

## What This Is

Een diepgaand, publiceerbaar naslagwerk over het GSD (Get Shit Done) framework voor Claude Code. Geen beginnersgids — een referentiedocument voor gevorderde gebruikers die de basis kennen en het maximale uit het systeem willen halen. Bedient drie doelgroepen: de auteur zelf, het team (Romy/Moumen), en de bredere GSD-community.

## Core Value

Technisch correcte, broncode-geverifieerde documentatie die elke GSD-gebruiker in staat stelt het framework volledig te benutten — voor software én voor alles daarbuiten.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Vijf hoofdstukken: Architectuur, Commando-arsenaal, Geavanceerde patronen, Software toepassingen, Niet-software toepassingen
- [ ] Twee outputformats: wiki-stijl (losse bestanden, cross-links) en doorlopend boek
- [ ] Twee talen: Nederlands als basis, Engelse vertaling
- [ ] Code snippets uit GSD-broncode als illustratie bij concepten
- [ ] Concrete recepten (stap-voor-stap workflows) bij elk hoofdstuk
- [ ] Changelog-sectie: wat recent veranderd is en waar GSD naartoe gaat
- [ ] Technisch geverifieerd tegen werkelijke GSD-broncode
- [ ] Publiceerbare kwaliteit — geschikt voor externe distributie
- [ ] PDF-versie van het doorlopende boek

### Out of Scope

- Beginnersgids / "Getting Started" tutorial — de lezer kent GSD al
- GSD-broncode wijzigen of verbeteren — we documenteren, niet refactoren
- Video- of interactieve content — alleen tekst en code
- Vergelijking met andere frameworks — GSD staat centraal

## Context

Het GSD framework is een skill-gebaseerd projectmanagement systeem voor Claude Code, ontwikkeld door derden. Het leeft in `~/.claude/get-shit-done/` met workflows, templates, references, agents en een centrale tooling library (`gsd-tools.cjs`). Het framework ondersteunt drie executie-varianten per commando: standaard, `-team` (parallel agents), en `-review-teamagents`/`-review-codexcli` (met onafhankelijke review).

De broncode is beschikbaar en wordt geanalyseerd door drie parallelle research agents die nu draaien.

Doelgroepen:
1. **Rogier zelf** — persoonlijk naslagwerk voor dagelijks gebruik
2. **Team (Romy/Moumen)** — zodat zij zelfstandig GSD-projecten kunnen opzetten en uitvoeren
3. **GSD-community** — externe gebruikers die het framework dieper willen begrijpen

## Constraints

- **Bron**: Alles gebaseerd op werkelijke GSD-broncode — geen aannames of verzonnen functionaliteit
- **Verificatie**: Elk commando en elke architectuurbeschrijving geverifieerd tegen de code
- **Structuur**: Wiki-stijl voor opzoekbaarheid, doorlopend boek voor overdracht — twee onafhankelijke formats
- **Taal**: Nederlands eerst, Engels als vertaling in een aparte fase

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Wiki + boek als twee onafhankelijke formats | Wiki voor snel opzoeken, boek voor lezen en overdragen | — Pending |
| Nederlands als basistaal, Engels als vertaling | Werktaal is NL, community is internationaal | — Pending |
| Code snippets (niet volledig technisch) | Balans tussen begrijpelijkheid en diepte | — Pending |
| Recepten bij elk hoofdstuk | Praktische toepasbaarheid naast referentie | — Pending |
| Publiceerbare kwaliteit als standaard | Bedient alle drie doelgroepen tegelijk | — Pending |

---
*Last updated: 2026-03-16 after initialization*
