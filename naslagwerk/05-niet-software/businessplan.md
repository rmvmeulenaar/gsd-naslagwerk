# NSW-04: Businessplan via GSD

> Walkthrough: van businessidee naar een gedocumenteerd businessplan of investeerdersdeck met marktanalyse, financiële projecties, en strategie.
> GSD organiseert het proces en bewaakt data-onderbouwing — jij bepaalt de visie en de aannames.

Zie [output-agnostisch-principe.md](output-agnostisch-principe.md) voor de volledige mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt die mapping concreet uit voor het schrijven van een businessplan.

---

## Scenario

Je wilt een businessplan schrijven voor een nieuwe onderneming, een nieuwe vestiging, of een investeerdersdeck voor funding. Je weet wat je wilt bouwen, maar de gestructureerde uitwerking ontbreekt: geen marktanalyse, geen financiële projecties, geen helder narratief voor externe partijen.

GSD organiseert dit traject. Het structureert de secties, bewaakt de data-onderbouwing (geen claim zonder bewijs), houdt de voortgang bij, en forceert verificatie voor je het document deelt. De inhoud — het businessmodel, de aannames, de strategie — bepaal jij op basis van jouw domeinkennis.

---

## De mapping: GSD-begrippen vertaald naar businessplan

De volledige output-agnostische mapping staat in [output-agnostisch-principe.md](output-agnostisch-principe.md). De businessplan-specifieke kolom:

| GSD concept | Businessplan |
|-------------|-------------|
| Fase | Sectie (marktanalyse, financiën, strategie, operations) |
| Plan | Subsectie (TAM/SAM/SOM, revenue model, kostenstructuur) |
| Commit | Draft van de subsectie |
| Test | Data-onderbouwing check: elke claim heeft een bron |
| Deploy | Presentatie aan stakeholders, investeerders, of bank |
| Milestone | Businessplan v1 compleet en geverifieerd |

De "test" in een businessplan is geen unit test — het is een kritische review van de data-onderbouwing. Elke projectie heeft een aanname, elke marktclaim heeft een bron, elke financiële aanname is transparant.

---

## Stap 1: Project initialiseren

```
/gsd:new-project
```

GSD stelt je vragen over het project. Voor een businessplan beantwoord je:

- **Wat is het businessmodel?** Een longevity clinic: gepersonaliseerde preventieve gezondheidszorg op basis van biomerkers.
- **Wie is de doelgroep?** Professionals van 35-55 jaar die proactief willen investeren in hun gezondheid.
- **Wat is het probleem dat je oplost?** Reguliere zorg is reactief; er is geen gestructureerd aanbod voor preventieve biomerker-monitoring buiten ziekenhuiscontext.
- **Wie zijn de stakeholders voor dit document?** Private investeerders en een bankfinancier voor pand en apparatuur.
- **Wat is milestone v1?** Een volledig businessplan van 25-30 pagina's met financiële projecties voor 5 jaar, klaar voor pitchpresentatie.

**Als je al een pitch deck of memo hebt:** gebruik de `--prd` flag:

```
/gsd:new-project --prd pitch-memo.md
```

GSD leidt de vereiste secties en requirements direct af uit het document.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Radiance Longevity Clinic — Businessplan v1**

