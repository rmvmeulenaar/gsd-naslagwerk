# NSW-06: Wetenschappelijk Onderzoek via GSD

> Het krachtigste niet-software patroon: automatische kwaliteitscontrole via CLAUDE.md.
> Drie harde gates dwingen data-integriteit, referentie-verificatie en conclusie-validatie af — zonder dat je er zelf aan hoeft te denken.

Zie [output-agnostisch-principe.md](output-agnostisch-principe.md) voor de mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt dat principe concreet uit voor wetenschappelijk onderzoek, met een mechanisme dat nergens anders in de GSD-documentatie staat: CLAUDE.md als automatische kwaliteitsgate.

---

## Scenario

Je wilt een wetenschappelijk paper schrijven. De levenscyclus is bekend: hypothese formuleren, literatuur doorzoeken, data verzamelen, analyseren, conclusies trekken, schrijven, indienen. Het probleem is niet de structuur — dat weet je al. Het probleem is kwaliteitscontrole op schaal.

Wanneer meerdere agents samen aan een paper werken, sluipt er van alles in: niet-bestaande referenties, conclusies die verder gaan dan de data toelaat, kwantitatieve claims zonder vermelding van n. In software los je dit op met tests en linting. In wetenschap heb je iets anders nodig: regels die elke agent leest voordat hij iets doet.

Dat is precies wat CLAUDE.md is.

---

## De domein-mapping

| GSD concept | Wetenschappelijk paper |
|-------------|----------------------|
| Fase | Onderzoeksfase (literatuur, data, analyse, schrijven) |
| Plan | Subsectie (methode, resultaten, discussie, inleiding) |
| Commit | Data snapshot of draft-versie |
| Test | Data-integriteitscheck + referentie-verificatie |
| Deploy | Indiening bij journal of preprint server |
| Milestone | Paper v1 compleet (klaar voor indiening) |

---

## De drie harde gates

Dit is het kernstuk van dit scenario — en het meest unieke deel van het hele naslagwerk.

De drie gates zijn instructies aan Claude. Niet aan jou. Ze staan in CLAUDE.md en worden gelezen door elke agent die GSD spawnt: de researcher, de executor, de verifier. Je hoeft er niet aan te denken; de gates zijn automatisch actief zodra ze in CLAUDE.md staan.

---

### Gate 1 — Data Integriteit

**Waarom deze gate bestaat:** Conclusies zijn alleen zo goed als de data die ze onderbouwt. Als ruwe data niet beschikbaar is als bestand, bestaat het niet. Als resultaten niet reproduceerbaar zijn, zijn ze niet verifieerbaar. Gate 1 dwingt af dat agents stoppen en opheldering vragen voordat ze conclusies trekken.

**Copy-paste dit blok naar je CLAUDE.md:**

```markdown
## Wetenschappelijke Data Integriteit

Voordat je conclusies trekt uit data:
- STOP als ruwe data niet beschikbaar is als bestand (JSON/CSV/tsv) — vraag het op
- STOP als resultaten niet reproduceerbaar zijn — documenteer hoe ze gegenereerd zijn
- VERMELD altijd n en de bijbehorende beperkingen bij kwantitatieve claims
```

**Hoe het werkt:** Elke executor-agent leest CLAUDE.md als onderdeel van zijn context (via `files_to_read` in de execute-phase workflow). Als een agent een conclusie wil schrijven op basis van data die niet als bestand beschikbaar is, raakt hij de STOP-instructie. De agent stopt, rapporteert wat ontbreekt, en vraagt het op — in plaats van door te gaan met onzekere data.

---

### Gate 2 — Referentie Verificatie

**Waarom deze gate bestaat:** Ghost references zijn een structureel probleem wanneer agents uit trainingsdata putten. Claude weet veel — maar trainingsdata is geen geverifieerde bibliografische bron. Gate 2 verbiedt het gebruik van trainingsdata als primaire bron voor wetenschappelijke claims en verplicht live verificatie via WebSearch.

