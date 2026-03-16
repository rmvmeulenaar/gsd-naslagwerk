# SW-03: Debug Scenario Walkthrough

> Van gefaalde verificatie tot opgeloste gaps — de volledige debug-cyclus uitgewerkt.
>
> Zie [recepten/vastgelopen-fase.md](../recepten/vastgelopen-fase.md) voor de beknopte versie (checklist-formaat).

---

## Scenario

Je hebt fase 3 uitgevoerd. De agents zijn klaar, de commits zijn aangemaakt. Je voert `/gsd:verify-work 3` uit — en er verschijnen gaps. Features werken niet zoals ze zouden moeten werken. Dit is de realiteit van softwareontwikkeling: dingen gaan mis, en GSD heeft een systematische aanpak om ze op te lossen.

---

## De debug-stroom in één oogopslag

```
/gsd:verify-work 3          ← wat is er kapot?
        ↓ gaps gevonden
/gsd:diagnose-issues        ← parallelle debug-agents per gap
        ↓ oorzaken bekend
/gsd:plan-phase 3 --gaps    ← fix-plannen op basis van diagnose
        ↓ plannen klaar
/gsd:execute-phase 3 --gaps-only  ← alleen de fixes uitvoeren
        ↓ fixes uitgevoerd
/gsd:verify-work 3          ← opnieuw controleren
```

Dit is de gap-closure cyclus. Elk commando vloeit logisch voort uit het vorige: eerst begrijpen wat kapot is, dan waarom het kapot is, dan plannen hoe te fixen, dan fixen, dan verifiëren dat het gelukt is.

---

## Stap 1: Verify-work toont gaps

Start de verificatie:

```
/gsd:verify-work 3
```

Een verificatie-agent loopt alle requirements van fase 3 langs en test ze één voor één.

**Verwachte output — verificatie gestart:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFYING PHASE 3
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Testing [X] requirements...
```

**Verwachte output — gaps gevonden:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► GAPS FOUND
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Status | Probleem                              |
|-------------|--------|---------------------------------------|
| [REQ-07]    | ✗      | Reacties verschijnen pas na page reload |
| [REQ-09]    | ⚠      | Delete-knop stuurt geen auth header   |

2 gaps gevonden.
```

De verificatie-agent schrijft de gaps naar `UAT.md` in de fase-directory. Elk gap bevat: de verwachte behavior (truth), wat er werkelijk gebeurde (actual), en de severity (major, minor of blocker).

In sommige workflows start GSD automatisch de diagnose na verify-work. In andere gevallen typ je het volgende commando zelf.