| Artifact       | Location                    |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**5 fasen** | **20 requirements** | Ready to plan ✓
```

**Wat REQUIREMENTS.md er nu uitziet:**

```
REQ-01: Executive summary beschrijft het probleem, de oplossing, en de business opportunity in max 1 pagina
REQ-02: Marktanalyse toont TAM, SAM, SOM met verifieerbare bronnen
REQ-03: Concurrentieanalyse beschrijft minimaal 5 directe en indirecte concurrenten
REQ-04: Revenue model is uitgewerkt met prijs per behandeling, conversieratio's, en gemiddelde omzet per klant
REQ-05: Financiële projecties bevatten P&L, cashflow, en break-even analyse voor 5 jaar
REQ-06: Alle financiële aannames zijn expliciet gedocumenteerd en onderbouwd
...
```

**Wat ROADMAP.md er nu uitziet:**

```
Fase 1: Executive Summary & Probleemanalyse
Fase 2: Markt & Concurrenten
Fase 3: Businessmodel & Revenue
Fase 4: Financiën & Projecties
Fase 5: Strategie, Operations & Appendices
```

---

## Stap 2: Aannames en financiële kaders vastleggen

```
/gsd:discuss-phase 1
```

`discuss-phase` is hier cruciaal: dit is het moment waar je de fundamentele aannames van je businessplan vastlegt als locked decisions. Investeerders kijken altijd naar aannames — maak ze expliciet.

- **Prijsstrategie:** Wat zijn de vaste en variabele kosten? Welke marges zijn realistisch voor het segment?
- **Groei-aannames:** Verwacht je 50 of 500 klanten in jaar 1? Hoe realistisch is die aanname gezien concurrentie en markt?
- **Kapitaalbehoefte:** Hoeveel funding zoek je? Voor wat? Over welke horizon?
- **Key constraints:** Afhankelijkheid van één pand, één sleutelpersoon, licenties die tijd kosten?

GSD slaat deze aannames op als locked decisions. De planner is verplicht ze te respecteren en de verifier controleert of elke projectie consistent is met de vastgelegde aannames.

```
/gsd:discuss-phase 2
```

Voor fase 2 (markt & concurrenten) kun je een aparte `discuss-phase` doen:

- Welke marktdatabronnen zijn beschikbaar en betrouwbaar?
- Welke concurrenten zijn relevant om te analyseren?
- Hoe definieer je de marktgrens? (Nederland, DACH-regio, Benelux?)

---

## Stap 3: Onderzoek en planning

```
/gsd:research-phase 2
```

Voor de markt- en concurrenten-sectie is een research-fase waardevol. GSD spawnt research-agents die:

- Marktdata ophalen voor de longevity/preventieve zorgmarkt
- Concurrenten inventariseren (clinics, online platformen, diagnostische services)
- Regulatoire context in kaart brengen (BIG-register, zorgwet, vergoedingen)

De resultaten worden opgeslagen in RESEARCH.md voor die fase — de planner gebruikt dit als basis voor de taken.

```
/gsd:plan-phase 2
```

De planner maakt PLAN.md bestanden aan. Voor de marktanalysefase beschrijft elk plan een concrete deliverable:

- "Schrijf TAM/SAM/SOM-sectie — met bronvermelding, marktgrootte Nederland, preventieve zorgmarkt"
- "Schrijf concurrentieanalyse — 5 concurrenten, tabel met propositie/prijs/doelgroep/zwakheden"
- "Schrijf SWOT-analyse op basis van marktonderzoek en locked decisions"

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 2 PLANNED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Fase 2: Markt & Concurrenten
4 plannen aangemaakt | 11 taken | Klaar voor executie
```

---

## Stap 4: Fase uitvoeren en data-onderbouwing bewaken

```
/gsd:execute-phase 2
```

GSD spawnt executor-agents die de plannen uitvoeren. Voor de marktanalysefase betekent dit:

- Agent schrijft de TAM/SAM/SOM-sectie op basis van research en locked decisions
- Agent schrijft de concurrentieanalyse op basis van aangeleverde of opgezochte informatie
- Elke sectie wordt als "commit" (draft-versie) bewaard

**De data-onderbouwing is hier kritisch.** Gebruik CLAUDE.md om dit automatisch af te dwingen:

```markdown
## Businessplan Kwaliteitsregels

### Data-integriteit
Voordat je een claim schrijft over marktgrootte, concurrenten, of financiën:
- STOP als de claim niet onderbouwd kan worden met een verifieerbare bron — noteer [BRON NODIG]
- VERMELD altijd de aanname die achter een projectie zit
- GEBRUIK NOOIT vage formuleringen zoals "de markt groeit snel" zonder getal en bron

### Aannameconsistentie
Bij elke financiële projectie:
- Controleer of de aanname consistent is met de locked decisions in dit project
- Documenteer afwijkingen expliciet als "[AANNAME GEWIJZIGD]" met reden
```