**Copy-paste dit blok naar je CLAUDE.md:**

```markdown
## Referentie Verificatie

Bij elke wetenschappelijke claim met een bron:
- VERIFIEER elke referentie bestaat via WebSearch of Context7 voordat je hem opneemt
- MARKEER niet-geverifieerde claims met [ONBEVESTIGD] en noteer waarom
- GEBRUIK NOOIT trainingsdata als primaire bron voor wetenschappelijke feiten — verifieer altijd
- Ghost references zijn verboden: bibliografie bevat ALLEEN bronnen die in de tekst voorkomen
```

**Hoe het werkt:** Telkens als een agent een referentie wil opnemen, triggert de VERIFIEER-instructie. De agent doet een WebSearch op de titel of DOI, controleert of de bron bestaat en correct geattribueerd is, en neemt hem alleen op als hij geverifieerd is. Claims die niet geverifieerd kunnen worden, krijgen het label [ONBEVESTIGD] — zodat de lezer weet welke claims extra review nodig hebben.

---

### Gate 3 — Conclusie Validatie

**Waarom deze gate bestaat:** Correlatie is geen causaliteit. Dit is het meest voorkomende kwaliteitsprobleem in wetenschappelijke communicatie, ook bij agents. Gate 3 dwingt af dat elke conclusie expliciet onderbouwd wordt door data, en dat het onderscheid correlatie/causaliteit benoemd wordt in de tekst.

**Copy-paste dit blok naar je CLAUDE.md:**

```markdown
## Conclusie Validatie

Voordat je conclusies formuleert:
- Toets elke conclusie: welke data onderbouwt dit precies?
- Onderscheid correlatie en causaliteit expliciet in de tekst
- Documenteer beperkingen van het onderzoek voor elke kwantitatieve claim
- Een onafhankelijke agent reviewt de conclusies — nooit self-review
```

**Hoe het werkt:** De "toets elke conclusie" instructie dwingt een agent om terug te verwijzen naar de data voordat hij een conclusie formuleert. De "nooit self-review" instructie zorgt dat de conclusie-sectie door een andere agent gereviewd wordt dan de schrijver — consistent met het vier-ogen principe in de GSD-architectuur.

---

## Waarom CLAUDE.md automatisch werkt

Dit mechanisme is de reden waarom dit scenario zo krachtig is — en waarom het anders werkt dan andere kwaliteitscontroles.

Elke keer dat GSD een agent spawnt via `execute-phase`, laadt de workflow een `files_to_read` lijst. CLAUDE.md staat altijd in deze lijst. Het is geen optionele context — het is verplichte instructielading. Dit betekent dat elke agent, bij elke taak, bij elke fase, de drie gates leest voordat hij aan het werk gaat.

Vergelijk dit met een alternatieve aanpak: gates als aparte verificatie-stap aan het einde. Dat werkt als correctie achteraf. CLAUDE.md-gates werken als preventie vooraf. Een agent die Gate 2 leest voordat hij een referentie opneemt, gaat de referentie verifiëren. Een agent die Gate 2 leest nadat hij al geschreven heeft, moet alles achteraf controleren.

Het principe is gelijk aan wat je al kent van software: lint-regels die draaien tijdens het typen zijn effectiever dan lint-regels die draaien bij de commit. De gate zit in de kritieke weg, niet aan het einde.

Voor meer over CLAUDE.md als stuurinstrument in GSD-agents: zie [../01-architectuur/hooks.md](../01-architectuur/hooks.md). Voor het principe achter domein-specifieke kwaliteitsregels in CLAUDE.md: zie [output-agnostisch-principe.md](output-agnostisch-principe.md).

---

## Volledige walkthrough: van hypothese tot paper

### Stap 0: Kopieer de drie gates naar je CLAUDE.md

