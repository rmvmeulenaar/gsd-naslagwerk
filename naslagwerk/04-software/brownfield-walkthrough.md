# SW-02: Brownfield Walkthrough

> Walkthrough voor een bestaand project: van onbekende codebase tot nieuwe feature via GSD.
> Werkt met overgenomen code, legacy projecten, of eigen projecten die je opnieuw wilt structureren.
>
> Heb je nog geen code? Zie [greenfield-walkthrough.md](greenfield-walkthrough.md).
> Wil je snel de stappen zonder uitleg? Zie [../recepten/codebase-overnemen.md](../recepten/codebase-overnemen.md).

---

## Scenario

Je hebt een bestaand project — misschien eigen code van maanden geleden, misschien een codebase die je van iemand anders hebt overgenomen. Je wilt er features aan toevoegen, een refactoring doorvoeren, of systematisch doorontwikkelen. GSD is hiervoor ontworpen, maar de startpositie is anders dan bij een groen veld: je hebt al code die je moet begrijpen voordat je kunt plannen.

De brownfield-route voegt één stap toe aan het begin: `/gsd:map-codebase`. Die stap is cruciaal — zonder een codebase map plan je alsof je niets weet, en dan gaat de planning voorbij aan bestaande patronen en technische schuld.

---

## Wat je nodig hebt

- GSD actief in Claude Code (`~/.claude/get-shit-done/` bestaat)
- Een bestaande codebase als werkdirectory (git-repo aanwezig of aangemaakt)
- Niet: een leeg project — dat is de [greenfield route](greenfield-walkthrough.md)

---

## Stap 1: Codebase mappen

Typ in Claude Code:

```
/gsd:map-codebase
```

GSD spawnt vier parallelle mapper-agents, elk met een eigen focus:

- **Tech**: taal, runtime, frameworks, dependencies
- **Architectuur**: patronen, lagen, dataflow, entry points
- **Kwaliteit**: code-stijl, naamgeving, test-aanpak
- **Zorgen**: technische schuld, kwetsbaarheden, fragiele gebieden

Elke agent schrijft documenten rechtstreeks naar disk. De orchestrator ontvangt alleen bevestigingen (geen inhoud), om context-rot te vermijden.

**Verwachte output — mapping start:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MAPPING CODEBASE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Spawning 4 mapper agents in parallel...
  → Tech focus (STACK.md, INTEGRATIONS.md)
  → Architecture focus (ARCHITECTURE.md, STRUCTURE.md)
  → Quality focus (CONVENTIONS.md, TESTING.md)
  → Concerns focus (CONCERNS.md)
```

Na afloop verschijnen zeven bestanden in `.planning/codebase/`:

```
.planning/codebase/
├── STACK.md          — talen, frameworks, dependencies
├── ARCHITECTURE.md   — systeem-ontwerp, patronen
├── STRUCTURE.md      — mappenstructuur, naamgeving
├── CONVENTIONS.md    — code-stijl, patronen
├── TESTING.md        — test-framework, dekking
├── INTEGRATIONS.md   — externe services, API's
└── CONCERNS.md       — technische schuld, kwetsbare gebieden
```

**Verwachte output — mapping voltooid:**

```
Codebase mapping complete.

Created .planning/codebase/:
- STACK.md (47 lines) - Technologies and dependencies
- ARCHITECTURE.md (63 lines) - System design and patterns
- STRUCTURE.md (38 lines) - Directory layout and organization
- CONVENTIONS.md (52 lines) - Code style and patterns
- TESTING.md (29 lines) - Test structure and practices
- INTEGRATIONS.md (31 lines) - External services and APIs
- CONCERNS.md (44 lines) - Technical debt and issues

---

## ▶ Next Up

Initialize project — use codebase context for planning

`/gsd:new-project`

<sub>`/clear` first → fresh context window</sub>
```

**Tip:** Start een nieuwe chat (`/clear`) voordat je naar stap 2 gaat. De mapper-agents hebben hun context gebruikt. Een frisse context geeft de planner meer ruimte.

Zie [../02-commandos/commando-referentie.md#gsdmap-codebase](../02-commandos/commando-referentie.md#gsdmap-codebase) voor alle opties van dit commando.

---

## Stap 2: Project of milestone initialiseren

Afhankelijk van je situatie:

**Nieuw project op bestaande codebase** (eerste keer GSD op dit project):

```
/gsd:new-project
```

**Volgende milestone op een al lopend GSD-project** (bijv. v2.0 na een afgeronde v1.0):

```
/gsd:new-milestone
```

### Brownfield-detectie

Bij `/gsd:new-project` controleert GSD automatisch of er al code aanwezig is. Als er een codebase map gevonden wordt in `.planning/codebase/`, verwerkt GSD die automatisch in de planning. Als de map ontbreekt maar er wel code aanwezig is, vraagt GSD:

**Verwachte output — codebase gedetecteerd, map ontbreekt:**

```
Codebase detected. Would you like to map the codebase first?

  ◉ Map codebase first — Run /gsd:map-codebase to understand
    existing architecture (Recommended)
  ○ Skip mapping — Proceed with project initialization