Voeg deze regels toe aan `.planning/CLAUDE.md` voordat je `execute-phase` draait. GSD laadt CLAUDE.md automatisch voor elke agent — de gates zijn actief zonder dat je er verder aan hoeft te denken.

**Tussenstand — STATE.md na execute-phase 2:**

```
status: in_progress
stopped_at: Phase 2 complete — ready for verify
progress:
  total_phases: 5
  completed_phases: 2
  percent: 40
```

---

## Stap 5: Data-onderbouwing verifiëren

```
/gsd:verify-work 2
```

De verifier controleert de markt- en concurrentensectie aan de hand van de requirements. Specifiek voor een businessplan checkt de verifier:

- **Bronverificatie**: Elke marktclaim heeft een bron. `[BRON NODIG]`-markeringen worden als gaps gerapporteerd.
- **Aanname-explicietheid**: Zijn alle aannames die de SWOT-conclusies onderbouwen beschreven?
- **Consistentie**: Sluit de marktdefinitie in de TAM-berekening aan op de doelgroepbeschrijving in de executive summary?
- **Concurrentie-dekking**: Zijn de 5 vereiste concurrenten beschreven conform REQ-03?

Als de verifier gaps vindt:

```
GAP gevonden in REQ-02:
TAM-berekening gebruikt "€2.3 miljard preventieve zorgmarkt" zonder bronvermelding.
→ Voeg toe: verifieerbare bron (CBS, Vektis, of sector-rapport) voor dit cijfer.
```

---

## Stap 6: Financiële projecties (fase 4)

```
/gsd:discuss-phase 4
```

De financiële fase vereist de meest expliciete locked decisions. Leg vast:

- **Revenue-aannames:** Prijs per behandeling, volume per maand in jaar 1/3/5, verwachte churn
- **Kostenstructuur:** Vaste lasten (huur, personeel), variabele lasten (verbruiksmateriaal, labs)
- **Investeringen:** Initiële apparatuurkosten, verbouwing, marketing in jaar 1
- **Scenario's:** Welke scenario's wil je doorrekenen? (pessimistisch/realistisch/optimistisch)

```
/gsd:plan-phase 4
/gsd:execute-phase 4
```

Taken voor fase 4:

- "Maak P&L-projectie voor 5 jaar op basis van revenue-aannames en locked decisions"
- "Bereken break-even punt: op basis van fixed costs en variable margin"
- "Schrijf aanname-bijlage: elk getal in de financiën heeft een documenteerde aanname"

```
/gsd:verify-work 4
```

De verifier checkt expliciet: heeft elke financiële cel een documenteerde aanname? Zijn alle aannames consistent met de locked decisions? Als een aanname is gewijzigd ten opzichte van de locked decisions, is dat dan expliciet verantwoord?

---

## Stap 7: Investeerdersdeck (variatie op milestone v1)

Als je naast het businessplan ook een investeerdersdeck wilt, kun je dit toevoegen als fase 5.1 via:

```
/gsd:insert-phase 5 "Investeerdersdeck — 12 slides op basis van businessplan"
```

De deck-taken zijn afleidingen van het businessplan:

- "Schrijf executive summary-slide op basis van businessplan sectie 1"
- "Maak financiële highlights-slide: 3 kerngetallen uit projecties"
- "Schrijf propositie-slide: probleem → oplossing → onderscheidend vermogen"

De verifier controleert of de deck consistent is met het onderliggende businessplan — geen cijfer in de deck dat afwijkt van de projecties in het businessplan.

---

## Stap 8: Milestone afsluiten

```
/gsd:audit-milestone
```

GSD controleert of alle 20 requirements gedekt zijn. Voor het businessplan: is elke sectie geschreven? Zijn alle claims onderbouwd? Is de aanname-bijlage compleet?

```
/gsd:complete-milestone
```

GSD sluit businessplan v1 formeel af, maakt een git-tag, en schrijft een milestone-samenvatting.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Businessplan v1 — Radiance Longevity Clinic

