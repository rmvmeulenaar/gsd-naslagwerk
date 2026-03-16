# NSW-07: GSD voor elk creatief of strategisch domein

> Elke situatie waar structuur en kwaliteitscontrole waarde toevoegen, past in GSD.
> Dit is de sluitende pagina van de niet-software sectie — het principe in zijn meest generieke vorm.

---

## Het principe

De voorgaande walkthroughs zijn voorbeelden. Elk afzonderlijk voorbeeld toont dezelfde onderliggende waarheid: GSD is een structuurlaag, geen domein-specifiek gereedschap. Het organiseert werk door het op te knippen in afgebakende eenheden (fasen, plannen, taken), de voortgang bij te houden, en kwaliteitsgates af te dwingen. Niets van dit alles vereist dat de output code is.

Wat wel vereist is: dat je weet wat je maakt, voor wie, en wanneer het klaar is. Die drie elementen zijn in elk creatief of strategisch domein aanwezig. De rest is mapping.

De volledige mapping — van GSD-begrippen naar elk domein — staat in [output-agnostisch-principe.md](output-agnostisch-principe.md). Lees die pagina als je nog niet bekend bent met het principe. Deze pagina veronderstelt dat je het begrijpt en vraagt: hoe pas je het toe op jouw domein?

---

## Hoe je GSD toepast op een nieuw domein

Vier stappen, in volgorde.

**Stap 1: Vertaal GSD-concepten naar je domein**

De centrale vraag per concept:

| GSD concept | De vraag |
|-------------|---------|
| Fase | Wat is de grootste afgebakende werkeenheid in mijn domein? |
| Plan | Wat is een concrete, zelfstandig uitvoerbare deeltaak? |
| Commit | Wat is een bewaard tussenresultaat? |
| Test | Hoe weet ik dat dit onderdeel klopt? |
| Deploy | Wat is de actie waarbij het werk zijn bestemming bereikt? |
| Milestone | Wanneer is het project formeel klaar? |

Schrijf je antwoorden op. Dit is de mapping die je straks in `discuss-phase` vastlegt.

**Stap 2: Definieer wat "test" en "deploy" betekenen in jouw context**

Dit zijn de twee concepten die het meest variëren per domein. In software is test bijna altijd geautomatiseerd; in vrijwel alle andere domeinen is het een menselijke beoordeling. Wees precies:

- "Test" = redacteur leest het stuk en controleert toon, feitelijkheid, en structuur
- "Test" = interne stakeholder beoordeelt het design op basis van de briefing
- "Test" = juridisch adviseur toetst het document op correctheid
- "Test" = proefgroep van 5 mensen doorloopt de cursus en geeft feedback

"Deploy" varieert ook:

- Publiceren op website
- Indienen bij instantie
- Presenteren aan directie
- Opleveren aan klant
- Lanceren van het event

Hoe preciezer je "test" en "deploy" definieert, hoe zinvoller de verificatiestap van GSD wordt.

**Stap 3: Stel CLAUDE.md regels op die domein-specifieke kwaliteit afdwingen**

CLAUDE.md is het mechanisme waarmee je automatische kwaliteitscontrole instelt. Elke agent die GSD spawnt leest CLAUDE.md — de regels gelden automatisch, voor elke taak, zonder dat je eraan hoeft te denken.

Stel je stelt een cursus samen. Je kunt in CLAUDE.md schrijven:

```markdown
## Cursus Kwaliteitsregels

### Pedagogische consistentie
Bij elke module:
- Controleer of de leerdoelen aan het begin expliciet worden vermeld
- Controleer of de afsluiting terugkoppelt naar die leerdoelen
- Markeer modules zonder concrete oefening als [OEFENING NODIG]

### Doelgroepgerichtheid
Bij elke tekst:
- STOP als vakjargon wordt gebruikt zonder uitleg voor de doelgroep (HBO-niveau, niet academisch)
- Controleer of voorbeelden aansluiten bij de belevingswereld van de doelgroep
```

Voor elk domein zijn er vergelijkbare regels die de kwaliteit van de output automatisch bewaken. De wetenschappelijk-onderzoek en juridische-documentatie walkthroughs bevatten concrete voorbeeldtemplates — gebruik die als vertrekpunt en pas aan.

**Stap 4: Start met `/gsd:new-project` en beschrijf je project in je eigen domein-taal**

Je hoeft GSD niet te "leren" dat het met een curriculum of een event of een marketingcampagne werkt. Beschrijf gewoon je project:

- "Ik wil een viermodulaire online cursus maken over metabole gezondheid voor patiënten"
- "Ik wil een driedaags congres organiseren voor 200 deelnemers"
- "Ik wil een marketingcampagne uitvoeren voor de lancering van een nieuwe behandeling"

GSD's research- en roadmapper-agents vertalen dit naar een ROADMAP.md met fasen, en een REQUIREMENTS.md met deliverables. Gebruik `discuss-phase` om de mapping die je in stap 1 en 2 hebt gemaakt expliciet vast te leggen als locked decisions — dan weet de planner hoe hij de taken moet structureren.

---