```

Kies "Map codebase first" (aanbevolen). Na het mappen hervat je met `/gsd:new-project` en is de codebase context beschikbaar.

### Na initialisatie

De vragenronde en roadmap-aanmaak verlopen identiek aan een greenfield project. Het verschil zit in wat GSD meeneemt in de planning: de roadmapper leest `.planning/codebase/` en stelt de fase-indeling aan op de bestaande architectuur.

**Verwachte output — project geinitialiseerd (brownfield):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Projectnaam]**

| Artifact       | Locatie                     |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Config         | `.planning/config.json`     |
| Codebase map   | `.planning/codebase/`       |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**[N] phases** | **[X] requirements** | Ready to build ✓

───────────────────────────────────────────────────────────────

## ▶ Next Up

**Phase 1: [Naam]** — [doel van fase 1]

/gsd:discuss-phase 1 — gather context and clarify approach
```

Let op de `Codebase map` regel in de artefacten-tabel — die bevestigt dat GSD de mapping heeft meegenomen.

Zie [../02-commandos/commando-referentie.md#gsdnew-project](../02-commandos/commando-referentie.md#gsdnew-project) en [../02-commandos/commando-referentie.md#gsdnew-milestone](../02-commandos/commando-referentie.md#gsdnew-milestone).

---

## Stap 3: Feature plannen en bouwen

Vanaf hier volgt de brownfield-route dezelfde stroom als een greenfield project:

```
/gsd:discuss-phase 1      ← optioneel: leg richting vast
/gsd:plan-phase 1         ← GSD maakt plan op basis van bestaande architectuur
/gsd:execute-phase 1      ← agents bouwen de feature
/gsd:verify-work 1        ← test integratie met bestaande code
```

**Wat anders is dan greenfield:**

De planner leest `.planning/codebase/` bij het schrijven van de plannen. Dit heeft concrete gevolgen:

- Tasks houden rekening met bestaande patronen uit CONVENTIONS.md
- Architectuurbeslissingen sluiten aan op ARCHITECTURE.md (geen incompatibele laag toevoegen)
- CONCERNS.md-items worden meegewogen: als er technische schuld is, kan de planner die meenemen als apart plan binnen de fase
- Bestandspaden in tasks verwijzen naar echte paden uit STRUCTURE.md

Je hoeft hier niets voor te doen — de codebase context is automatisch beschikbaar voor de planner.

De volledige flow (discuss → plan → execute → verify → herhaal → audit → complete) is identiek aan greenfield. Zie [greenfield-walkthrough.md](greenfield-walkthrough.md) voor de gedetailleerde uitwerking van elke stap.

---

## Greenfield vs Brownfield — verschil op een rij

| Aspect | Greenfield | Brownfield |
|--------|-----------|-----------|
| **Startcommando** | `/gsd:new-project` | `/gsd:map-codebase` → `/gsd:new-project` |
| **Planning context** | Alleen requirements | Requirements + codebase map |
| **Fase-indeling** | Vrij gekozen | Aangepast op bestaande architectuur |
| **Tasks** | Bouwen vanaf nul | Toevoegen aan bestaande structuur |
| **Verify** | Nieuw gedrag testen | Nieuw gedrag + bestaande integratie testen |
| **`.planning/codebase/`** | Niet aanwezig | Aanwezig, door mapper agents geschreven |
| **Projectinitialisatie** | `/gsd:new-project` | `/gsd:new-project` of `/gsd:new-milestone` |

Het fundamentele verschil: bij brownfield weet GSD al hoe de codebase eruit ziet voordat er gepland wordt. Alle downstream stappen (planning, executie, verificatie) profiteren hiervan.

---

## Variaties en randgevallen

### Codebase map bijwerken

Als de codebase significant veranderd is sinds de laatste mapping (bijv. na een grote refactoring), update de map:

```
/gsd:map-codebase
```

GSD detecteert de bestaande map en vraagt:

```
.planning/codebase/ already exists with these documents:
[...]

What's next?
1. Refresh - Delete existing and remap codebase
2. Update - Keep existing, only update specific documents
3. Skip - Use existing codebase map as-is
```

Kies "Refresh" voor een volledige heranalyse, of "Update" voor selectieve updates (bijv. alleen STACK.md na een dependency-upgrade).

### Nieuwe milestone op brownfield project

Na een afgeronde milestone (`/gsd:complete-milestone`):

```
/gsd:map-codebase          ← optioneel: update na grote wijzigingen in v1
/gsd:new-milestone         ← start v2.0 met bestaande codebase context
/gsd:plan-phase 1
```

`/gsd:new-milestone` leest automatisch de bestaande codebase map als die aanwezig is.

### Overgenomen codebase zonder tests of documentatie

Als TESTING.md aangeeft dat er geen tests zijn en CONCERNS.md tech debt vermeldt, overweeg dan:

```
/gsd:discuss-phase 1
```

En geef expliciet mee dat je eerst een foundation wilt leggen (tests, documentatie, basis-refactoring) voordat je features bouwt. De planner neemt dit als "locked decisions" mee.

---

## Zie ook

- [greenfield-walkthrough.md](greenfield-walkthrough.md) — de volledige GSD lifecycle voor nieuwe projecten
- [../recepten/codebase-overnemen.md](../recepten/codebase-overnemen.md) — beknopte checklist-versie van deze walkthrough
- [../02-commandos/commando-referentie.md#gsdmap-codebase](../02-commandos/commando-referentie.md#gsdmap-codebase) — alle opties voor map-codebase
- [../02-commandos/commando-referentie.md#gsdnew-milestone](../02-commandos/commando-referentie.md#gsdnew-milestone) — new-milestone voor vervolgmilestones
- [debug-scenario.md](debug-scenario.md) — als de verify-stap gaps vindt in de bestaande integratie
