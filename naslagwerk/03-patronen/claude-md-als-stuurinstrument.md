# CLAUDE.md als Stuurinstrument

`PAT-03 | Kwaliteitscontrole | Gerelateerd:` [Wetenschappelijk Onderzoek](../05-niet-software/wetenschappelijk-onderzoek.md)

---

## Scenario

Je wilt dat GSD-agents bepaald gedrag vertonen. Geen onzekere claims publiceren. Altijd TypeScript strict mode. Specifieke coding conventions volgen. Elke referentie verifieerbaar. Het probleem: je kunt niet bij elke agent over de schouder meekijken. Er draaien er soms vijf tegelijk.

CLAUDE.md is het mechanisme dat dit oplost. Het is een bestand in je projectroot dat door elke GSD executor-agent wordt gelezen voordat hij begint met werken. Regels die je daar neerzet, gelden automatisch voor elke agent in elke fase. Geen configuratie nodig, geen extra commando's — zolang het bestand bestaat, wordt het gelezen.

---

## Hoe CLAUDE.md doorwerkt

CLAUDE.md is geen conventie of best practice — het is een ingebouwd onderdeel van de GSD-executieketen. De execute-phase workflow specificeert expliciet dat elke executor-agent CLAUDE.md leest als onderdeel van zijn context. Uit de broncode van `execute-phase.md` (regel 132):

```
- ./CLAUDE.md (Project instructions, if exists — follow project-specific
  guidelines and coding conventions)
```

Dit staat in de `<files_to_read>` sectie die elke executor-agent bij start ontvangt. Het betekent:

- Elke agent die een plan uitvoert, leest CLAUDE.md
- De regels worden onderdeel van de agentcontext, net als het plan zelf
- Als CLAUDE.md niet bestaat, gaat de agent gewoon verder — het is optioneel maar krachtig

Het verschil met mondelinge instructies: CLAUDE.md werkt op schaal. Of er nu een agent draait of vijf parallel, allemaal lezen ze dezelfde regels.

---

## Patroon: regels als imperatieven

CLAUDE.md regels zijn instructies aan de agent, niet aan de gebruiker. Dit is een cruciaal onderscheid. Formuleer ze als directe opdrachten — de agent leest ze als instructies die hij moet opvolgen.

Effectief:

```markdown
STOP als een claim zonder verifieerbare bron verschijnt.
Markeer alle onzekere claims met [ONZEKER: bronverificatie vereist].
Gebruik ALTIJD TypeScript strict mode.
Test ELKE API-endpoint met minimaal een happy path en een error case.
```

Niet effectief:

```markdown
Het is een goed idee om bronnen te verifieren.
Overweeg TypeScript strict mode te gebruiken.
Je zou tests kunnen schrijven voor API-endpoints.
```

De eerste set is ondubbelzinnig: de agent weet exact wat hij moet doen en wanneer hij moet stoppen. De tweede set is vrijblijvend — de agent kan het negeren zonder een regel te overtreden.

---

## Drie praktische voorbeelden

### 1. Wetenschappelijke kwaliteitsgate (bewezen in NSW-06)

Dit patroon is uitgebreid gedocumenteerd en bewezen in het [wetenschappelijk onderzoek scenario](../05-niet-software/wetenschappelijk-onderzoek.md). De drie harde gates dwingen data-integriteit, referentie-verificatie en conclusie-validatie af.

```markdown
## Wetenschappelijk werk
STOP als een claim geen verifieerbare bron heeft.
VERIFIEER elke referentie op bestaan en correcte attributie.
MARKEER onzekere claims met [ONZEKER].
GEBRUIK NOOIT trainingsdata als primaire bron voor wetenschappelijke feiten.
```

Dit is het sterkste voorbeeld van CLAUDE.md als stuurinstrument: de gates zijn automatisch actief voor elke agent die aan het paper werkt, zonder dat je er zelf aan hoeft te denken.

### 2. Codeerkwaliteit

```markdown
## Code conventies
Gebruik ALTIJD explicit return types in TypeScript.
Geen `any` types — gebruik `unknown` als type onbekend is.
Elk nieuw bestand moet een bijbehorend testbestand krijgen.
Schrijf GEEN TODO comments in productie-code — maak een issue of fix het nu.
```

### 3. Documentatiekwaliteit

```markdown
## Documentatie
Schrijf in Nederlands tenzij anders aangegeven.
Elk code-voorbeeld moet werkend zijn — geen pseudo-code.
Cross-link naar gerelateerde pagina's met relatieve paden.
Gebruik NOOIT absolute paden in cross-links.
```

---

## REVIEW.md: gebruikersconventie, niet GSD-native

Een veelvoorkomend misverstand: REVIEW.md wordt niet automatisch geladen door GSD. Het staat niet in de `files_to_read` van execute-phase. Het is geen onderdeel van de executieketen.

Dat maakt REVIEW.md niet nutteloos — het maakt het een ander soort instrument. REVIEW.md is een gebruikersconventie die je kunt activeren door er vanuit CLAUDE.md naar te verwijzen:

```markdown
# CLAUDE.md
Lees REVIEW.md voor projectspecifieke review-criteria voordat je code reviewt.
```

Door deze regel in CLAUDE.md op te nemen, wordt REVIEW.md effectief een extensie van CLAUDE.md. De agent leest CLAUDE.md (automatisch), ziet de instructie om REVIEW.md te lezen, en laadt het alsnog. Het verschil: CLAUDE.md is gegarandeerd geladen, REVIEW.md alleen als je het expliciet instrueert.

Wanneer gebruik je welk bestand?

| Bestand | Geladen door | Gebruik voor |
|---------|-------------|-------------|
| CLAUDE.md | GSD automatisch (execute-phase) | Harde regels die altijd gelden |
| REVIEW.md | Alleen via CLAUDE.md verwijzing | Aanvullende criteria voor specifieke taken |

De vuistregel: als een regel altijd moet gelden, zet het in CLAUDE.md. Als een regel alleen relevant is voor reviews of specifieke taken, zet het in REVIEW.md en verwijs ernaar.

---

## Kopieerbaar CLAUDE.md starter template

Een werkend startpunt voor je eigen project. Pas de secties aan naar je domein.

```markdown
# Project Regels

## Kwaliteit
STOP als een test faalt — fix eerst, schrijf dan verder.
Geen TODO comments in productie-code — maak een issue of fix het nu.
VERIFIEER dat elk nieuw bestand een bijbehorend testbestand heeft.

## Stijl
[Jouw projectspecifieke conventies hier]

## Review
Lees REVIEW.md voor aanvullende review-criteria.
```

---

## Zie ook

- [Wetenschappelijk Onderzoek](../05-niet-software/wetenschappelijk-onderzoek.md) — NSW-06 gates als bewezen voorbeeld van CLAUDE.md als kwaliteitsgate
- [Vastgelopen Fase Recovery](vastgelopen-fase-recovery.md) — wanneer agents ondanks CLAUDE.md regels toch gaps produceren (PAT-05)
