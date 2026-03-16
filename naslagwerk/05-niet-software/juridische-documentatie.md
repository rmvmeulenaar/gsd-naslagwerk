# NSW-05: Juridische Documentatie via GSD

> Walkthrough: van opdracht naar juridische documenten die kloppen — contracten, beleidsstukken, compliance-rapportages.
> GSD organiseert de structuur en dwingt bronverificatie af — de juridische beoordeling is altijd van een bevoegd persoon.

Zie [output-agnostisch-principe.md](output-agnostisch-principe.md) voor de volledige mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt die mapping concreet uit voor juridische documentatie.

---

## Scenario

Je wilt een of meerdere juridische documenten produceren: een verwerkersovereenkomst voor AVG-compliance, een set huisregels en patiëntinformatieformulieren voor een medische praktijk, of een compliance-rapportage voor een toezichthouder. Je weet wat er in de documenten moet staan — of je hebt een advocaat die je de kaders geeft — maar de structureerde uitwerking, de interne consistentie, en de bronverificatie kosten tijd.

GSD organiseert dit traject. Het structureert de documenten per sectie, forceert bronverificatie als harde gate, bewaakt de consistentie over documenten heen (gebruik dezelfde definitie van "persoonsgegevens" in elk document), en houdt voortgang bij. De juridische beoordeling en eindverantwoordelijkheid liggen altijd bij een bevoegd persoon — GSD is geen juridisch advies.

---

## De mapping: GSD-begrippen vertaald naar juridische documentatie

De volledige output-agnostische mapping staat in [output-agnostisch-principe.md](output-agnostisch-principe.md). De juridische-documentatie-specifieke kolom:

| GSD concept | Juridische documentatie |
|-------------|------------------------|
| Fase | Document type (contract, rapport, beleidsnotitie, formulier) |
| Plan | Sectie (definities, bepalingen, analyse, bijlagen) |
| Commit | Draft van de sectie |
| Test | Juridische review: nauwkeurigheid, volledigheid, bronverificatie, interne consistentie |
| Deploy | Indienen, publiceren, of ondertekenen |
| Milestone | Documentenpakket v1 — alle documenten klaar voor ondertekening of indiening |

De "test" in juridische documentatie is geen functionele test maar een precisiecheck: klopt elke verwijzing naar wetgeving? Is de definitie-sectie consistent over alle documenten? Zijn afkortingen consequent geïntroduceerd?

---

## Stap 1: Project initialiseren

```
/gsd:new-project
```

GSD stelt je vragen over het project. Voor juridische documentatie beantwoord je:

- **Welk juridisch domein?** AVG-compliance voor een medische praktijk met patiëntgegevens.
- **Welke documenten zijn er nodig?** Verwerkersovereenkomst, privacyverklaring, patiënttoestemmingsformulier, datalekprotocol.
- **Welke jurisdictie?** Nederland, met verwijzingen naar AVG (EU-verordening) en WGBO (nationale wet).
- **Welk precisieniveau?** Alle verwijzingen naar wetsartikelen moeten correct zijn en geverifieerd. Geen claims over juridische geldigheid zonder juridische toetsing.
- **Wat is milestone v1?** Vier documenten klaar voor interne review door een juridisch adviseur.

**Als je een bestaand template of kaderbrief hebt:**

```
/gsd:new-project --prd kaderbrief.md
```

GSD leidt de documentstructuur en requirements direct af uit het document.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**AVG-Compliance Documentenpakket — [Praktijknaam]**

| Artifact       | Location                    |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**4 fasen** | **18 requirements** | Ready to plan ✓
```

**Wat REQUIREMENTS.md er nu uitziet:**

```
REQ-01: Verwerkersovereenkomst dekt alle vereiste elementen conform AVG Art. 28
REQ-02: Privacyverklaring is geschreven in begrijpelijke taal conform AVG Art. 12-14
REQ-03: Alle verwijzingen naar wetsartikelen zijn correct en geverifieerd
REQ-04: Definities zijn consistent over alle vier documenten
REQ-05: Patiënttoestemmingsformulier voldoet aan WGBO Art. 450-452 eisen voor geïnformeerde toestemming
REQ-06: Datalekprotocol beschrijft de meldprocedure conform AVG Art. 33-34 (72-uur termijn)
...
```

**Wat ROADMAP.md er nu uitziet:**

```
Fase 1: Verwerkersovereenkomst (VOK)
Fase 2: Privacyverklaring
Fase 3: Patiënttoestemmingsformulier + Datalekprotocol
Fase 4: Consistentiecheck & Finale Review
```

---

## Stap 2: Nauwkeurigheidsregels instellen via CLAUDE.md

Voordat je `execute-phase` draait, stel je de kwaliteitsgates in. Dit is de meest kritische stap voor juridische documentatie: CLAUDE.md als harde kwaliteitsgate.

Voeg dit toe aan `.planning/CLAUDE.md`:

```markdown
## Juridische Documentatie Kwaliteitsregels

