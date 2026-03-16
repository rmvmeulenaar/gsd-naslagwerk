# Vastgelopen Fase Recovery

`PAT-05 | Troubleshooting | Gerelateerd:` [Recept: Vastgelopen Fase](../recepten/vastgelopen-fase.md)`, `[Debug Scenario](../04-software/debug-scenario.md)

---

## Beslisboom

Gebruik deze boom om in minder dan 30 seconden de juiste recovery-strategie te vinden. Lees van boven naar beneden — de eerste match is jouw situatie.

```
Fase werkt niet — wat is de situatie?

+-- execute-phase mislukt TIJDENS uitvoering
|   +-- SUMMARY.md ontbreekt, geen error in console
|   |   -> Agent gecrasht of timeout
|   |   -> Herstart execute-phase (hervat automatisch bij incomplete plannen)
|   |   -> Ga naar: Scenario 4
|   |
|   +-- Error: "classifyHandoffIfNeeded is not defined"
|       -> Claude Code runtime bug — NIET jouw fout
|       -> Spot-check: SUMMARY.md bestaat + commits aanwezig?
|       -> Ja: behandel als succes
|       -> Nee: behandel als echte failure, herstart plan
|       -> Ga naar: Scenario 1
|
+-- execute-phase KLAAR maar verify-work vindt gaps
|   +-- 1-2 gaps, duidelijke oorzaak
|   |   -> Gap-closure cyclus (standaard stroom)
|   |   -> Ga naar: Scenario 2
|   |
|   +-- 3+ gaps OF structureel probleem
|       -> /gsd:debug voor hypothese-analyse
|       -> Ga naar: Scenario 3
|
+-- Gap-closure cyclus HERHAALT zich (3+ pogingen, zelfde gap)
|   +-- Stop de cyclus — herhalen is niet zinvol
|   +-- Lees .planning/debug/ voor sessie-logs
|   +-- Fundamenteel andere aanpak vereist
|   +-- Ga naar: Scenario 3 (escalatie)
|
+-- Alle debug-agents komen INCONCLUSIVE terug
    +-- Systemisch probleem (architectuur, dependencies, tooling)
    +-- /gsd:health -> handmatige inspectie
    +-- Overweeg: klopt de requirement zelf wel?
```

---

## Scenario

Je hebt `execute-phase` gedraaid. De agents hebben hun werk gedaan — of dat dachten ze. Maar het resultaat klopt niet. Misschien crashte een agent halverwege. Misschien is de output er wel, maar vindt `verify-work` gaten. Misschien loop je al drie pogingen lang tegen dezelfde gap aan.

Dit patroon geeft je het denkkader om te beslissen wat je nu doet. Het [recept](../recepten/vastgelopen-fase.md) geeft de procedurele stappen (de checklist). Het [debug scenario](../04-software/debug-scenario.md) geeft een volledige walkthrough met verwachte outputs. Deze pagina geeft de analytische laag: waarom kies je welke aanpak, en wanneer escaleer je.

De kern is simpel: niet elke failure is hetzelfde. Een Claude Code runtime bug vereist een andere reactie dan een structureel architectuurprobleem. De beslisboom hierboven helpt je dat onderscheid te maken.

---

## Scenario 1: classifyHandoffIfNeeded false failure

### Wat je ziet

De execute-phase rapporteert een failure. In de console verschijnt een error die `classifyHandoffIfNeeded is not defined` bevat. Het voelt alsof er iets fundamenteel mis is gegaan.

### Diagnose

Dit is een bekende Claude Code runtime bug. De fout treedt op in de completion handler nadat alle tool calls al zijn afgerond. Het betekent dat de agent zijn werk waarschijnlijk wel degelijk heeft gedaan — de error zit in het rapportage-mechanisme, niet in de uitvoering.

De execute-phase workflow documenteert dit expliciet als een known bug en geeft de spot-check procedure:

```
If an agent reports "failed" with error containing
"classifyHandoffIfNeeded is not defined", this is a
Claude Code runtime bug — not a GSD or agent issue.
```

### Actie

Voer twee spot-checks uit om te bepalen of de output correct is:

```bash
# Check 1: Bestaat de SUMMARY.md?
ls .planning/phases/XX-*/*-SUMMARY.md

# Check 2: Zijn er commits van dit plan?
git log --oneline -5
```

