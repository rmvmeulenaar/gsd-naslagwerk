# SW-01: Greenfield Project Walkthrough

> Volledige walkthrough van een nieuw softwareproject: van eerste commando tot milestone-afsluiting.
> Dit is het ankerscenario van het naslagwerk — alle andere software-walkthroughs verwijzen hierheen.
>
> Zie [recepten/eerste-project.md](../recepten/eerste-project.md) voor de beknopte versie (checklist-formaat).

---

## Scenario

Je wilt een webapp bouwen. Je hebt nog geen code. Je hebt GSD actief in Claude Code en een lege (of net aangemaakte) projectdirectory. Dit is het startpunt voor elk nieuw softwareproject.

---

## Wat je nodig hebt

- GSD is geinstalleerd en actief in Claude Code (`~/.claude/get-shit-done/` bestaat)
- Een lege of nieuwe projectdirectory als werkdirectory
- Git beschikbaar op de machine (GSD initialiseert het repo automatisch als het nog niet bestaat)

Heb je al bestaande code? Dan is dit niet de juiste walkthrough — zie [brownfield-walkthrough.md](brownfield-walkthrough.md).

---

## Stap 1: Project initialiseren

Typ in Claude Code:

```
/gsd:new-project
```

GSD voert eerst een aantal controles uit (brownfield-detectie, bestaand `.planning/`), daarna start de vragenronde.

**Verwachte output — vragenronde start:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► QUESTIONING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

What do you want to build?
```

GSD stelt je vragen over het project: wat je wilt bouwen, voor wie, welke features er in v1 zitten versus v2, welke technische randvoorwaarden er zijn. Volg de conversatie en beantwoord de vragen zo concreet mogelijk. GSD volgt de threads die je opent.

Na de vragen kies je instellingen: werkmode (YOLO of interactief), hoe fijn de fasen worden opgedeeld, of planningsdocumenten naar git worden gecommit.

**Verwachte output — research start (als je research kiest):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► RESEARCHING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Researching [jouw domein] ecosystem...

◆ Spawning 4 researchers in parallel...
  → Stack research
  → Features research
  → Architecture research
  → Pitfalls research
```

Vier agents werken parallel: stack-onderzoek, feature-inventarisatie, architectuurpatronen, bekende valkuilen. Na afronding volgt een synthesizer die de bevindingen bundelt.

**Verwachte output — research afgerond:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► RESEARCH COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Key Findings

**Stack:** [aanbevolen stack voor jouw domein]
**Table Stakes:** [features die gebruikers verwachten]
**Watch Out For:** [bekende valkuilen]

Files: `.planning/research/`
```

Daarna volgt requirements-scoping per categorie, en uiteindelijk maakt de roadmapper de fase-indeling.

**Verwachte output — initialisatie voltooid:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Projectnaam]**

| Artifact       | Locatie                     |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Config         | `.planning/config.json`     |
| Research       | `.planning/research/`       |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**[N] phases** | **[X] requirements** | Ready to build ✓

───────────────────────────────────────────────────────────────

## ▶ Next Up

**Phase 1: [Naam]** — [doel van fase 1]

/gsd:discuss-phase 1 — gather context and clarify approach
```

**STATE.md snapshot na initialisatie:**

```yaml
# .planning/STATE.md (na new-project)

status: in_progress
milestone: v1.0
current_phase: 1
current_plan: 0

progress:
  total_phases: [N]
  completed_phases: 0
  percent: 0

last_session: [datum]
stopped_at: Phase 1 — ready to plan
```

