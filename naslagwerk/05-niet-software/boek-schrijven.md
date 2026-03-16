# NSW-02: Boek Schrijven via GSD

> Ankerscenario voor niet-software toepassingen.
> Toont de volledige GSD-levenscyclus toegepast op het schrijven van een non-fictieboek.

Zie [output-agnostisch-principe.md](output-agnostisch-principe.md) voor de mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt die mapping concreet uit voor het schrijven van een boek.

---

## Scenario

Je wilt een non-fictieboek schrijven over een onderwerp dat je goed kent — stel: een praktische gids over metabole gezondheid voor mensen zonder medische achtergrond. Je hebt een idee en een paar pagina's losse aantekeningen, maar geen structuur, geen hoofdstukindeling, en geen idee hoe je van hier naar een afgerond manuscript komt.

GSD organiseert het schrijfproces. Het bepaalt niet de inhoud — dat doe jij — maar het zorgt dat de structuur klopt, dat elk hoofdstuk gepland is voordat je schrijft, dat je voortgang bijhoudt, en dat het eindresultaat voldoet aan wat je aan het begin hebt beloofd.

---

## De mapping: GSD-begrippen vertaald naar het boek

Voordat je begint, is het nuttig om te weten hoe GSD-begrippen zich vertalen naar een schrijfproject. De volledige mapping staat in [output-agnostisch-principe.md](output-agnostisch-principe.md). De boek-specifieke kolom:

| GSD concept | Boek equivalent |
|-------------|-----------------|
| Fase | Hoofdstukcluster (bv. "deel 1: grondslagen", "deel 2: toepassingen") |
| Plan | Sectie of individueel hoofdstuk |
| Commit | Draft versie van het hoofdstuk |
| Test | Peer review: klopt de inhoud? Is de toon consistent? |
| Deploy | Publicatie of indiening bij uitgever |
| Milestone | Manuscript v1 (alle hoofdstukken geschreven, gereviewd) |

Met deze mapping in gedachten wordt de GSD-levenscyclus direct bruikbaar.

---

## Stap 1: Project initialiseren

```
/gsd:new-project
```

GSD stelt je vragen over het project. Voor een boek beantwoord je:

- **Wat schrijf je?** Een non-fictie gids over metabole gezondheid.
- **Voor wie?** Mensen zonder medische achtergrond die hun gezondheid willen begrijpen.
- **Wat is de kernboodschap?** Dat kleine, meetbare veranderingen in leefstijl grote metabole effecten hebben.
- **Wat is manuscript v1?** Alle twaalf hoofdstukken geschreven en intern gereviewd, klaar voor redacteur.

GSD verwerkt deze input via zijn research- en roadmapper-agents. De roadmapper vertaalt je antwoorden naar een ROADMAP.md met fasen — in dit geval op basis van de hoofdstukstructuur die jij hebt beschreven.

**Als je al een outline hebt:** gebruik de `--prd` flag en geef je outline-bestand mee:

```
/gsd:new-project --prd outline.md
```

GSD leest de outline en slaat de interactieve vragenronde over. De requirements en roadmap worden direct uit je document afgeleid.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Metabole Gezondheid — De Praktische Gids**