Vervang `XX` door je fasenummer. Als SUMMARY.md bestaat en er commits zijn die bij het plan horen, behandel het dan als succes. De error is cosmetisch — de output is intact.

### Wanneer het WEL een probleem is

Als SUMMARY.md ontbreekt of er geen commits zijn: de agent is echt gecrasht, en de classifyHandoffIfNeeded error was toevallig de laatste melding. In dat geval: herstart execute-phase. Het hervat automatisch bij het incomplete plan.

---

## Scenario 2: Gap-closure cyclus (standaard stroom)

### Wat je ziet

De execute-phase is succesvol afgerond. Alle plannen hebben een SUMMARY.md. Maar wanneer je `verify-work` draait, vindt de verifier een of twee gaps: requirements die niet volledig zijn geimplementeerd.

### Waarom dit normaal is

Gaps na de eerste execute-ronde zijn geen teken van falen — het is hoe het systeem werkt. De verifier kijkt met frisse ogen naar de output en toetst elke requirement. Soms mist een agent een edge case, soms interpreteert hij een requirement net iets anders dan bedoeld. De gap-closure cyclus is het ingebouwde zelfcorrectiemechanisme.

### De volledige commandoreeks

```
# Stap 1: Identificeer — wat is er kapot?
/gsd:verify-work N
```

De verifier produceert een rapport met per requirement een PASS of FAIL. De FAILs zijn je gaps.

```
# Stap 2: Diagnosticeer — waarom is het kapot?
/gsd:diagnose-issues
```

GSD spawnt parallelle debug-agents die elk onafhankelijk de root cause analyseren. Het resultaat verschijnt in `.planning/debug/` als diagnose-rapport.

```
# Stap 3: Plan de fix
/gsd:plan-phase N --gaps
```

Op basis van de diagnose maakt GSD gerichte fix-plannen. Deze plannen zijn specifiek voor de gevonden gaps — ze herbouwen niet de hele fase.

```
# Stap 4: Voer de fix uit
/gsd:execute-phase N --gaps-only
```

Alleen de fix-plannen worden uitgevoerd. Plannen die al een SUMMARY.md hebben, worden overgeslagen.

```
# Stap 5: Hercontroleer
/gsd:verify-work N
```

Als alle gaps PASS zijn: klaar. Als er nog gaps zijn: herhaal de cyclus. Maar let op de escalatiedrempel (zie scenario 3).

### Verwachte doorlooptijd

Een standaard gap-closure cyclus (stap 1-5) kost doorgaans 5-10 minuten bij 1-2 gaps. Bij grotere projecten kan dit oplopen naar 15-20 minuten door de diagnose-fase.

---

## Scenario 3: Hardnekkige gap na 3 pogingen

### Wat je ziet

Je hebt de gap-closure cyclus al twee of drie keer doorlopen voor hetzelfde probleem. Elke keer komt hetzelfde gap terug, soms met kleine variaties. De fix-plannen worden uitgevoerd, maar de verifier blijft dezelfde requirement als FAIL markeren.

### Herken het patroon

Dit is het moment om te stoppen met herhalen. Drie pogingen voor dezelfde gap is de escalatiedrempel — consistent met het faal-escalatieprincipe dat na drie pogingen een fundamenteel andere aanpak vereist. Herhalen van dezelfde strategie bij dezelfde fout is per definitie niet zinvol.

### Waarom standaard debugging hier faalt

De gap-closure cyclus werkt op het niveau van individuele requirements: identificeer wat faalt, diagnosticeer waarom, fix het. Maar sommige problemen zitten dieper. Misschien is de requirement zelf ambigu. Misschien conflicteert hij met een andere requirement. Misschien is de gekozen architectuur niet geschikt voor wat je probeert te bereiken. De cyclus kan dat niet oplossen omdat hij binnen het bestaande kader opereert.

### Escalatie naar debug

```
/gsd:debug "beschrijf het exacte probleem"
```

Geef een concrete probleembeschrijving mee. Niet "fase 3 werkt niet" maar "requirement PAT-05 faalt omdat de beslisboom-structuur niet wordt herkend door de verifier — drie pogingen met verschillende markdown-formats geprobeerd, allemaal FAIL."

