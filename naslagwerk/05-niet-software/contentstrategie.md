# NSW-03: Contentstrategie via GSD

> Walkthrough: van eerste idee naar een lopende redactionele kalender met tone of voice en distributieplan.
> GSD organiseert het strategische proces — Claude schrijft de content op jouw instructies.

Zie [output-agnostisch-principe.md](output-agnostisch-principe.md) voor de volledige mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt die mapping concreet uit voor een contentstrategie.

---

## Scenario

Je wilt een samenhangende contentstrategie opzetten voor een merk, praktijk, of organisatie. Je hebt ideeën over wat je wilt communiceren, maar geen structuur: geen pijlers, geen planning, geen tone of voice document, en geen systeem om te zorgen dat er elke week iets gepubliceerd wordt.

GSD organiseert dit traject. Het bewaakt de structuur (wat zijn de contentpijlers? welke deliverables zijn er per kwartaal?), houdt de voortgang bij (welke content is geschreven, gereviewd, gepubliceerd?), en forceert kwaliteitsgates (is de tone of voice consistent? is elk stuk gereviewd?). De inhoud — wat je schrijft, voor wie, en waarom — bepaal jij.

---

## De mapping: GSD-begrippen vertaald naar contentstrategie

De volledige output-agnostische mapping staat in [output-agnostisch-principe.md](output-agnostisch-principe.md). De contentstrategie-specifieke kolom:

| GSD concept | Contentstrategie |
|-------------|-----------------|
| Fase | Contentpijler (bijv. "thought leadership", "product educatie", "community") |
| Plan | Individueel contentpiece of serie |
| Commit | Draft van het stuk |
| Test | Editorial review: toon, SEO, consistentie, fact-check |
| Deploy | Publicatie op kanaal (LinkedIn, nieuwsbrief, website, Instagram) |
| Milestone | Kwartaal content compleet — alle geplande stukken geschreven en gepubliceerd |

Met deze mapping is het duidelijk: een "fase" in jouw contentstrategie is een pijler die een specifieke doelgroepbehoefte dekt. Een "plan" is een enkel artikel, video-script, of nieuwsbrief. Een "test" is de editorial review voordat je publiceert.

---

## Stap 1: Project initialiseren

```
/gsd:new-project
```

GSD stelt je vragen over het project. Voor een contentstrategie beantwoord je:

- **Wat is de organisatie en wat doet ze?** Een medische praktijk die gespecialiseerde injectables aanbiedt.
- **Wie is de doelgroep?** Mensen die geïnformeerde keuzes willen maken over esthetische behandelingen.
- **Wat zijn de contentdoelen?** Vertrouwen opbouwen via educatie; leads genereren; bestaande patiënten informeren over nieuwe behandelingen.
- **Welke kanalen?** Website/blog, nieuwsbrief, LinkedIn, Instagram.
- **Wat is milestone v1?** Een volledig uitgewerkt Q1-contentplan met tone of voice document, 12 gepubliceerde stukken, en een redactionele kalender voor Q2.

**Als je al een contentbrief of merkdocument hebt:** gebruik de `--prd` flag:

```
/gsd:new-project --prd contentbrief.md
```

GSD leidt requirements en roadmap direct af uit jouw document. Hoe gedetailleerder de brief, hoe preciezer de structuur die GSD aanmaakt.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Contentstrategie — [Praktijknaam]**

