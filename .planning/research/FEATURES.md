# Research: Features & Capabilities

## Hoofdstuk 1: Architectuur (Table Stakes)
- Hoe commando's → workflows → agents → tools samenwerken
- gsd-tools.cjs als centrale CLI met 50+ commando's
- init commands als compound bootstrapping (context laden voor workflows)
- State management via STATE.md + YAML frontmatter sync
- Config systeem: .planning/config.json met dot-notation set/get
- Model profile resolution: quality/balanced/budget per agent type
- Git integratie: commit wrapper, gitignore check, branch strategie
- @file: protocol voor grote payloads
- Context rot: waarom /clear + frisse context windows werken

## Hoofdstuk 2: Commando-arsenaal (Table Stakes)
- 30+ workflows in workflows/ directory
- Elke workflow is een .md met proces-stappen die de orchestrator volgt
- init commands voor elke workflow (laden van context)
- Drie varianten per commando: base, -team, -review-teamagents, -review-codexcli
- Categorieën: projectstart, fase voorbereiding, plannen/uitvoeren, testen/debuggen, roadmap beheer, milestone, sessie management, configuratie

## Hoofdstuk 3: Geavanceerde Patronen (Differentiator)
- Model selectie optimalisatie (opus vs sonnet vs haiku per fase)
- Parallel vs sequentieel: waves systeem, plan indexing
- CLAUDE.md en REVIEW.md als stuurinstrument
- MCP server combinaties
- Vastgelopen fase: fallback patronen
- Token management: model profiles, haiku voor mechanische taken
- Phase numbering: integer, letter suffix (12A), decimal (12.1)
- Nyquist validatie concept
- Auto-advance chains (--auto mode)

## Hoofdstuk 4: Software Toepassingen (Differentiator)
- Greenfield: new-project → plan → execute → verify cyclus
- Brownfield: map-codebase → new-milestone flow
- Debug sessies: /gsd:debug met parallelle agents
- TDD patterns: validate-phase voor test-architectuur
- Quick tasks: /gsd:quick voor <30 min werk

## Hoofdstuk 5: Niet-Software Toepassingen (Differentiator)
- GSD is output-agnostisch: code → proza, tests → peer review, deploy → publicatie
- Boek schrijven via milestones/fasen
- Contentstrategie via redactionele kalender
- Juridische documentatie
- Research papers

## Anti-Features (Niet Bouwen)
- Beginnersgids / Getting Started
- GSD broncode wijzigingen
- Video/interactieve content
- Framework vergelijkingen

## Feature Dependencies
- Hoofdstuk 1 (architectuur) is fundament voor alles
- Hoofdstuk 2 (commando's) bouwt op architectuur
- Hoofdstuk 3 (patronen) vereist begrip van 1 + 2
- Hoofdstuk 4 + 5 zijn onafhankelijk van elkaar, beide vereisen 1-3

## Confidence: 90% — gebaseerd op broncode + GSD-HANDLEIDING.md
