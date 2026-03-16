# NSW-01: Het Output-Agnostisch Principe

> GSD structureert elk creatief en analytisch proces. De output hoeft geen code te zijn.
> Dit is de inleidingspagina voor alle niet-software toepassingen.

---

## Kernidee

GSD organiseert werk in milestones, fasen, plannen en taken. Elk domein waarin structuur en kwaliteitscontrole waarde toevoegen, past in GSD — niet alleen softwareontwikkeling.

De naam "Get Shit Done" komt uit de softwarewereld, maar de architectuur is generiek. Een fase is een afgebakende werkeenheid. Een plan is een reeks taken. Een agent voert het plan uit. Een verifier controleert het resultaat. Niets van dit alles vereist dat de output code is.

Wat wel vereist is: dat je weet wat je maakt, voor wie, en wanneer het klaar is. GSD vertaalt dat naar REQUIREMENTS.md, ROADMAP.md, en PLAN.md — drie bestanden die voor een boek net zo goed werken als voor een webapp.

---

## De output-agnostische mapping tabel

Dit is het centrale element van de niet-software sectie. Alle NSW-walkthroughs gebruiken deze mapping als startpunt.

| GSD concept | Software | Boek | Wetenschappelijk paper | Contentstrategie |
|-------------|----------|------|------------------------|------------------|
| Fase | Feature set | Hoofdstukcluster | Onderzoeksfase | Contentpijler |
| Plan | Module | Sectie/hoofdstuk | Subsectie | Contentpiece |
| Commit | Git commit | Draft versie | Data snapshot | Draft |
| Test | Unit test | Peer review | Data-integriteitscheck | Editorial review |
| Deploy | Release | Publicatie | Indiening/preprint | Publicatie |
| Milestone | v1.0 release | Manuscript v1 | Paper v1 | Kwartaalsplan v1 |

Lees de tabel per rij: wat in software een "test" is, is in een boek een "peer review" en in een paper een "data-integriteitscheck". De structuurlaag is identiek; alleen de inhoud verschilt.

---

## Hoe de GSD-levenscyclus werkt in elk domein

De volledige levenscyclus — `new-project` → `plan-phase` → `execute-phase` → `verify-work` → `complete-milestone` — werkt identiek ongeacht het domein. Wat verandert is wat je invult, niet hoe de machine werkt.

**Wat verandert: de inhoud van REQUIREMENTS.md**

Bij software staat hier: "gebruiker kan inloggen", "API retourneert JSON", "deployment draait op Railway". Bij een boek staat hier: "hoofdstuk 3 behandelt het onderwerp X", "de inleiding stelt de kernvraag", "bibliografie is volledig en geverifieerd". De structuur van het bestand — genummerde requirements, priorities, acceptatiecriteria — is gelijk.

**Wat verandert: de verificatiestap**

Bij software draait `verify-work` unit tests en integratietests. Bij een boek is verificatie een peer review: klopt de inhoud? Is de toon consistent? Sluit het hoofdstuk aan op de structuur? Bij een wetenschappelijk paper is het een data-integriteitscheck: zijn alle conclusies onderbouwd met data?

**Wat niet verandert: de structuur, de agents, de kwaliteitscontrole**

De GSD-architectuur — orchestrator spawnt executor, verifier controleert output, STATE.md houdt voortgang bij — werkt in elk domein. Je hoeft de machine niet aan te passen; je past alleen de inhoud aan.

**De planningslaag is domein-onafhankelijk**

`discuss-phase` werkt voor een boek precies zo als voor software: je legt uit wat de fase moet bereiken, welke keuzes je hebt gemaakt, welke constraints er zijn. Die input gaat naar de planner als context, en de planner maakt een PLAN.md met taken die executors kunnen uitvoeren. Of die taken "schrijf sectie 2.3" of "bouw login endpoint" zijn, maakt voor de machine niet uit.

---

## CLAUDE.md als kwaliteitsgate per domein

Elk GSD-project heeft een CLAUDE.md — een instructiebestand dat door elke agent gelezen wordt. Dit is het moment waar domein-specifieke kwaliteitsregels automatisch worden afgedwongen.

Voor software bevat CLAUDE.md al regels als "geen hardcoded secrets", "alle endpoints hebben authenticatie", "gebruik TypeScript strict mode". Voor andere domeinen kun je equivalente gates definiëren.

Concreet voorbeeld: voor wetenschappelijk onderzoek kun je in CLAUDE.md schrijven "STOP als een conclusie niet onderbouwd wordt met data" of "VERIFIEER elke referentie voordat je hem opneemt". De agent leest dit voor elke taak en dwingt het af — zonder dat de gebruiker eraan hoeft te denken. Dit patroon wordt volledig uitgewerkt in [wetenschappelijk-onderzoek.md](wetenschappelijk-onderzoek.md).

---

## De grens van GSD's rol

GSD organiseert het proces; GSD schrijft niet je boek. Dit onderscheid is cruciaal.

Wat GSD doet: de structuur bewaken (zijn alle hoofdstukken gepland?), de voortgang bijhouden (fase 2 van 4 compleet), kwaliteitsgates afdwingen (is de inhoud geverifieerd?), en agents coördineren.

Wat de gebruiker doet: de inhoudelijke visie bepalen. Wat is de kernboodschap van het boek? Welke onderzoeksvraag staat centraal? Welke tone of voice? Dit is niet delegeerbaar aan GSD — dat is jouw domeinkennis.

Claude kan helpen bij het schrijven, maar de richting is altijd van de gebruiker. GSD zorgt dat die richting wordt vastgelegd in requirements, bewaakt in plannen, en geverifieerd in elke fase.

---

## Zie ook

**NSW-walkthroughs (elk scenario uitgewerkt):**
- [boek-schrijven.md](boek-schrijven.md) — het ankerscenario: non-fictieboek van outline naar manuscript
- contentstrategie.md — redactionele kalender en tone of voice via GSD fasen
- businessplan.md — businessplan en investeerdersdeck via GSD structuur
- juridische-documentatie.md — structuur en nauwkeurigheid in juridische rapportages
- [wetenschappelijk-onderzoek.md](wetenschappelijk-onderzoek.md) — drie harde kwaliteitsgates als CLAUDE.md regels
- creatief-strategisch.md — elk creatief of strategisch domein waar structuur waarde toevoegt

**Technische architectuur:**
- [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — hoe GSD-commando's werken van invoer tot output
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — alle commando's met parameters en voorbeelden
