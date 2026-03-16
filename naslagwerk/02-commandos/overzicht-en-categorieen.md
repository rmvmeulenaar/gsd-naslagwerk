# GSD Commando's — Overzicht en Categorieen

> Startpagina voor de commando-referentie. Gebruik deze pagina als je wilt weten: "welk commando
> gebruik ik nu?" via de decision trees, of als je een overzicht wilt van alle ~33 user-facing
> commando's gegroepeerd per levenscyclusfase.
>
> Voor de volledige documentatie per commando: zie [commando-referentie.md](commando-referentie.md).

---

## De 8 categorieen

GSD's ~33 commando's volgen de projectlevenscyclus: van projectstart tot milestone-afsluiting.
De volgorde hieronder is de logische volgorde van gebruik.

---

### 1. Projectstart

Commando's om een project op te zetten of een bestaande codebase te onboarden.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:new-project` | Nieuw project starten: vragen, requirements, roadmap aanmaken |
| `/gsd:map-codebase` | Bestaande codebase analyseren en in kaart brengen |
| `/gsd:new-milestone` | Nieuwe milestone starten (v2, v3...) na afsluiting van vorige |

**Typische volgorde:** `map-codebase` (bij bestaande code) → `new-project` → begin met fasen.

---

### 2. Fase Voorbereiding

Optionele maar krachtige stappen om een fase te verkennen voordat je plant en uitvoert.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:discuss-phase N` | Jouw visie en voorkeuren vastleggen als "locked decisions" |
| `/gsd:research-phase N` | Diep technisch onderzoek via parallelle onderzoeksagents |
| `/gsd:list-phase-assumptions N` | Bekijk wat GSD van plan is voor deze fase |

**Typische volgorde:** `discuss-phase` (jouw richting) → `research-phase` (technische diepgang) → plan.

---

### 3. Fase Plannen en Uitvoeren

De kern van GSD: plannen maken en uitvoeren.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:plan-phase N` | Gedetailleerd plan met taken en waves aanmaken |
| `/gsd:validate-phase N` | Test-architectuur valideren (wave 0) na planning |
| `/gsd:execute-phase N` | Alle plannen uitvoeren (parallel waar mogelijk) |

**Typische volgorde:** `plan-phase` → `execute-phase`. `validate-phase` is optioneel maar aanbevolen bij complexe fasen.

---

### 4. Testen en Debuggen

Verificatie van uitvoerd werk en systematisch debuggen.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:verify-work N` | Interactieve User Acceptance Testing (UAT) per feature |
| `/gsd:diagnose-issues` | Systematisch debuggen met parallelle analyse-agents |
| `/gsd:add-tests N` | Extra tests toevoegen bij onvoldoende test coverage |

**Typische volgorde:** `verify-work` (wat werkt/niet?) → `diagnose-issues` (wat is het probleem?) → fix → opnieuw `verify-work`.

---

### 5. Snelle Taken

Voor werk dat buiten de fase-structuur valt: kleine fixes, quick wins, refactors.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:quick "beschrijving"` | Kleine taak direct uitvoeren, geen roadmap nodig |
| `/gsd:quick "beschrijving" --discuss` | Quick taak met korte discussie voor richting |
| `/gsd:quick "beschrijving" --full` | Quick taak met verificatie erbij |

**Vuistregel:** Gebruik `quick` voor alles dat minder dan 30 minuten kost. Geen fase-ceremonie nodig.

---

### 6. Roadmap Beheer

Fasen toevoegen, herordenen of verwijderen als het plan verandert.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:add-phase "naam"` | Nieuwe fase toevoegen aan het einde van de roadmap |
| `/gsd:insert-phase N "naam"` | Urgente fase tussenvoegen (wordt fase N.1) |
| `/gsd:remove-phase N` | Fase verwijderen die nog niet gestart is |
| `/gsd:plan-milestone-gaps` | Gaps uit audit omzetten in nieuwe fasen |

**Tip:** Gebruik `insert-phase` (niet `add-phase`) als je mid-project werk ontdekt dat blokkerend is.

---

### 7. Milestone Afsluiting

Controleren of alles klopt, archiveren en afsluiten.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:audit-milestone` | Controleer of alle requirements gedekt zijn (vindt gaps) |
| `/gsd:complete-milestone` | Archiveer milestone, maak git-tag aan, schrijf retrospective |

**Typische volgorde:** `audit-milestone` → gaps fixen → `complete-milestone`.

---

### 8. Sessie Management

Dagelijkse workflow-commando's: start, stop, herstel, debug.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:progress` | Statusoverzicht met voortgang en suggestie voor volgende stap |
| `/gsd:resume-work` | Hervat werk met volledige context na een pauze |
| `/gsd:pause-work` | Sla context op voor later, zodat je kunt hervatten |
| `/gsd:debug "bug"` | Debug-sessie die overleeft na `/clear` |

**Tip:** Begin elke sessie met `/gsd:progress`. Sluit elke sessie af met `/gsd:pause-work`.

---

### 9. Configuratie