Zie [../02-commandos/commando-referentie.md#gsdverify-work](../02-commandos/commando-referentie.md#gsdverify-work) voor alle opties van verify-work.

---

## Stap 2: Diagnose-issues — parallelle debug-agents

Nu de gaps bekend zijn, is het tijd om de oorzaken te vinden. Verify-work zegt *wat* kapot is; diagnose-issues vindt *waarom*.

```
/gsd:diagnose-issues
```

GSD leest de gaps uit UAT.md en spawnt voor elke gap een aparte debug-agent. Ze werken parallel: alle gaps worden tegelijkertijd onderzocht.

**Verwachte output — diagnose start:**

```
## Diagnosing 2 Gaps

Spawning parallel debug agents to investigate root causes:

| Gap (Truth)                              | Severity |
|------------------------------------------|----------|
| Reacties verschijnen pas na page reload  | major    |
| Delete-knop stuurt geen auth header      | major    |

Each agent will:
1. Create DEBUG-{slug}.md with symptoms pre-filled
2. Investigate autonomously (read code, form hypotheses, test)
3. Return root cause

This runs in parallel - all gaps investigated simultaneously.
```

Elke debug-agent krijgt de symptoms al voorgevuld uit UAT.md — ze hoeven niet zelf te zoeken wat er mis gaat, alleen waarom. De agent leest de relevante code, formeert hypothesen, en test ze.

**Verwachte output — diagnose afgerond:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► DIAGNOSIS COMPLETE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Gap (Truth)                             | Root Cause                             | Files               |
|-----------------------------------------|----------------------------------------|---------------------|
| Reacties verschijnen pas na page reload | useEffect mist commentCount dependency | CommentList.tsx      |
| Delete-knop stuurt geen auth header     | API-aanroep zonder Authorization header | api/comments.ts     |

Debug sessions: .planning/debug/
```

GSD heeft nu UAT.md bijgewerkt met de root causes, de bestanden die betrokken zijn, en hints voor de fix. De debug-sessies staan opgeslagen in `.planning/debug/` voor naslag.

---

## Stap 3: Plan-phase --gaps — fix-plannen aanmaken

Met de root causes bekend kan de planner gerichte fix-plannen maken. De `--gaps` flag vertelt GSD: maak geen volledig nieuw plan voor de fase, maar maak alleen plannen voor de geïdentificeerde gaps.

```
/gsd:plan-phase 3 --gaps
```

De planner leest UAT.md (inclusief de diagnose-resultaten) en maakt voor elke gap een gericht fix-plan. Geen nieuwe features, geen herwerking — alleen wat nodig is om de gaps te dichten.

**Verwachte output — gap-plannen aangemaakt:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► GAP CLOSURE PLANS READY ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Phase 3: Gap Closure**

| Plan  | Gap                                     | Aanpak                          |
|-------|-----------------------------------------|---------------------------------|
| 03-04 | Reacties verschijnen pas na page reload | Fix useEffect dependency array  |
| 03-05 | Delete-knop zonder auth header          | Voeg Authorization header toe   |

2 gap closure plans | Plan checker: ✓

## ▶ Next Up

/gsd:execute-phase 3 --gaps-only
```

De gap-plannen zijn genummerd als vervolgplannen van de fase (03-04, 03-05) en bevatten exacte taken met de root cause als context.

---

## Stap 4: Execute-phase --gaps-only — alleen de fixes uitvoeren

Nu de fix-plannen klaar zijn, voer je ze uit. De `--gaps-only` flag zorgt dat GSD alleen de gap-closure plannen uitvoert en de al-voltooide plannen van de fase overslaat.

```
/gsd:execute-phase 3 --gaps-only
```

GSD spawnt executor-agents voor alleen de gap-plans. De rest van fase 3 blijft onaangeroerd.

**Verwachte output — gap-executie voltooid:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► GAP CLOSURE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

2 gap plans executed | 4 commits | 2 files modified

## ▶ Next Up

/gsd:verify-work 3
```

---

## Stap 5: Opnieuw verifiëren

Na de fixes verifieer je opnieuw. Dezelfde cyclus, maar nu verwacht je groene resultaten.

```
/gsd:verify-work 3
```

**Verwachte output — alles groen:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFICATION COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Status | Notes |
|-------------|--------|-------|
| [REQ-07]    | ✓      | Reacties nu direct zichtbaar |
| [REQ-09]    | ✓      | Auth header aanwezig       |

All requirements verified ✓

## ▶ Next Up

/gsd:progress
```

---

## De /gsd:debug variant — directe debugging die /clear overleeft

Er is een alternatief voor de bovenstaande stroom: `/gsd:debug` is bedoeld voor situaties waar je een concrete bug hebt en direct wilt debuggen, buiten de UAT-flow om.

```
/gsd:debug "reacties verschijnen pas na page reload na submitten"
```

Het verschil met de diagnose-issues stroom:

| Aspect | `/gsd:diagnose-issues` | `/gsd:debug "beschrijving"` |
|--------|------------------------|------------------------------|
| Input | Gaps uit UAT.md | Jouw beschrijving in tekst |
| Gebruik | Na verify-work, gestructureerde flow | Directe debugging, ad hoc |
| Overleeft /clear | Nee — gebonden aan context | Ja — beschrijving in commando |
| Parallel | Per gap een agent | Meerdere hypothese-agents parallel |

`/gsd:debug` is met name handig als je midden in een debug-sessie zit en de context kwijt bent (na `/clear`), of als je een probleem hebt dat buiten de formele verify-work flow valt.

---

## Variaties en randgevallen

### Diagnose-issues vindt geen oorzaak

Soms lukt het een debug-agent niet de root cause te vinden. Je ziet dan:

```
## INVESTIGATION INCONCLUSIVE

Gap: [beschrijving]
Status: needs manual review
Remaining possibilities:
  - [mogelijkheid 1]
  - [mogelijkheid 2]
```

GSD markeert de gap als "needs manual review" en gaat door met de andere gaps. De inconclusive gap belandt in het gap-closure plan met de annotatie dat je handmatig moet kijken. Je kunt dan `/gsd:debug "meer specifieke beschrijving"` gebruiken voor een diepere analyse.

### Gaps blijven bestaan na --gaps-only

Als na execute-phase --gaps-only de verify-work nog steeds gaps vindt, zijn er twee opties:

1. **Herhaal de cyclus** — voer opnieuw `diagnose-issues` → `plan-phase --gaps` → `execute-phase --gaps-only` uit. GSD detecteert de nieuwe gaps en maakt nieuwe fix-plannen.

2. **Directe debug** — bij hardnekkige gaps is `/gsd:debug "exacte beschrijving"` effectiever. Dit spawnt meerdere parallel-hypothese-agents die dieper graven dan de UAT-gedreven diagnose.

**Escalatie na 3 pogingen:** Als de gap-closure cyclus drie keer mislukt voor hetzelfde probleem, is er waarschijnlijk iets fundamenteels mis. Dit is het moment voor handmatig onderzoek: lees de relevante code zelf, gebruik het `Debug sessions: .planning/debug/` archief als startpunt, en overweeg of de root cause architectureel is (een nieuw patroon, een ander framework, een andere aanpak).

### Alle diagnose-agents mislukken

Als alle debug-agents terugkomen met inconclusive resultaten, is er mogelijk iets systemisch mis (rechtenprobleem, git-state, build-configuratie). GSD rapporteert dit en valt terug op `plan-phase --gaps` zonder root causes — minder precies, maar wel uitvoerbaar. Alternatief: `/gsd:health` voor een structuurcheck van het project.

---

## Zie ook

- [greenfield-walkthrough.md](greenfield-walkthrough.md) — Stap 4 beschrijft de verify-work stap en hoe de gap-herstelcyclus automatisch start
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — Referentiedocumentatie voor `diagnose-issues`, `plan-phase`, `execute-phase`, `verify-work`
- [../recepten/vastgelopen-fase.md](../recepten/vastgelopen-fase.md) — Beknopte checklist-versie van deze walkthrough