GSD heeft nu aangemaakt: `PROJECT.md`, `config.json`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`. Dit is de planningsfundamenten voor het hele project.

Zie [../02-commandos/commando-referentie.md#gsdnew-project](../02-commandos/commando-referentie.md#gsdnew-project) voor alle opties van dit commando.

---

## Stap 2: Eerste fase plannen

Typ:

```
/gsd:plan-phase 1
```

GSD leest de roadmap, laadt fase-context, en laat een planner-agent (`gsd-planner`, standaard opus) PLAN.md bestanden schrijven. Bij complexe domeinen voert een researcher eerst extra onderzoek uit. Een plan-checker verifieert daarna of de plannen uitvoerbaar zijn.

**Optioneel: eigen richting meegeven**

Als je specifieke wensen hebt voor fase 1 — technologiekeuze, aanpak, constraints — geef die vooraf mee:

```
/gsd:discuss-phase 1
```

Dit slaat jouw wensen op als "locked decisions" die de planner verplicht moet volgen. Daarna `plan-phase 1` voor het uitvoerbare plan.

**Verwachte output — plannen aangemaakt:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PLANNING COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Phase 1: [Naam]**

| Plan | Wave | Naam                    | Tasks |
|------|------|-------------------------|-------|
| 1-01 |  1   | [Eerste plan]           |   [N] |
| 1-02 |  1   | [Tweede plan]           |   [N] |
| 1-03 |  2   | [Derde plan]            |   [N] |

[X] plans | [Y] waves | Plan checker: ✓

## ▶ Next Up

/gsd:execute-phase 1
```

De plannen staan nu in `.planning/phases/01-[naam]/`. Elke plan bevat exacte taken, verificatiecriteria en done-conditions.