### Bronverificatie (harde gate)
Bij elke verwijzing naar wetgeving, jurisprudentie, of richtlijnen:
- VERIFIEER dat het wetsartikel bestaat en de correcte inhoud heeft
- NOTEER het volledige artikel-nummer: niet "AVG Art. 28" maar "Verordening (EU) 2016/679, Art. 28"
- MARKEER niet-geverifieerde verwijzingen met [VERIFICATIE VEREIST]
- GEBRUIK NOOIT geheugen als primaire bron voor wetteksten — verifieer altijd de actuele versie

### Definitie-consistentie
Bij het gebruik van juridische begrippen:
- CONTROLEER of dezelfde term in andere documenten van dit project identiek wordt gedefinieerd
- MARKEER inconsistenties als [DEFINITIE-CONFLICT: document X gebruikt andere formulering]
- GEBRUIK de definitielijst in REQUIREMENTS.md als authoritative source

### Precisielimieten
Bij onzekerheid over juridische geldigheid of interpretatie:
- SCHRIJF geen stellige juridische conclusies zonder disclaimer
- MARKEER interpretatie-kwesties als [JURIDISCHE TOETSING VEREIST]
- GSD genereert drafts voor juridische review — geen definitief juridisch advies
```

Deze regels zijn instructies aan Claude (de agent), niet aan jou. Elke agent die spawnt tijdens `execute-phase` leest CLAUDE.md automatisch — de gates zijn actief zonder dat je er verder aan hoeft te denken.

---

## Stap 3: Juridisch domein vastleggen via discuss-phase

```
/gsd:discuss-phase 1
```

Leg de juridische kaders vast als locked decisions:

- **Toepasselijk recht:** Welke wet(ten) zijn van toepassing? Welke artikelen zijn relevant?
- **Terminologie-keuzes:** Gebruik je "verwerkingsverantwoordelijke" (nl) of "controller" (en)? Consequent door alle documenten.
- **Scope-afbakening:** Welke verwerkingen zijn in scope? Welke zijn expliciet niet in scope?
- **Bronnen:** Welke bronnen zijn authoritative? (AP-richtlijnen, EDPB guidelines, NEN-normen?)

**Voorbeeld van locked decisions voor een medische praktijk:**

```
TERMINOLOGIE: Nederlandse AVG-terminologie (verwerkingsverantwoordelijke, niet "controller")
SCOPE: Alle verwerkingen van patiëntgegevens inclusief beeldmateriaal en lab-uitslagen
BRONNEN: AVG (2016/679), WGBO, AP-richtlijnen 2023, EDPB guidelines (meest recent)
PRECISIENIVEAU: Alle verwijzingen worden gemarkeerd [VERIFICATIE VEREIST] tenzij geverifieerd
```

---

## Stap 4: Onderzoek voor complexe bepalingen

```
/gsd:research-phase 1
```

Voor complexe juridische gebieden — wie zijn de relevante autoriteiten? wat zijn recente uitspraken? wat zeggen handhavingsbeslissingen? — is een research-fase waardevol. GSD spawnt research-agents die:

- Relevante AVG-artikelen ophalen en samenvatten
- Recente AP-handhavingsbeslissingen in de medische sector inventariseren
- EDPB-richtlijnen voor specifieke verwerkingen (bijv. biometrische gegevens, health data) in kaart brengen

**Resultaat:** RESEARCH.md voor fase 1 met een gestructureerd overzicht van relevante wetgeving, richtlijnen, en recente handhavingsprecedenten.

---

## Stap 5: Fase plannen

```
/gsd:plan-phase 1
```

De planner maakt PLAN.md bestanden aan voor de verwerkersovereenkomst. Taken zijn per sectie:

- "Schrijf definities-sectie VOK: verwerkingsverantwoordelijke, verwerker, persoonsgegevens, verwerking — conform AVG Art. 4"
- "Schrijf verplichtingen-sectie VOK: verwerker-verplichtingen conform AVG Art. 28 lid 3 (a)-(h)"
- "Schrijf sub-verwerker-bepaling: vereisten voor inschakeling sub-verwerkers conform AVG Art. 28 lid 2"
- "Schrijf beëindiging-sectie: wat gebeurt er met gegevens na afloop van overeenkomst?"

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 PLANNED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Fase 1: Verwerkersovereenkomst
5 plannen aangemaakt | 14 taken | Klaar voor executie
```

