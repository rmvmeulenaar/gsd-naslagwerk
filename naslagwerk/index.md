# GSD Meesterschap — Compleet Naslagwerk

**Versie:** v1.0 | **Datum:** 2026-03-16 | **GSD versie:** 1.22.4

Dit naslagwerk documenteert het volledige GSD (Get Shit Done) framework voor Claude Code. Geen beginnersgids — een technisch correct, broncode-geverifieerd referentiedocument voor gevorderde gebruikers die het maximale uit het systeem willen halen. Bevat architectuur, alle commando's, geavanceerde patronen, concrete walkthroughs en stap-voor-stap recepten.

---

## Waar begin je?

| Ik wil... | Start hier |
|-----------|-----------|
| **Begrijpen hoe GSD werkt** | [Architectuur](#architectuur) — begin bij [Command Flow](01-architectuur/command-flow.md) |
| **Iets specifieks opzoeken** | [Commando-referentie](#commando-referentie) — alle 33 commando's met deep dives |
| **Een concreet project starten** | [Software Walkthroughs](#software-toepassingen) of [Recepten](#recepten) |

---

## Architectuur

De interne werking van GSD: hoe commando's worden uitgevoerd, hoe state wordt bijgehouden, en hoe het config-systeem alles aanstuurt.

| Bestand | Beschrijving |
|---------|-------------|
| [Volledige Command Flow](01-architectuur/command-flow.md) | Wat er precies gebeurt als je een GSD-commando uitvoert — van invoer tot output |
| [gsd-tools.cjs Anatomie](01-architectuur/gsd-tools-anatomie.md) | De centrale tooling library die alle GSD-workflows aandrijft |
| [Config Systeem](01-architectuur/config-systeem.md) | Hoe `config-set` werkt: van string naar waarde in je projectconfiguratie |
| [State Management](01-architectuur/state-management.md) | Hoe GSD bijhoudt waar je bent in je project — en hoe het herstelt na een crash |
| [Model Selectie](01-architectuur/model-selectie.md) | Welk model welke agent krijgt, en hoe de twee-traps lookup werkt |
| [File Protocol](01-architectuur/file-protocol.md) | Hoe grote payloads via `@file:` worden doorgegeven zonder buffer overflow |
| [Context Rot](01-architectuur/context-rot.md) | Waarom `/clear` werkt zonder dataverlies — GSD's antwoord op vol context |
| [Git Integratie](01-architectuur/git-integratie.md) | Hoe GSD's commit-wrapper omgaat met `.gitignore`, staging en atomische commits |
| [Phase Nummering](01-architectuur/phase-numbering.md) | Drie formaten voor fasenummering en wat `insert-phase` doet met de volgorde |
| [Hooks Systeem](01-architectuur/hooks.md) | Wat GSD wel en niet kan met automatische triggers — eerlijk antwoord over beperkingen |

## Commando-referentie

Alle GSD-commando's: van overzicht per categorie tot volledige referentie met interne werking.

| Bestand | Beschrijving |
|---------|-------------|
| [Overzicht en Categorieen](02-commandos/overzicht-en-categorieen.md) | Alle ~33 commando's in levenscyclus-volgorde, gegroepeerd in 9 categorieen |
| [Volledige Referentie](02-commandos/commando-referentie.md) | Per commando een referentiekaart (max 15 regels) en een deep dive met interne werking |

## Geavanceerde Patronen

Patronen voor gevorderd gebruik: optimalisatie, troubleshooting, automatisering en integratie.

| Bestand | Beschrijving |
|---------|-------------|
| [Waves Systeem](03-patronen/waves-systeem.md) | Hoe GSD parallelle en sequentiele plannen organiseert binnen een fase |
| [Auto-Advance Chains](03-patronen/auto-advance-chains.md) | Automatisch doorschakelen tussen plannen zonder handmatige tussenkomst |
| [CLAUDE.md als Stuurinstrument](03-patronen/claude-md-als-stuurinstrument.md) | CLAUDE.md-regels als automatische kwaliteitsgates die Claude afdwingen |
| [Model Selectie Optimalisatie](03-patronen/model-selectie-optimalisatie.md) | Wanneer je van profiel wisselt en hoe dat je resultaten en kosten beinvloedt |
| [Token Management](03-patronen/token-management.md) | Quota bewaken, profiel-switches plannen, en kosten beheersen over een heel project |
| [Vastgelopen Fase Recovery](03-patronen/vastgelopen-fase-recovery.md) | Systematische aanpak als een fase niet door verificatie komt |
| [Hooks Patronen](03-patronen/hooks-patronen.md) | Praktische patronen voor de drie hook-mechanismen die GSD biedt |
| [MCP Server Combinaties](03-patronen/mcp-integratie.md) | Externe tools integreren via MCP servers in je GSD-workflow |

## Software Toepassingen

Volledige walkthroughs voor softwareontwikkeling met GSD — van eerste project tot debugging.

| Bestand | Beschrijving |
|---------|-------------|
| [Greenfield Walkthrough](04-software/greenfield-walkthrough.md) | Een webapp bouwen vanaf nul: initialisatie, planning, executie en verificatie |
| [Brownfield Walkthrough](04-software/brownfield-walkthrough.md) | Een bestaand project overnemen en systematisch doorontwikkelen met GSD |
| [Debug Scenario](04-software/debug-scenario.md) | Wat te doen als verificatie gaps toont — systematisch debuggen binnen GSD |
| [TDD Patronen](04-software/tdd-patronen.md) | Test-Driven Development integreren in de GSD-workflow |
| [Quick Tasks](04-software/quick-tasks.md) | Kleine taken die te klein zijn voor een hele fase — atomisch en netjes afhandelen |

## Niet-Software Toepassingen

GSD is niet alleen voor code. Deze walkthroughs tonen hoe je het framework inzet voor elk domein waar structuur en kwaliteitscontrole waarde toevoegen.

| Bestand | Beschrijving |
|---------|-------------|
| [Het Output-Agnostisch Principe](05-niet-software/output-agnostisch-principe.md) | De mapping tabel die GSD-begrippen vertaalt naar elk domein — basis voor alle NSW-walkthroughs |
| [Boek Schrijven](05-niet-software/boek-schrijven.md) | Van manuscript tot afgerond boek via GSD-structuur — concreet uitgewerkt scenario |
| [Contentstrategie](05-niet-software/contentstrategie.md) | Een volledige contentstrategie opzetten en uitvoeren via GSD |
| [Businessplan](05-niet-software/businessplan.md) | Een businessplan schrijven met GSD: marktanalyse, financiele modellen, iteratieve review |
| [Juridische Documentatie](05-niet-software/juridische-documentatie.md) | Juridische documenten structureren en bewaken via GSD-kwaliteitsgates |
| [Wetenschappelijk Onderzoek](05-niet-software/wetenschappelijk-onderzoek.md) | Onderzoek uitvoeren met CLAUDE.md-gates als automatische wetenschappelijke kwaliteitscontrole |
| [Creatief-Strategisch Domein](05-niet-software/creatief-strategisch.md) | GSD toepassen op elk creatief of strategisch domein — het universele patroon |

## Recepten

Beknopte stap-voor-stap procedures. Geen uitleg — alleen de stappen. Voor achtergrond verwijzen recepten naar hun bijbehorende walkthrough.

| Bestand | Beschrijving |
|---------|-------------|
| [Eerste Project Opzetten](recepten/eerste-project.md) | Van lege directory tot werkend GSD-project in 10 stappen |
| [Codebase Overnemen](recepten/codebase-overnemen.md) | Bestaande code analyseren en onder GSD-beheer brengen |
| [Vastgelopen Fase](recepten/vastgelopen-fase.md) | Diagnose en herstel als een fase niet door verificatie komt |
| [Scope Change](recepten/scope-change.md) | Midden in een project de scope aanpassen zonder chaos |
| [Model Profiel Optimaliseren](recepten/model-profiel-optimaliseren.md) | De balans tussen kwaliteit, snelheid en kosten aanpassen voor jouw project |
| [Boek Schrijven](recepten/boek-schrijven.md) | Van projectstart tot manuscript via GSD — alle stappen |
| [Wetenschappelijk Paper](recepten/wetenschappelijk-paper.md) | Een paper schrijven met automatische kwaliteitsgates in CLAUDE.md |

---

*39 bestanden | 6 secties | v1.0*