Voordat je GSD opstart, zet je de drie CLAUDE.md blokken in het CLAUDE.md-bestand in je projectdirectory. Als dat bestand niet bestaat, maak je het aan. Dit is de enige handmatige stap — daarna werken de gates automatisch.

```
# CLAUDE.md in je projectdirectory

## Wetenschappelijke Data Integriteit
[Gate 1 blok]

## Referentie Verificatie
[Gate 2 blok]

## Conclusie Validatie
[Gate 3 blok]
```

---

### Stap 1: Project initialiseren

```
/gsd:new-project
```

GSD stelt je vragen over het onderzoek:

- **Wat is de onderzoeksvraag?** Formuleer je hypothese zo specifiek mogelijk.
- **Wat is de methode?** Literatuurstudie, experimenteel, observationeel, meta-analyse?
- **Wat is de verwachte output?** Paper, rapport, preprint, intern document?
- **Wanneer is het klaar?** Definieer paper v1: alle secties geschreven en intern geverifieerd.

GSD verwerkt de input en maakt REQUIREMENTS.md, ROADMAP.md en PROJECT.md aan. De requirements beschrijven wat het paper moet bevatten, niet software-features.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Jouw onderzoekstitel]**

| Artifact       | Location                    |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**4 fasen** | **[N] requirements** | Ready to plan ✓
```

**Wat REQUIREMENTS.md er nu uitziet:**

Voor een paper zijn requirements geen software-features, maar inhoudelijke eisen:

```
REQ-01: Inleiding beschrijft de onderzoeksvraag en context
REQ-02: Literatuursectie dekt de relevante bestaande studies (min. 15 geverifieerde bronnen)
REQ-03: Methode-sectie is reproduceerbaar gedocumenteerd
REQ-04: Resultaten-sectie bevat ruwe data als bijlage (JSON/CSV)
REQ-05: Discussie onderscheidt expliciet correlatie van causaliteit
REQ-06: Conclusie is onderbouwd door data uit REQ-04
REQ-07: Bibliografie bevat alleen bronnen die in de tekst voorkomen
```

**Wat ROADMAP.md er nu uitziet:**

```
Fase 1: Literatuurstudie — bestaande kennis en theoretisch kader
Fase 2: Data en methode — verzameling, verwerking, documentatie
Fase 3: Analyse en resultaten — interpretatie, tabellen, figuren
Fase 4: Schrijven en afronding — paper schrijven, review, indiening
```

---

### Stap 2: Literatuurstudie (Fase 1)

```
/gsd:discuss-phase 1
```

Leg je zoekcriteria en afbakening vast: welke databases, welke jaren, welke termen. GSD slaat dit op als locked decisions die de research-agent moet volgen.

```
/gsd:research-phase 1
```

GSD spawnt parallelle research-agents die literatuur verzamelen. **Gate 2 is al actief**: elke agent leest de Referentie Verificatie gate en verifieert elke gevonden bron via WebSearch voordat hij hem opneemt. Bronnen die niet geverifieerd kunnen worden, worden gemarkeerd als [ONBEVESTIGD].

```
/gsd:plan-phase 1
/gsd:execute-phase 1
```

De executor-agents schrijven de literatuursectie. Gate 2 zorgt dat de bibliografie alleen geverifieerde bronnen bevat.

```
/gsd:verify-work 1
```

De verifier controleert of alle requirements gedekt zijn. Gate 3 (Conclusie Validatie) is actief: als de literatuursectie al conclusies bevat, dwingt de gate af dat die conclusies onderbouwd zijn door de geciteerde bronnen.

---

### Stap 3: Data en methode (Fase 2)

```
/gsd:discuss-phase 2
```

Leg de dataverzamelingsmethode vast: hoe wordt data gegenereerd, welk formaat, hoe wordt reproducibilitiet geborgd?

```
/gsd:plan-phase 2
/gsd:execute-phase 2
```

Gate 1 (Data Integriteit) is actief. Als een executor-agent data wil verwerken die niet als bestand beschikbaar is, stopt hij en vraagt hij om het bestand. Data-snapshots worden opgeslagen als JSON/CSV-bijlagen.

**Tussenstand — STATE.md na execute-phase 2:**

```
status: in_progress
stopped_at: Phase 2 complete — ready for verify
progress:
  total_phases: 4
  completed_phases: 2
  percent: 50