---

## Stap 6: Fase uitvoeren

```
/gsd:execute-phase 1
```

GSD spawnt executor-agents die de secties schrijven op basis van de locked decisions, de research, en de CLAUDE.md kwaliteitsregels.

**Wat er automatisch gebeurt door de CLAUDE.md gates:**

- Elke verwijzing naar een wetsartikel wordt gemarkeerd met `[VERIFICATIE VEREIST]` als de agent niet zeker is van de exacte tekst
- Als een begrip anders wordt gedefinieerd dan in eerdere documenten, verschijnt `[DEFINITIE-CONFLICT]`
- Interpretaties worden voorzien van `[JURIDISCHE TOETSING VEREIST]`

**Tussenstand — STATE.md na execute-phase 1:**

```
status: in_progress
stopped_at: Phase 1 complete — ready for verify
progress:
  total_phases: 4
  completed_phases: 1
  percent: 25
```

---

## Stap 7: Juridische review via verify-work

```
/gsd:verify-work 1
```

De verifier controleert de verwerkersovereenkomst aan de hand van de requirements. Voor juridische documentatie controleert de verifier:

- **Volledigheid conform wetgeving:** Zijn alle verplichte elementen van AVG Art. 28 aanwezig?
- **Bronverificatie-markers:** Zijn er `[VERIFICATIE VEREIST]`-markers? Die moeten worden opgepakt door de menselijke reviewer.
- **Definitie-consistentie:** Is "persoonsgegevens" consistent gedefinieerd door het hele document?
- **Precisie:** Zijn er vage formuleringen die in juridische tekst ontoelaatbaar zijn? ("zo spoedig mogelijk" zonder termijn, "adequaat beveiligd" zonder specificatie)

**Voorbeeld van een gap-rapport:**

```
GAP gevonden in REQ-01:
Verwerkersovereenkomst mist de beveiligingsmaatregelen-sectie conform AVG Art. 28 lid 3 (c).
→ Voeg toe: sectie met technische en organisatorische beveiligingsmaatregelen.

AANDACHT: 3 verwijzingen zijn gemarkeerd [VERIFICATIE VEREIST].
→ Menselijke review vereist voor deze passages voordat het document definitief is.
```

---

## Stap 8: Consistentiecheck over alle documenten (fase 4)

```
/gsd:discuss-phase 4
```

De laatste fase is een cross-document consistentiecheck. Beschrijf in `discuss-phase`:

- Welke definities moeten identiek zijn in alle vier documenten?
- Zijn er verwijzingen tussen documenten? (bijv. "zie ook de privacyverklaring")
- Welke bepalingen moeten consistent zijn? (dezelfde retentietermijnen overal)

```
/gsd:plan-phase 4
/gsd:execute-phase 4
```

Taken voor fase 4:

- "Controleer alle definities over de vier documenten — maak een definitie-overzicht en vlag inconsistenties"
- "Controleer retentietermijnen: zijn dezelfde termijnen gehanteerd in VOK, privacyverklaring, en datalekprotocol?"
- "Controleer interne verwijzingen: zijn alle verwijzingen naar andere documenten correct?"

```
/gsd:verify-work 4
```

De verifier doet de finale cross-document check. Als alle requirements groen zijn:

```
/gsd:audit-milestone
/gsd:complete-milestone
```

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AVG Documentenpakket v1 — [Praktijknaam]

