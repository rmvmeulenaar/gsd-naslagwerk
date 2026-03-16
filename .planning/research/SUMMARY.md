# Research Summary

## Stack
GSD v1.22.4 is een Node.js/CommonJS systeem met 12 gespecialiseerde agents, 30+ workflows, en een centrale CLI (gsd-tools.cjs) met 50+ commando's. Draait binnen Claude Code, communiceert via JSON stdout. Drie model profielen (quality/balanced/budget) sturen welk AI model per agent ingezet wordt.

## Table Stakes voor het Naslagwerk
1. **Complete commando-referentie** — elk van de 30+ commando's gedocumenteerd met wanneer, waarom, en interne werking
2. **Architectuur uitleg** — hoe commando → workflow → agent → tool samenwerkt
3. **Drie varianten** — base, -team, -review-teamagents, -review-codexcli uitgelegd
4. **Model selectie matrix** — 12 agents × 3 profielen = volledige tabel
5. **Broncode snippets** — relevante code inline als illustratie

## Differentiators
1. **Recepten** — stap-voor-stap walkthroughs voor concrete scenario's
2. **Niet-software toepassingen** — GSD voor boeken, content, businessplannen
3. **Geavanceerde patronen** — waves, auto-advance, token management, context rot
4. **Twee formats** — wiki voor opzoeken, boek voor lezen/overdragen

## Watch Out For
- **Incorrecte broncode-referenties** → elke claim verifiëren tegen bron
- **Wiki/boek divergentie** → wiki als single source of truth
- **Te abstracte niet-software sectie** → volledig uitgewerkte scenario's nodig
- **Veroudering** → versienummer + "laatst geverifieerd" markering

## Recommended Build Order
1. Architectuur (fundament)
2. Commando-referentie (bouwvoort op architectuur)
3. Recepten (concrete toepassing)
4. Geavanceerde patronen (verdieping)
5. Software + niet-software toepassingen (parallel)
6. Engelse vertaling
7. PDF generatie