```

---

### Stap 4: Analyse en resultaten (Fase 3)

```
/gsd:plan-phase 3
/gsd:execute-phase 3
```

Gate 1 zorgt dat kwantitatieve claims altijd n vermelden. Gate 3 dwingt af dat resultaten-secties correlatie en causaliteit expliciet benoemen. Als een agent schrijft "X veroorzaakt Y" op basis van observationele data, triggert de gate een correctie naar "X correleert met Y (r=..., n=...)".

---

### Stap 5: Schrijven en afronding (Fase 4)

```
/gsd:discuss-phase 4
```

Leg de schrijfinstructies vast: tijdschrift, richtlijnen, doelgroep, toon.

```
/gsd:plan-phase 4
/gsd:execute-phase 4
```

De schrijf-agents produceren de volledige paper. Alle drie gates zijn actief:

- Gate 1: Data-claims zijn herleidbaar naar bijlagen
- Gate 2: Elke referentie in de tekst staat ook in de bibliografie, en omgekeerd
- Gate 3: De conclusie is onderbouwd, beperkingen zijn gedocumenteerd, een andere agent heeft gereviewd

```
/gsd:verify-work 4
```

De verifier controleert alle requirements. Bij gaps: `plan-phase 4 --gaps` → `execute-phase 4 --gaps-only`.

---

### Stap 6: Milestone afsluiten

```
/gsd:audit-milestone
```

GSD controleert of alle requirements gedekt zijn: alle secties aanwezig, bibliografie compleet, data als bijlagen opgeslagen, conclusies onderbouwd.

```
/gsd:complete-milestone
```

Paper v1 is formeel afgesloten. GSD tagt het punt in git en schrijft een milestone-samenvatting.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Paper v1 — [Jouw onderzoekstitel]

[N]/[N] requirements gedekt
4/4 fasen compleet
Git tag: paper-v1
```

---

## Variaties

### Systematische review

Bij een systematische review is de fasering anders: PRISMA-protocol als Fase 1, inclusie/exclusiecriteria als Fase 2, data-extractie als Fase 3, synthese en meta-analyse als Fase 4. De drie gates zijn identiek van toepassing — Gate 1 is extra kritisch omdat data-extractie reproduceerbaar gedocumenteerd moet zijn.

### Experimenteel onderzoek

Bij experimenteel onderzoek voeg je een aparte data-fase toe voor de ruwe experimentdata. Gate 1 dwingt af dat alle metingen als CSV/JSON worden opgeslagen met een beschrijving van de meetmethode. Dit maakt het experiment reproduceerbaar zonder dat de lezer de agent hoeft te vertrouwen — het is in de bestanden.

### Gebruik met bestaande data

Als je al een dataset hebt, gebruik dan `--prd` bij `new-project` met een beschrijving van de dataset en hypothese:

```
/gsd:new-project --prd research-brief.md
```

GSD slaat de interactieve vragenronde over en leidt de requirements en roadmap direct af uit je brief.

---

## Zie ook

- [output-agnostisch-principe.md](output-agnostisch-principe.md) — het principe achter domein-specifieke mapping en CLAUDE.md als kwaliteitsgate
- [../recepten/wetenschappelijk-paper.md](../recepten/wetenschappelijk-paper.md) — de beknopte procedure voor als je de walkthrough al kent
- [../01-architectuur/hooks.md](../01-architectuur/hooks.md) — CLAUDE.md als stuurinstrument en het SessionStart mechanisme
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — alle commando's met parameters en voorbeelden