18/18 requirements gedekt
4/4 fasen compleet
Git tag: avg-documentenpakket-v1
Openstaande [VERIFICATIE VEREIST] markers: 0
```

---

## Variaties en randgevallen

### Bestaande juridische documenten updaten

Je hebt documenten uit 2020 die moeten worden bijgewerkt vanwege wetswijzigingen of nieuwe handhavingsprecedenten. Dit is een brownfield-situatie.

Aanpak:

1. Maak een inventarisatie van de te updaten secties
2. Start met `new-project --prd bestaande-documenten-inventarisatie.md`
3. GSD maakt requirements aan voor de te updaten onderdelen
4. Fase 1 wordt "Inventarisatie van verouderde passages" — de agent markeert alles dat aan de hand van de research-fase verouderd is

### Tijdgevoelige compliance-deadlines

Wil je bepaalde documenten prioriteren boven andere? Gebruik `insert-phase`:

```
/gsd:insert-phase 1 "Urgent: Datalekprotocol (deadline AP-inspectie)"
```

De datalekprotocol-fase komt dan als fase 1.1 vóór de verwerkersovereenkomst. GSD herplant de roadmap zonder bestaande nummering te verstoren.

### Documenten in meerdere talen

Een internationaal bedrijf heeft documenten nodig in het Nederlands en Engels. GSD behandelt dit als twee fasen: de Nederlandse versie als fase 1, de Engelse vertaling en lokalisatie als fase 2.

Beschrijf in `discuss-phase 2` dat dit een vertaling is, niet een vertolking: "Alle juridische bepalingen moeten inhoudelijk equivalent zijn aan fase 1, niet opnieuw geïnterpreteerd."

### Compliance voor specifieke sectoren

Medische sector (WGBO, IGJ-toezicht), financiële sector (Wft, DNB/AFM), of onderwijs (AVG + specifieke KB's)? Elke sector heeft eigen bronnen.

De CLAUDE.md bronverificatie-gate is aanpasbaar:

```markdown
### Sector-specifieke bronnen (medisch)
AUTHORITATIVE BRONNEN: AVG (2016/679), WGBO, Wet BIG, IGJ-handhavingskader 2024, KNMG-richtlijnen
VEROUDERD: Oudere IGJ-circulaires vóór 2023 — markeer als [CONTROLEER ACTUALITEIT]
```

---

## CLAUDE.md tips: bronverificatie als harde gate

Het meest kritische verschil tussen juridische documentatie en andere documenten is het risico van een foutieve wetsverwijzing: als je schrijft "conform Art. 28 lid 4" terwijl de relevante bepaling in lid 3 staat, is het document incorrect. CLAUDE.md als gate dwingt dit af.

Het volledige template voor wetenschappelijk onderzoek in [wetenschappelijk-onderzoek.md](wetenschappelijk-onderzoek.md) bevat vergelijkbare gates die ook voor juridische documentatie toepasbaar zijn. De kern:

1. **Verifieer altijd, gebruik nooit geheugen als primaire bron voor wetteksten** — wetsartikelen worden regelmatig gewijzigd; alleen de actuele gepubliceerde tekst is authoritative.
2. **Markeer onzekerheid expliciet** — `[VERIFICATIE VEREIST]` is nuttig, niet zwak. Het geeft de menselijke reviewer een checklist.
3. **Definitie-consistentie is niet optioneel** — als "persoonsgegevens" in document 1 en document 2 anders wordt omschreven, is een van beide fout of is er een ambiguïteit die in rechtszaal problemen geeft.

---

## Wat GSD doet en wat jij doet

**GSD organiseert:**
- De documentstructuur: secties, bepalingen, bijlagen in logische volgorde
- De bronverificatie-gates: onzekere verwijzingen worden gemarkeerd, niet stilletjes overgeslagen
- De definitie-consistentie: één definitie overal, gecontroleerd door de verifier
- De voortgang: welk percentage van de documenten is geschreven, gereviewd, klaar

**Jij en de juridisch adviseur bepalen:**
- De inhoudelijke juridische keuzes: welke bepalingen, welke scope, welke beschermingsomvang
- De finale toetsing: de `[VERIFICATIE VEREIST]`-markers worden door een bevoegd persoon afgehandeld
- De ondertekening en indiening: GSD maakt de documenten gereed, jij bepaalt wanneer en hoe ze in werking treden

GSD is een structuurlaag en een precisie-gate. Het zorgt dat de documenten intern consistent zijn, dat alle vereiste elementen aanwezig zijn, en dat bronverificatie niet wordt overgeslagen. De juridische beoordeling — wat de bepalingen betekenen en of ze adequaat zijn — is altijd van een bevoegd persoon.

---

## Zie ook

- [output-agnostisch-principe.md](output-agnostisch-principe.md) — de volledige mapping tabel en het principe uitgelegd
- [wetenschappelijk-onderzoek.md](wetenschappelijk-onderzoek.md) — volledige uitwerking van CLAUDE.md gates inclusief copy-paste template
- [businessplan.md](businessplan.md) — vergelijkbare aanpak voor data-integriteit in businessplannen
- [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — hoe GSD commando's intern werken
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — alle commando's met parameters en voorbeelden