## Voorbeelden: GSD in andere domeinen

Elk voorbeeld toont de kern van de mapping. Klik op de bijbehorende walkthrough voor de volledige uitwerking.

**Boek schrijven**
Fase = hoofdstukcluster, test = peer review, deploy = indiening bij uitgever. Het ankerscenario — zie [boek-schrijven.md](boek-schrijven.md).

**Contentstrategie**
Fase = contentpijler, test = editorial review, deploy = publicatie op kanaal. Zie [contentstrategie.md](contentstrategie.md).

**Businessplan**
Fase = sectie (markt, financiën, strategie), test = data-onderbouwingscheck, deploy = presentatie aan investeerders. Zie [businessplan.md](businessplan.md).

**Juridische documentatie**
Fase = document type, test = bronverificatie + juridische review, deploy = ondertekening of indiening. Zie [juridische-documentatie.md](juridische-documentatie.md).

**Wetenschappelijk onderzoek**
Fase = onderzoeksfase, test = data-integriteitscheck + peer review, deploy = indiening/preprint. De meest uitgewerkte kwaliteitsgate-implementatie — zie [wetenschappelijk-onderzoek.md](wetenschappelijk-onderzoek.md).

**Curriculum ontwikkeling**
Fase = module of leerblok, test = studentevaluatie of pilot met proefgroep, deploy = lancering van de cursus. CLAUDE.md kan pedagogische principes afdwingen (leerdoelen per module, oefeningen aanwezig, terugkoppeling op doelen).

**Event planning**
Fase = event-aspect (locatie & logistiek, programma, marketing, deelnemers), test = checklist walkthrough per aspect, deploy = het event zelf. REQUIREMENTS.md bevat capaciteiten, deadlines, en afhankelijkheden.

**Productontwerp**
Fase = design sprint of iteratie-ronde, test = gebruikerstest of designreview, deploy = handoff naar ontwikkeling of productie. CLAUDE.md kan designprincipes afdwingen (contrast ratio's, toegankelijkheid, consistentie met design system).

**Marketingcampagne**
Fase = kanaal of campagnefase (awareness, consideration, conversion), test = A/B testresultaten of merkbeoordeling, deploy = live zetten van de campagne. Gebruik `complete-milestone` om een campagne formeel te archiveren inclusief resultaten.

**Organisatieontwikkeling**
Fase = interventie (cultuurmeting, trainingsprogramma, procesherontwerp), test = meetbare indicatoren (medewerkerstevredenheid, doorlooptijd), deploy = implementatie in de organisatie.

**Onderzoeksrapportage**
Fase = onderdeel van de rapportage (vraagstelling, methode, resultaten, conclusies), test = interne review op methodologische correctheid, deploy = publicatie of presentatie aan opdrachtgever.

---

## Wanneer GSD minder geschikt is

GSD voegt het meest waarde toe als:

1. Het project bestaat uit meerdere afgebakende deliverables (niet één doorlopend stuk)
2. Er een verificatiestap is die zinvol is (de output moet aan criteria voldoen)
3. De voortgang bewaking nuttig is (je wilt weten wat klaar is en wat nog moet)
4. Er meerdere taken zijn die parallel of in volgorde uitgevoerd worden

GSD is minder geschikt voor:

- Volledig open-ended exploratie zonder deliverables (een dagboek bijhouden, vrij experimenteren)
- Enkelvoudige taken die in één keer klaar zijn (een brief schrijven, een vraag beantwoorden)
- Werk dat geen verificatiecriterium heeft (pure creativiteit zonder kwaliteitsstandaard)

Voor die gevallen gebruik je `quick` — zie [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) voor de `quick`-opdracht die kleine taken ondersteunt zonder fase-overhead.

---

## De constante achter alle scenario's

Elk NSW-scenario in dit naslagwerk laat hetzelfde zien: GSD organiseert het proces, de gebruiker bepaalt de inhoud. De structuurlaag — fasen, plannen, verificatie, CLAUDE.md gates — is domein-onafhankelijk. De invulling is altijd van de persoon die het project start.

Dit is de kern van het output-agnostisch principe: GSD is een werkwijze, geen gereedschap voor een specifiek domein. Zodra je de mapping hebt gemaakt, werkt de rest vanzelf.

---

## Zie ook

**Alle NSW-walkthroughs:**
- [output-agnostisch-principe.md](output-agnostisch-principe.md) — het principe en de volledige mapping tabel
- [boek-schrijven.md](boek-schrijven.md) — ankerscenario voor longform schrijfprojecten
- [contentstrategie.md](contentstrategie.md) — redactionele kalender en tone of voice via GSD
- [businessplan.md](businessplan.md) — businessplan en investeerdersdeck via GSD
- [juridische-documentatie.md](juridische-documentatie.md) — juridische documenten met bronverificatie
- [wetenschappelijk-onderzoek.md](wetenschappelijk-onderzoek.md) — drie harde kwaliteitsgates als CLAUDE.md regels

**Technische achtergrond:**
- [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — hoe GSD-commando's intern werken
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — alle commando's met parameters en voorbeelden