Debug spawnt parallelle hypothese-agents die onafhankelijk van elkaar analyseren. Ze werken niet binnen het gap-closure kader maar bekijken het probleem vanuit verschillende invalshoeken: is de requirement haalbaar? Is de aanpak juist? Is er een dependency die niet expliciet is?

### Lees het resultaat

```bash
# Debug sessie-logs staan hier
ls .planning/debug/
```

Elk hypothese-rapport bevat een analyse en een aanbeveling. Vergelijk de rapporten — waar zijn ze het eens? Dat is waarschijnlijk de werkelijke oorzaak.

### Als ook debug inconclusive is

Als alle hypothese-agents geen duidelijke oorzaak vinden, heb je te maken met een systemisch probleem. Draai `/gsd:health` voor een algemene gezondheidscheck en inspecteer handmatig. Overweeg ook: klopt de requirement zelf? Soms is de juiste actie niet "fix de implementatie" maar "herformuleer de requirement."

---

## Scenario 4: Incomplete wave recovery

### Wat je ziet

Een wave is half uitgevoerd. Sommige plannen hebben een SUMMARY.md, andere niet. Misschien is je sessie afgebroken, misschien is een agent gecrasht, misschien heb je per ongeluk de terminal gesloten.

### Waarom dit geen probleem is

Execute-phase is ontworpen voor precies deze situatie. Bij het starten van een wave filtert het mechanisme plannen met `has_summary: true` automatisch uit. Plannen die al een SUMMARY.md hebben, worden overgeslagen. Plannen zonder SUMMARY.md worden opnieuw uitgevoerd.

Dit betekent dat je exact hetzelfde commando opnieuw kunt draaien:

```
/gsd:execute-phase N
```

Het systeem hervat waar het gebleven is. Geen speciale recovery-procedure nodig, geen handmatige state-manipulatie.

### Wat je moet controleren

Voor de zekerheid: controleer dat de plannen die WEL een SUMMARY hebben, ook daadwerkelijk correct zijn afgerond:

```bash
# Welke plannen hebben een SUMMARY?
ls .planning/phases/N-*/*-SUMMARY.md

# Zijn er commits voor die plannen?
git log --oneline -10
```

Als een plan wel een SUMMARY heeft maar de commits ontbreken of de SUMMARY bevat `## Self-Check: FAILED`, dan is het plan niet correct afgerond ondanks de SUMMARY. In dat geval: verwijder de SUMMARY.md van dat plan zodat execute-phase het opnieuw oppakt.

```bash
# Forceer heruitvoering van een specifiek plan
rm .planning/phases/N-naam/NN-PP-SUMMARY.md
/gsd:execute-phase N
```

---

## Kopieerbaar escalatietemplate

De volledige escalatiereeks van identificatie tot debug, klaar om te plakken:

```
# Stap 1: Identificeer
/gsd:verify-work N

# Stap 2: Diagnosticeer
/gsd:diagnose-issues

# Stap 3: Fix
/gsd:plan-phase N --gaps
/gsd:execute-phase N --gaps-only

# Stap 4: Hercontroleer
/gsd:verify-work N

# Als dit 3x mislukt voor dezelfde gap:
/gsd:debug "beschrijf het exacte probleem"

# Als debug ook inconclusive:
/gsd:health
```

---

## Wanneer welke aanpak

| Situatie | Eerste actie | Escalatie |
|----------|-------------|-----------|
| classifyHandoffIfNeeded error | Spot-check SUMMARY + commits | Herstart execute-phase als output ontbreekt |
| 1-2 gaps na verify-work | Gap-closure cyclus | Na 3 pogingen: /gsd:debug |
| 3+ gaps of structureel | Direct /gsd:debug | Handmatige inspectie + requirement review |
| Incomplete wave | Herstart execute-phase | Verwijder corrupte SUMMARY's, herstart |
| Alles inconclusive | /gsd:health | Handmatig; herformuleer requirements |

---

## Zie ook

- [Recept: Vastgelopen Fase](../recepten/vastgelopen-fase.md) — de procedurele checklist (REC-02)
- [Debug Scenario Walkthrough](../04-software/debug-scenario.md) — volledige walkthrough met verwachte outputs (SW-03)
- [Wetenschappelijk Onderzoek](../05-niet-software/wetenschappelijk-onderzoek.md) — kwaliteitsgates als preventief patroon (NSW-06)