Project-instellingen beheren.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:settings` | Alle instellingen interactief aanpassen |
| `/gsd:set-profile quality\|balanced\|budget` | Snel wisselen van modelprofiel |
| `/gsd:health` | Check .planning/ structuurintegriteit; `--repair` fixt automatisch |

---

## De drie varianten per commando

Elk "substantief" commando (execute-phase, plan-phase, verify-work, etc.) heeft drie optionele
varianten die extra review-lagen toevoegen.

| Variant | Suffix | Wat het toevoegt | Wanneer gebruiken |
|---------|--------|-----------------|-------------------|
| **Base** | *(geen)* | Standaard workflow, snel en efficiënt | Default; geschikt voor de meeste situaties |
| **Team** | `-team` | Specialisten werken samen als team; debat + consensus | Complexe beslissingen met meerdere technische invalshoeken |
| **Review Teamagents** | `-review-teamagents` | Onafhankelijke reviewers (geen samenwerking); parallelle audit | Objectieve kwaliteitscontrole; reviewers zien elkaars feedback niet |
| **Review Codex** | `-review-codexcli` | Externe Codex CLI audit (GPT-4 model) met fallback naar teamagents | Code security audit via een ander model; extra zekerheid bij kritiek werk |

**Welk workflow-bestand wordt geladen per variant?**

| Variant | Workflow-bestand |
|---------|-----------------|
| Base | `workflows/execute-phase.md` |
| `-team` | `workflows/execute-phase-team.md` (of vergelijkbaar) |
| `-review-teamagents` | `workflows/execute-phase-review-teamagents.md` |
| `-review-codexcli` | `workflows/execute-phase-review-codexcli.md` |

**Voorbeeld:** voor `execute-phase`:
```
/gsd:execute-phase 3                      ← standaard
/gsd:execute-phase-team 3                 ← team-variant
/gsd:execute-phase-review-teamagents 3    ← onafhankelijke review
/gsd:execute-phase-review-codexcli 3      ← Codex CLI audit
```

**Vuistregel:** Start altijd met de base variant. Gebruik varianten alleen als je extra vertrouwen
nodig hebt bij kritieke of complexe fasen — ze kosten meer tokens en tijd.

---

## Decision Trees: welk commando gebruik ik?

### Scenario A: "Ik begin een nieuw project"

```
Heb je al bestaande code?
├── NEE → /gsd:new-project
│            (GSD stelt vragen, maakt requirements + roadmap)
└── JA  → Eerst: /gsd:map-codebase
              (GSD analyseert de codebase structuur)
           Dan: /gsd:new-project  OF  /gsd:new-milestone
              Was dit al een GSD-project? ─ JA → /gsd:new-milestone
                                         └ NEE → /gsd:new-project
```

---

### Scenario B: "Ik wil een fase uitvoeren"

```
Weet je precies wat je wilt?
│
├── NEE (onbekend domein of technologie)
│     └── /gsd:research-phase N
│           (parallelle onderzoeksagents, duurt 10-20 min)
│
├── JA, maar ik wil mijn voorkeuren vastleggen
│     └── /gsd:discuss-phase N
│           (locked decisions -> planner houdt ze aan)
│
├── Wil je zien wat GSD van plan is?
│     └── /gsd:list-phase-assumptions N
│           (leest bestaande RESEARCH/CONTEXT, toont aannames)
│
└── Klaar om te plannen en uit te voeren
      └── /gsd:plan-phase N
            └── /gsd:execute-phase N
                  └── /gsd:verify-work N
                        │
                        └── Gaps gevonden?
                              JA → /gsd:diagnose-issues
                                   /gsd:plan-phase N --gaps
                                   /gsd:execute-phase N --gaps-only
                                   /gsd:verify-work N  (opnieuw)
```

---

### Scenario C: "Er gaat iets mis"

```
Wat is het probleem?
│
├── Tests falen / features werken niet zoals verwacht
│     └── /gsd:verify-work N
│           (systematische UAT per feature; toont wat wel/niet werkt)
│
├── Ik weet dat er een bug is, maar niet waar
│     └── /gsd:diagnose-issues
│           (parallelle debug-agents; root cause analyse)
│
├── Ik moet een specifieke bug debuggen en wil context bewaren over /clear
│     └── /gsd:debug "beschrijving van de bug"
│           (overleeft /clear; persistente debug-sessie)
│
└── .planning/ structuur lijkt kapot / commando's werken niet
      └── /gsd:health --repair
            (controleert en repareert .planning/ structuur automatisch)
```

---

### Scenario D: "Ik wil iets kleins doen"

```
Hoeveel werk is het?
│
├── Klein (< 30 min), ik weet precies wat
│     └── /gsd:quick "beschrijf de taak"
│
├── Klein, maar ik wil eerst even bespreken
│     └── /gsd:quick "beschrijf de taak" --discuss
│
├── Klein maar kritiek (kwaliteit belangrijk)
│     └── /gsd:quick "beschrijf de taak" --full
│           (voegt verificatiestap toe)
│
└── Groter dan 30 min → gebruik normale fase-workflow
      /gsd:plan-phase N  →  /gsd:execute-phase N
```

---

## Zie ook

- [commando-referentie.md](commando-referentie.md) — Individuele documentatie per commando met referentiekaart (wanneer/waarom/wat) en deep dive (interne werking, init JSON, agent spawning)
- [../01-architectuur/gsd-tools-anatomie.md](../01-architectuur/gsd-tools-anatomie.md) — Technische diepgang: hoe de CLI-router en library-modules werken die alle commando's ondersteunen
- [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — De zeven stappen van commando-invoer tot output: workflow-laad, init compound command, agent-spawning