| Artifact       | Location                    |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**4 fasen** | **16 requirements** | Ready to plan ✓
```

**Wat REQUIREMENTS.md er nu uitziet:**

Requirements zijn geen software-features — het zijn contentdoelen en deliverables:

```
REQ-01: Tone of voice document is geschreven en goedgekeurd
REQ-02: Pijler "educatie & expertise" bevat 4 gepubliceerde artikelen
REQ-03: Elk artikel is gereviewd op toon, feitelijkheid, en SEO
REQ-04: Nieuwsbrief heeft minimaal 3 edities in Q1
REQ-05: Instagram-captions zijn consistent met de tone of voice
REQ-06: Redactionele kalender voor Q2 is klaar voor uitvoering
...
```

**Wat ROADMAP.md er nu uitziet:**

```
Fase 1: Strategie & Fundament — tone of voice, pijlerdefinitie, kanaalstrategie
Fase 2: Pijler 1 — Educatie & Expertise (artikelen, longform)
Fase 3: Pijler 2 — Community & Vertrouwen (nieuwsbrief, social)
Fase 4: Consolidatie & Kalender — meten, Q2-planning, kalender formaliseren
```

---

## Stap 2: Strategie vastleggen via discuss-phase

```
/gsd:discuss-phase 1
```

Gebruik `discuss-phase` om je merkvisie en contentprincipes vast te leggen als "locked decisions" voordat de planner aan de slag gaat. Dit is de stap waar je de inhoudelijke kaders bepaalt:

- **Tone of voice:** Wat is de toon? Professioneel maar toegankelijk? Wetenschappelijk onderbouwd maar begrijpelijk? Persoonlijk en direct, of institutioneel afstandelijk?
- **Wat vermijden:** Medisch jargon zonder uitleg? Clickbait-titels? Specifieke claims die toetsing vereisen?
- **Onderscheidend vermogen:** Wat maakt deze content anders dan die van concurrenten?
- **Distributieregels:** Elk artikel ook als nieuwsbriefeditie? Instagram-captions uit de blogs extraheren?

GSD slaat deze beslissingen op als locked decisions. De planner is verplicht ze te respecteren bij het aanmaken van taken.

**Voorbeeld van een locked decision:**

```
TOON: Authoritative but approachable. Gebruik altijd de tweede persoon ("jij").
Geen medisch jargon zonder directe uitleg in dezelfde zin.
Elk artikel eindigt met een concrete call-to-action voor de lezer.
```

---

## Stap 3: Fase plannen

```
/gsd:plan-phase 1
```

De planner maakt PLAN.md bestanden aan voor fase 1. Voor de strategiefase beschrijft elk plan een concrete deliverable:

- "Schrijf tone of voice document — 800 woorden, met voorbeeldzinnen per kanaal"
- "Definieer de drie contentpijlers: naam, doelgroep-behoefte, kanaalfit, contentformats"
- "Maak de kanaalmatrix: welk format werkt op welk kanaal, wat is de publicatiefrequentie?"

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 PLANNED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Fase 1: Strategie & Fundament
3 plannen aangemaakt | 9 taken | Klaar voor executie
```

---

## Stap 4: Fase uitvoeren

```
/gsd:execute-phase 1
```

GSD spawnt executor-agents die de plannen uitvoeren. Voor fase 1 betekent dit:

- Agent schrijft een concept tone of voice document op basis van jouw locked decisions
- Agent definieert de contentpijlers in een overzichtsbestand
- Agent maakt een kanaalmatrix aan

Dit zijn eerste drafts. De "commit" in contentterminologie is het bewaren van elke draft-versie als tussenstand. Je kunt altijd terug naar een eerdere versie als je een andere richting kiest.

**Belangrijk onderscheid:** GSD organiseert de structuur en coördinatie. De inhoudelijke keuzes — welke pijlers, welke tone, welke kanalen — zijn jouw beslissingen die je hebt vastgelegd via `discuss-phase`. Claude voert ze uit op basis van jouw instructies.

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

## Stap 5: Editorial review via verify-work

```
/gsd:verify-work 1
```

GSD spawnt een verifier die de fase-output controleert aan de hand van de requirements uit REQUIREMENTS.md. Voor contentstrategie is verificatie een editorial review, geen unit test.

De verifier checkt:

- **Toon**: Is het tone of voice document consistent met de locked decisions? Zijn de voorbeeldzinnen representatief?
- **Volledigheid**: Dekt het document alle kanalen die in de requirements staan?
- **Bruikbaarheid**: Kan een contentwriter de pijler-definitie begrijpen en direct toepassen?
- **Consistentie**: Sluiten de kanaalmatrix en de pijler-definitie op elkaar aan?

Als de verifier gaps vindt, rapporteert GSD ze met een gerichte aanbeveling:

```
GAP gevonden in REQ-01:
Tone of voice document beschrijft LinkedIn-toon maar mist Instagram-specifieke richtlijnen.
→ Voeg toe: 3-5 voorbeeldcaptions per tone-variant voor Instagram.
```

Je kunt de gap direct repareren:

```
/gsd:plan-phase 1 --gaps
/gsd:execute-phase 1 --gaps-only
```

**Verwachte output bij geslaagde verificatie:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 VERIFIED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

3/3 requirements gedekt
0 gaps gevonden
Fase 1: Strategie & Fundament — COMPLEET
```

---

## Stap 6: Contentproductie per pijler (fasen 2-3)

Voor elke volgende fase herhaal je de cyclus voor een contentpijler:

```
/gsd:discuss-phase 2    ← briefing voor pijler 1: welke artikelen, welke invalshoeken?
/gsd:plan-phase 2       ← planner maakt taken per artikel aan
/gsd:execute-phase 2    ← agents schrijven de content
/gsd:verify-work 2      ← editorial review op elk stuk
```

Voor fase 2 (educatie & expertise) beschrijft de planner taken als:

- "Schrijf artikel 'Wat zijn injectables en hoe werken ze?' — 1200 woorden, website, geen jargon"
- "Schrijf nieuwsbrief editie 1 — samenvatting van artikel + praktijknieuws, 400 woorden"
- "Schrijf LinkedIn-post op basis van artikel 1 — 150 woorden, 3 bullet points, CTA"

Elke taak is een "plan" in GSD-termen: een afgebakende deliverable met heldere criteria.

**Na fase 2 is de voortgang:**

```
progress:
  completed_phases: 2
  percent: 50