| Artifact       | Location                    |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**4 fasen** | **12 requirements** | Ready to plan ✓
```

**Wat REQUIREMENTS.md er nu uitziet:**

De requirements zijn geen software-features. Ze beschrijven wat het boek moet bevatten:

```
REQ-01: Inleiding stelt de kernvraag: wat is metabole gezondheid?
REQ-02: Hoofdstuk 1 legt glucoseregulatie uit zonder jargon
REQ-03: Elk hoofdstuk eindigt met 3 concrete actiepunten
...
REQ-12: Bibliografie bevat minimaal 20 peer-reviewed bronnen
```

**Wat ROADMAP.md er nu uitziet:**

De fasen zijn hoofdstukcluster, niet feature sets:

```
Fase 1: Grondslagen (H1-H3) — metabolisme, glucose, insuline
Fase 2: Leefstijlfactoren (H4-H6) — voeding, slaap, beweging
Fase 3: Meten en bijsturen (H7-H9) — tools, data, interpretatie
Fase 4: Praktijkgids (H10-H12) — protocollen, casuïstiek, bibliografie
```

---

## Stap 2: Eerste fase plannen

```
/gsd:discuss-phase 1
```

Optioneel maar aanbevolen: gebruik `discuss-phase` om je visie voor de fase vast te leggen voordat de planner aan de slag gaat. Voor fase 1 (grondslagen) vertel je:

- Welke toon: toegankelijk maar precies, geen oversimplificatie
- Welke structuur: elk hoofdstuk begint met een "what's in it for the reader" en eindigt met actiepunten
- Welke constraints: geen medisch jargon zonder uitleg, alle claims onderbouwd met bronnen

GSD slaat dit op als "locked decisions" die de planner verplicht moet volgen.

```
/gsd:plan-phase 1
```

De planner maakt PLAN.md bestanden voor fase 1. Elk plan beschrijft taken als:

- "Schrijf H1: Wat is metabolisme — 2500 woorden, geen jargon, met glucosediagram"
- "Research onderbouwing voor claim over glucosepiek in H2"
- "Review H1-H3 op toon-consistentie en aansluiting op de kernboodschap"

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 PLANNED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Fase 1: Grondslagen (H1-H3)
3 plannen aangemaakt | 8 taken | Klaar voor executie
```

---

## Stap 3: Eerste fase uitvoeren

```
/gsd:execute-phase 1
```

GSD spawnt executor-agents die de plannen uitvoeren. Voor fase 1 betekent dit:

- Agent schrijft H1 op basis van jouw instructies en de research die beschikbaar is
- Agent schrijft H2 en H3 per plan
- Na elk hoofdstuk: een "commit" — een draft-versie wordt opgeslagen als tussenstand

Belangrijk: GSD organiseert het schrijfproces, maar de inhoud is gebaseerd op jouw instructies, jouw aantekeningen, en de bronnen die je aanlevert of beschrijft. Claude kan een soepele eerste draft schrijven, maar jij bewaakt de inhoudelijke richting.

**Tussenstand — STATE.md na execute-phase 1:**

```
status: in_progress
stopped_at: Phase 1 complete — ready for verify
progress:
  total_phases: 4
  completed_phases: 1
  percent: 25
```

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 EXECUTED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

3 plannen voltooid | 8 taken uitgevoerd
Bestanden: H1.md, H2.md, H3.md
Commits: 3 draft-versies opgeslagen
```

---

## Stap 4: Het werk verifiëren

```
/gsd:verify-work 1
```

GSD spawnt een verifier die de fase-output controleert aan de hand van de requirements uit REQUIREMENTS.md. Voor een boek is verificatie geen unit test — het is een peer review.

De verifier checkt:

- **Inhoud**: Dekt het hoofdstuk wat de requirement beschrijft? Zijn claims onderbouwd?
- **Structuur**: Begint elk hoofdstuk met een "what's in it for the reader"? Eindigt het met actiepunten?
- **Toon**: Is de taal toegankelijk maar precies? Geen jargon zonder uitleg?
- **Aansluiting**: Sluit H3 aan op H4 die in de volgende fase komt?

Als de verifier gaps vindt, rapporteert GSD ze:

```
GAP gevonden in REQ-03:
H2 eindigt niet met 3 concrete actiepunten (vereist door requirement).
→ Voeg toe: 3 actiepunten op basis van de glucosepiek-sectie.
```

Je kunt dan direct repareren:

```
/gsd:plan-phase 1 --gaps
/gsd:execute-phase 1 --gaps-only
```

Of je accepteert de verificatie als voldoende en gaat door:

**Verwachte output bij geslaagde verificatie:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 VERIFIED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

3/3 requirements gedekt
0 gaps gevonden
Fase 1: Grondslagen — COMPLEET
```

---

## Stap 5: Herhaal voor elke fase

Voor elke volgende fase herhaal je dezelfde cyclus:

```
/gsd:discuss-phase 2    ← optioneel: jouw visie vastleggen
/gsd:plan-phase 2       ← planner maakt taken aan
/gsd:execute-phase 2    ← agents voeren taken uit
/gsd:verify-work 2      ← verifier controleert output
```

Na fase 2 (leefstijlfactoren) is je manuscriptvoortgang:

```
progress:
  completed_phases: 2
  percent: 50
```

Gebruik `progress` om de stand op te vragen:

```
/gsd:progress
```

Dit toont welke fasen compleet zijn, welke requirements gedekt zijn, en wat er nog open staat.

---

## Stap 6: Milestone afsluiten

Nadat alle vier fasen compleet zijn:

```
/gsd:audit-milestone
```

GSD controleert of alle requirements gedekt zijn. Voor het boek: zijn alle twaalf hoofdstukken geschreven? Is de bibliografie compleet? Zijn alle actiepunten aanwezig?

Als alles klopt:

```
/gsd:complete-milestone
```

Dit sluit manuscript v1 formeel af. GSD tagt het punt in git, schrijft een milestone-samenvatting, en zet de status op "complete".

**Tussenstand — STATE.md na complete-milestone:**

```
status: complete
milestone: manuscript-v1
progress:
  total_phases: 4
  completed_phases: 4
  percent: 100
completed_at: 2026-03-16
```

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Manuscript v1 — Metabole Gezondheid: De Praktische Gids

12/12 requirements gedekt
4/4 fasen compleet
Git tag: manuscript-v1
```

---

## Variaties en randgevallen

### Je hebt al een gedetailleerde outline

Gebruik `--prd` bij `new-project` en geef je outline-bestand mee. GSD leidt requirements en roadmap direct af uit de outline. Hoe gedetailleerder de outline, hoe gerichter de plannen die worden aangemaakt.

```
/gsd:new-project --prd outline.md
```

### Een hoofdstuk lukt niet naar wens

Na `verify-work` rapporteert GSD specifieke gaps. Je kunt:

1. De gaps zelf repareren en opnieuw verifiëren
2. `plan-phase N --gaps` laten draaien om alleen de gaps opnieuw te plannen
3. `execute-phase N --gaps-only` draaien om alleen de gerapporteerde problemen te fixen

### Je wilt de structuur tussendoor aanpassen

Een extra hoofdstuk toevoegen na fase 1? Gebruik `discuss-phase` om de nieuwe richting vast te leggen, dan `plan-phase` opnieuw. GSD houdt de requirements en roadmap consistent.

### Je werkt aan een co-auteurschap

GSD is project-lokaal — één project per directory. Voor co-auteurschap kan elke auteur op zijn eigen branch werken en via git samenvoegen. GSD houdt voortgang bij per branch.

---

## Wat GSD doet en wat jij doet

Dit onderscheid is de sleutel tot effectief gebruik van GSD voor schrijfprojecten:

**GSD organiseert:**
- De structuur van het manuscript (fasen, hoofdstukken, requirements)
- De voortgang (welk percentage is klaar?)
- De kwaliteitscontrole (zijn alle requirements gedekt?)
- De coördinatie tussen taken (plan eerst, dan uitvoer, dan verificatie)

**Jij bepaalt:**
- De inhoudelijke visie: wat het boek zegt en waarom dat belangrijk is
- De tone of voice: jouw stem, jouw stijl
- De bronnen: welke data, welke studies, welke voorbeelden
- Het oordeel bij verificatie: "dit hoofdstuk klopt, ook al heeft de verifier een minor gap gevonden"

GSD is een structuurlaag, geen schrijfmachine. Het organiseert het proces zodat jij je kunt focussen op de inhoud.

---

## Zie ook

- [output-agnostisch-principe.md](output-agnostisch-principe.md) — de volledige mapping tabel en het principe uitgelegd
- [../recepten/boek-schrijven.md](../recepten/boek-schrijven.md) — de beknopte procedure voor als je het principe al kent
- [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — hoe GSD commando's intern werken
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — alle commando's met parameters en voorbeelden