20/20 requirements gedekt
5/5 fasen compleet
Git tag: businessplan-v1
```

---

## Variaties en randgevallen

### Iteratie op basis van investeerdersfeedback

Na een eerste pitch ontvang je feedback: "De marktgrootte overtuigt niet" of "De personeelskosten zijn te laag ingeschat". Start een nieuwe milestone:

```
/gsd:new-milestone
```

De vorige versie is gearchiveerd maar blijft beschikbaar als referentie. Beschrijf in `discuss-phase 1` welke onderdelen herzien worden op basis van de feedback, zodat de planner alleen de relevante secties herplant.

### Businessplan voor meerdere scenario's

Wil je een pessimistisch/realistisch/optimistisch scenario expliciet doorrekenen? Voeg een aparte fase toe:

```
/gsd:add-phase "Scenario-analyse"
```

Beschrijf in `discuss-phase` de drie scenario's met hun specifieke aannames. De agents schrijven drie varianten van de financiële projecties; de verifier controleert of de scenario's intern consistent zijn.

### Bestaand businessplan updaten

Je hebt een businessplan uit 2023 dat geüpdatet moet worden met nieuwe marktdata en herziene aannames. Dit is een brownfield-situatie. Aanpak:

1. Maak een inventarisatie van wat al werkt en wat verouderd is
2. Start met `new-project --prd bestaand-businessplan.md`
3. GSD analyseert het document en maakt requirements aan voor de te updaten secties
4. Fase 1 wordt "Inventarisatie & Update-agenda" in plaats van schrijven van scratch

---

## CLAUDE.md tip: data-integriteit gates

De krachtigste feature voor businessplannen is CLAUDE.md als kwaliteitsgate. Dezelfde aanpak die voor wetenschappelijk onderzoek gebruikt wordt (zie [wetenschappelijk-onderzoek.md](wetenschappelijk-onderzoek.md) voor het volledige template), is toepasbaar op businessplannen.

Concrete regels die je kunt toevoegen:

```markdown
## Businessplan Kwaliteitsregels

### Claim-verificatie
Bij elke claim over markt, concurrenten, of externe data:
- STOP als de claim niet onderbouwd is — markeer met [BRON NODIG]
- VERIFIEER of de bron beschikbaar en actueel is (niet ouder dan 3 jaar)
- GEBRUIK NOOIT training-geheugen als primaire bron voor marktcijfers

### Financiële consistentie
Bij elke projectie of berekening:
- DOCUMENTEER de aanname die achter elk getal zit
- CONTROLEER of de aanname consistent is met de locked decisions
- MARKEER aannameveranderingen expliciet als [AANNAME GEWIJZIGD: reden]

### Conclusie-validatie
Voordat je een conclusie formuleert over de business opportunity:
- Welke data onderbouwt deze conclusie precies?
- Is dit een feit of een aanname? Benoem het expliciet.
```

---

## Wat GSD doet en wat jij doet

**GSD organiseert:**
- De documentstructuur: secties, subsecties, volgorde
- De voortgang: welk percentage is geschreven en geverifieerd
- De data-onderbouwing: zijn alle claims en projecties onderbouwd?
- De aanname-consistentie: wijkt iets af van de locked decisions?

**Jij bepaalt:**
- De businessvisie: wat bouw je en waarom
- De strategische aannames: groeiverwachting, doelmarkt, prijspositie
- De financiële keuzes: welke scenario's, welke horizon, welke risico's neem je bewust
- Het finale oordeel: "dit businessplan is sterk genoeg om mee naar investeerders"

GSD is een structuurlaag en een kwaliteitsgate. Het zorgt dat geen enkel businessplan de deur uitgaat met ongefundeerde claims of inconsistente projecties. De inhoudelijke scherpte — de essentie van een overtuigend businessplan — is van jou.

---

## Zie ook

- [output-agnostisch-principe.md](output-agnostisch-principe.md) — de volledige mapping tabel en het principe uitgelegd
- [wetenschappelijk-onderzoek.md](wetenschappelijk-onderzoek.md) — volledige uitwerking van CLAUDE.md data-integriteit gates
- [juridische-documentatie.md](juridische-documentatie.md) — soortgelijke aanpak voor documentatie die nauwkeurigheid vereist
- [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — hoe GSD commando's intern werken
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — alle commando's met parameters en voorbeelden