Zie [../02-commandos/commando-referentie.md#gsdplan-phase](../02-commandos/commando-referentie.md#gsdplan-phase) voor alle opties, inclusief `--prd` en `--gaps`.

---

## Stap 3: Eerste fase uitvoeren

Typ:

```
/gsd:execute-phase 1
```

GSD leest alle PLAN.md bestanden, groepeert ze per wave, en spawnt executor-agents (`gsd-executor`, standaard sonnet). Elke agent krijgt een frisse 200k-context en voert zijn plan volledig zelfstandig uit: code schrijven, bestanden aanmaken, commits maken.

**Verwachte output — executie start:**

```
## Execution Plan

**Phase 1: [Naam]** — [X] plans across [Y] waves

| Wave | Plans         | What it builds                    |
|------|---------------|-----------------------------------|
| 1    | 01-01, 01-02  | [wat wave 1 bouwt, 3-8 woorden]  |
| 2    | 01-03         | [wat wave 2 bouwt, 3-8 woorden]  |

---
## Wave 1

**01-01: [Plan naam]**
[2-3 zinnen over wat dit plan bouwt en waarom]

Spawning 2 agent(s)...
---
```

Agents werken parallel (als `parallelization: true` in config). Je ziet per wave een progressie-melding.

**Verwachte output — wave voltooid:**

```
---
## Wave 1 Complete

**01-01: [Plan naam]**
[Wat er gebouwd is — vanuit SUMMARY.md]
[Eventuele afwijkingen van het plan]

Wave 1 complete → enables Wave 2: [wat nu mogelijk is]
---
```

Na alle waves:

**Verwachte output — fase voltooid:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[X] plans executed | [Y] commits | [Z] files created/modified

## ▶ Next Up

/gsd:verify-work 1
```

**ROADMAP.md snapshot na execute-phase 1:**

```markdown
# Roadmap — [Projectnaam]

## Phase 1: [Naam] ✓

| Plan  | Status   | Summary                              |
|-------|----------|--------------------------------------|
| 01-01 | complete | [korte omschrijving wat er gedaan is] |
| 01-02 | complete | [korte omschrijving]                 |
| 01-03 | complete | [korte omschrijving]                 |

Progress: 3/3 plans complete

## Phase 2: [Naam] — pending

...
```

Elke executor schrijft een SUMMARY.md en werkt STATE.md en ROADMAP.md bij. De orchestrator verifieert dit na elke wave door te controleren of de bestanden bestaan en commits aanwezig zijn.

Zie [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) voor de volledige zeven-stappen technische flow van dit commando.
Zie [../02-commandos/commando-referentie.md#gsdexecute-phase](../02-commandos/commando-referentie.md#gsdexecute-phase) voor alle opties.

---

## Stap 4: Verifieer het werk

Typ:

```
/gsd:verify-work 1
```

Een verificatieagent loopt feature voor feature door alle requirements van fase 1, test of ze werken, en documenteert het resultaat.

**Verwachte output — verificatie gestart:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFYING PHASE 1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Testing [X] requirements...
```

**Verwachte output — alles groen:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFICATION COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Status | Notes         |
|-------------|--------|---------------|
| [REQ-01]    | ✓      | —             |
| [REQ-02]    | ✓      | —             |
| [REQ-03]    | ✓      | —             |

All [X] requirements verified ✓

## ▶ Next Up

/gsd:progress
```

**Als er gaps gevonden worden:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► GAPS FOUND
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Status | Probleem              |
|-------------|--------|-----------------------|
| [REQ-02]    | ✗      | [wat er niet werkt]   |
| [REQ-04]    | ⚠      | [gedeeltelijk gedekt] |

2 gaps gevonden. Automatisch: diagnose → plan → fix → verify

◆ Spawning diagnose-agents...
```

GSD start automatisch de gap-herstelcyclus: diagnose → herplanning van alleen de gaps (`plan-phase 1 --gaps`) → uitvoering van alleen de gap-plans (`execute-phase 1 --gaps-only`) → opnieuw verify. Je hoeft hier niets voor te doen. Zie [debug-scenario.md](debug-scenario.md) voor een dieper uitgewerkte beschrijving van deze cyclus.

Zie [../02-commandos/commando-referentie.md#gsdverify-work](../02-commandos/commando-referentie.md#gsdverify-work) voor alle opties.

---

## Stap 5: Herhaal voor volgende fasen

Na een succesvolle verify, typ:

```
/gsd:progress
```

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT PROGRESS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Projectnaam]** — v1.0

Progress: ████░░░░░░░░ 25% ([1]/[4] phases complete)

| Phase | Naam        | Status   |
|-------|-------------|----------|
|   1   | [Naam]      | complete |
|   2   | [Naam]      | pending  |
|   3   | [Naam]      | pending  |
|   4   | [Naam]      | pending  |

## ▶ Suggested Next Step

/gsd:plan-phase 2  — [doel van fase 2]
```

GSD berekent de voortgang op basis van de bestanden op disk (PLAN.md vs SUMMARY.md tellingen per fase) en geeft een concrete suggestie voor de volgende stap.

Herhaal stappen 2-4 voor elke fase:

```
/gsd:plan-phase 2
/gsd:execute-phase 2
/gsd:verify-work 2

/gsd:plan-phase 3
/gsd:execute-phase 3
/gsd:verify-work 3

...
```

Je kunt elke sessie beginnen met `/gsd:progress` om te zien waar je staat, en afsluiten met `/gsd:pause-work` om de context op te slaan voor de volgende sessie.

---

## Stap 6: Milestone afsluiten

Als alle fasen klaar zijn, controleer eerst of alles daadwerkelijk gedekt is:

```
/gsd:audit-milestone
```

**Verwachte output — audit gestart:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► AUDITING MILESTONE v1.0
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Cross-checking [X] requirements against executed phases...
```

**Verwachte output — audit groen:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► AUDIT COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Gedekt | Fase | Verificatie |
|-------------|--------|------|-------------|
| [REQ-01]    |   ✓    |  1   |     ✓       |
| [REQ-02]    |   ✓    |  2   |     ✓       |
| ...         |  ...   | ...  |    ...      |

All [X] requirements covered and verified ✓

## ▶ Next Up

/gsd:complete-milestone
```

Als de audit gaps vindt, lost GSD ze op via `/gsd:plan-milestone-gaps` voordat je afsluit.

Sluit daarna de milestone af:

```
/gsd:complete-milestone
```

**Verwachte output — milestone afgesloten:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Projectnaam] v1.0**

| Actie                     | Resultaat                       |
|---------------------------|---------------------------------|
| Planning gearchiveerd     | `.planning/archive/v1.0/`       |
| Git tag aangemaakt        | `v1.0`                          |
| Retrospective geschreven  | `MILESTONES.md`                 |
| STATE.md gereset          | Klaar voor v2.0                 |

[X] requirements delivered | [Y] phases | [Z] commits
```

**STATE.md snapshot na complete-milestone:**

```yaml
# .planning/STATE.md (na complete-milestone)

status: complete
milestone: v1.0
current_phase: null
current_plan: null

progress:
  total_phases: [N]
  completed_phases: [N]
  percent: 100

last_session: [datum]
stopped_at: Milestone v1.0 complete
```

Zie [../02-commandos/commando-referentie.md#gsdaudit-milestone](../02-commandos/commando-referentie.md#gsdaudit-milestone) en [../02-commandos/commando-referentie.md#gsdcomplete-milestone](../02-commandos/commando-referentie.md#gsdcomplete-milestone) voor alle details.

---

## Variaties en randgevallen

### Brownfield gedetecteerd bij new-project

Als GSD bestaande code detecteert in de directory, vraagt het:

```
Codebase detected. Would you like to map the codebase first?

  ◉ Map codebase first — Run /gsd:map-codebase to understand existing architecture (Recommended)
  ○ Skip mapping — Proceed with project initialization
```

Kies "Map codebase first" als je de bestaande code wilt meenemen in de planning. Na het mappen hervat je met `/gsd:new-project`. Zie [brownfield-walkthrough.md](brownfield-walkthrough.md).

### plan-phase geeft geen plannen terug

Als `plan-phase` mislukt of lege plannen produceert:

1. Controleer of de fase in ROADMAP.md bestaat: `/gsd:progress`
2. Als de fase ontbreekt: voeg hem toe via `/gsd:add-phase`
3. Geef de planner meer richting: `/gsd:discuss-phase N` vooraf
4. Check de `.planning/` structuurintegriteit: `/gsd:health`

### verify-work vindt persistente gaps

Als de gap-herstelcyclus (diagnose → plan --gaps → execute --gaps-only) na meerdere iteraties niet lukt:

1. Gebruik de debug-route: `/gsd:debug "beschrijving van het probleem"`
2. Of diagnose handmatig: `/gsd:diagnose-issues`

Zie [debug-scenario.md](debug-scenario.md) voor de volledige debug-walkthrough.

### Halverwege een fase ontdek je iets dat eerder moet

```
/gsd:insert-phase 2 "naam van de ontbrekende laag"
```

Dit voegt fase 2.1 in zonder de nummering van bestaande fasen te verstoren. Zie [../02-commandos/commando-referentie.md#gsdinsert-phase](../02-commandos/commando-referentie.md#gsdinsert-phase).

### Sessie onderbroken midden in execute-phase

GSD's state staat op disk. Hervatten in een nieuwe chat:

```
/gsd:resume-work
```

Als er een onderbroken agent-sessie is, biedt GSD aan die te hervatten. Context gaat nooit verloren: alle voortgang staat in PLAN.md, SUMMARY.md en git.

---

## Zie ook

- [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — Technische architectuur: de zeven stappen van commando tot output
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — Referentiedocumentatie per commando met deep dives
- [../recepten/eerste-project.md](../recepten/eerste-project.md) — Beknopte checklist-versie van deze walkthrough
- [brownfield-walkthrough.md](brownfield-walkthrough.md) — Variant voor bestaande codebases
- [debug-scenario.md](debug-scenario.md) — Diepgaande uitwerking van de gap-herstelcyclus