```

Gebruik `progress` om de stand op te vragen:

```
/gsd:progress
```

---

## Stap 7: Consolidatie en milestone afsluiten

Na alle vier fasen:

```
/gsd:audit-milestone
```

GSD controleert of alle requirements gedekt zijn: zijn alle geplande stukken geschreven en gepubliceerd? Is de redactionele kalender voor Q2 klaar?

```
/gsd:complete-milestone
```

Dit sluit Q1 contentplan formeel af. GSD tagt het punt, schrijft een milestone-samenvatting, en zet de status op "complete".

**Tussenstand — STATE.md na complete-milestone:**

```
status: complete
milestone: contentstrategie-q1
progress:
  total_phases: 4
  completed_phases: 4
  percent: 100
completed_at: 2026-03-31
```

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Q1 Contentstrategie — [Praktijknaam]

16/16 requirements gedekt
4/4 fasen compleet
Git tag: contentstrategie-q1
```

Voor Q2 start je een nieuwe milestone:

```
/gsd:new-milestone
```

GSD reset de roadmap voor de volgende kwartaalronde terwijl tone of voice, pijlers, en kanaalmatrix bewaard blijven als projectcontext.

---

## Variaties en randgevallen

### Bestaande content migreren (brownfield-achtig)

Je hebt al gepubliceerde content maar geen structuur. Dit is vergelijkbaar met een brownfield-codebase: er bestaat werk, maar het is niet georganiseerd.

Aanpak:

1. Maak een inventarisatiedocument van bestaande content (titels, kanalen, publicatiedatum, pijler)
2. Geef dit mee bij `new-project --prd inventarisatie.md`
3. GSD analyseert de inventarisatie en leidt af welke pijlers al gedekt zijn, welke gaps er zijn
4. De roadmap begint niet bij nul: fase 1 kan zijn "bestaande content herstructureren en upgraden"

**Tip:** Gebruik `discuss-phase 1` om expliciet te beschrijven dat dit een migratietraject is, niet een greenfield. Dit voorkomt dat de planner taken aanmaakt die dubbel werk creëren.

### Seizoensgebonden contentkalender

Wil je Q3-content plannen met een zomerbreak? Gebruik `add-phase` om een niet-productieve fase toe te voegen:

```
/gsd:add-phase "Q3 Zomer (light content — 1 nieuwsbrief/maand)"
```

Beschrijf de constraints in `discuss-phase`: minder volume, seizoensgebonden onderwerpen, andere kanaalverdeling.

### Content die niet werkt

Na `verify-work` rapporteert de verifier dat een artikel niet aan de requirements voldoet (tone of voice inconsistent, claim niet onderbouwd). Je hebt drie opties:

1. Direct repareren via `plan-phase N --gaps` + `execute-phase N --gaps-only`
2. Het stuk zelf rewriten en opnieuw verifiëren via `verify-work N`
3. Het requirement aanpassen als je besluit de koers te wijzigen — gebruik dan `discuss-phase` om de gewijzigde richting vast te leggen

### Meerdere merken of projecten

GSD is project-lokaal: één directory per project. Wil je contentstrategie voeren voor twee organisaties? Twee aparte directories, twee aparte GSD-projecten. Elke heeft zijn eigen REQUIREMENTS.md, ROADMAP.md, en tone of voice.

---

## Wat GSD doet en wat jij doet

**GSD organiseert:**
- De contentstructuur: fasen, pijlers, deliverables
- De voortgang: welk percentage is geschreven, gereviewd, gepubliceerd
- De editorial review: zijn alle requirements gedekt per stuk?
- De kalenderplanning: welke content staat wanneer op de agenda?

**Jij bepaalt:**
- De inhoudelijke visie: wat het merk uitstraalt en waarom
- De tone of voice: jouw stem, niet die van een agent
- De contentonderwerpen: welke vragen beantwoord je, welke problemen los je op
- Het finale oordeel bij review: "dit stuk is goed genoeg, ook al heeft de verifier een minor opmerking"

GSD is een structuurlaag. Het zorgt dat geen enkel stuk de deur uitgaat zonder editorial review, dat de kalender gevuld blijft, en dat de strategie consistent is over alle kanalen. De inhoud — de essentie van goede content — is van jou.

---

## Zie ook

- [output-agnostisch-principe.md](output-agnostisch-principe.md) — de volledige mapping tabel en het principe uitgelegd
- [boek-schrijven.md](boek-schrijven.md) — het ankerscenario voor langform schrijfprojecten via GSD
- [../recepten/boek-schrijven.md](../recepten/boek-schrijven.md) — beknopte procedure voor als je het principe al kent
- [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — hoe GSD commando's intern werken
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — alle commando's met parameters en voorbeelden
