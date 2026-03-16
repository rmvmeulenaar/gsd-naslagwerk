# Model Selectie Optimalisatie

**PAT-01** | Optimalisatie | Gerelateerd: [Model Selectie](../01-architectuur/model-selectie.md), [Token Management](token-management.md)

---

## Scenario: wanneer het standaardprofiel niet volstaat

Je draait een nieuw project op `balanced` — het standaardprofiel. De planning loopt goed: `gsd-planner` krijgt opus en levert scherpe task breakdowns. Maar dan begin je aan een architectuurfase met veel onzekerheid: microservices vs monolith, drie integratie-opties, onduidelijke requirements. De executor draait op sonnet en maakt keuzes die je later moet terugdraaien. De research-agents missen nuance in hun analyse.

Het omgekeerde komt ook voor. Je hebt een project met 15 fasen waarvan 12 bulk schrijfwerk zijn. Je draait alles op `quality` omdat fase 1 en 2 kritiek waren. Na fase 8 is je quota op en heb je 70% van het budget besteed aan opus-aanroepen voor agents die prima op sonnet of zelfs haiku hadden gedraaid.

De vraag is niet welk profiel het "beste" is — die vraag heeft geen antwoord. De vraag is: welk profiel past bij welke fase, en wanneer wijk je af met een gerichte override in plaats van een volledige profielswitch?

---

## De volledige MODEL_PROFILES matrix

Hieronder de volledige tabel met alle 12 agents en 3 profielen, verbatim uit `core.cjs` regels 18-31. Dit is de enige bron van waarheid voor model-toewijzing.

| Agent | `quality` | `balanced` | `budget` |
|-------|-----------|------------|----------|
| gsd-planner | opus | **opus** | sonnet |
| gsd-roadmapper | opus | sonnet | sonnet |
| gsd-executor | opus | sonnet | sonnet |
| gsd-phase-researcher | opus | sonnet | haiku |
| gsd-project-researcher | opus | sonnet | haiku |
| gsd-research-synthesizer | sonnet | sonnet | haiku |
| gsd-debugger | opus | sonnet | sonnet |
| gsd-codebase-mapper | sonnet | **haiku** | haiku |
| gsd-verifier | sonnet | sonnet | haiku |
| gsd-plan-checker | sonnet | sonnet | haiku |
| gsd-integration-checker | sonnet | sonnet | haiku |
| gsd-nyquist-auditor | sonnet | sonnet | haiku |

### Opvallende keuzes in de matrix

Drie agents wijken af van het verwachte patroon. Die afwijkingen zijn bewuste ontwerpbeslissingen:

**gsd-planner krijgt opus in balanced.** De planner is de enige agent die architectuurbeslissingen neemt: task breakdown, volgorde, afhankelijkheden, scope-afbakening. Een verkeerde planning kost meer dan een dure planner-aanroep. Daarom krijgt de planner zelfs in het standaardprofiel het zwaarste model.

**gsd-codebase-mapper krijgt haiku in balanced.** De codebase-mapper leest bestanden en structureert informatie. Dat is puur mechanisch werk: directory trees opbouwen, imports traceren, functie-signatures inventariseren. Daar is geen redeneerdiepte voor nodig. Haiku is snel, goedkoop, en levert dezelfde output als sonnet voor dit type taak.

**gsd-research-synthesizer krijgt nooit opus.** Zelfs in `quality` krijgt de synthesizer sonnet. De synthesizer combineert research-output tot een samenhangend document door expliciete instructies te volgen. Het maakt geen strategische keuzes en hoeft geen ambiguiteit op te lossen. Sonnet volstaat.

---

## Beslisregels per fasetype

De kern van model-selectie-optimalisatie is niet de matrix zelf (die staat vast in de code), maar het kiezen van het juiste profiel per situatie. Hieronder de vier scenario's met concrete richtlijnen.

| Situatie | Profiel | Waarom | Key agents die het verschil maken |
|----------|---------|--------|-----------------------------------|
| Research/architectuurfase met veel onzekerheid | `quality` | Opus voor executor en researchers vangt ambiguiteit op die sonnet mist | gsd-executor (opus ipv sonnet), gsd-phase-researcher (opus ipv sonnet) |
| Standaard executie — duidelijke plannen, bekende patronen | `balanced` | Opus alleen waar het telt (planner), sonnet voor de rest is voldoende | gsd-planner (opus), rest sonnet — optimale prijs/kwaliteit |
| Bulk schrijf- of codeerwerk — veel fasen, repetitief | `budget` | Haiku voor research en verificatie, sonnet voor schrijfwerk | gsd-phase-researcher (haiku ipv sonnet), gsd-verifier (haiku ipv sonnet) |
| Een specifieke agent upgraden zonder profielswitch | `model_overrides` | Chirurgische aanpassing: alleen de agent die het nodig heeft | Afhankelijk van situatie — zie override mechanisme hieronder |

### Concreet beslispad

Stel jezelf drie vragen:

1. **Is er architecturele onzekerheid in deze fase?** Meerdere mogelijke aanpakken, onduidelijke requirements, complexe afhankelijkheden? Ja → overweeg `quality`.

2. **Is dit fase 1-2 of fase 8-15?** Vroege fasen leggen het fundament. Latere fasen voeren uit wat al besloten is. Vroeg → `quality` of `balanced`. Laat → `balanced` of `budget`.

3. **Is er een specifieke agent die beter moet presteren?** Executor die een complexe refactoring doet terwijl de rest standaardwerk is? Gebruik een override, geen profielswitch.

---

## Override mechanisme

Het override mechanisme is volledig gedocumenteerd in [Model Selectie](../01-architectuur/model-selectie.md). Hier focussen we op de vraag: wanneer gebruik je een override in plaats van een profielswitch?

### Profielswitch vs override

Een **profielswitch** (`model_profile`) wijzigt het model voor alle 12 agents tegelijk. Dat is de juiste keuze als het karakter van de hele fase verandert: van exploratief naar executie, van kritiek naar bulk.

Een **override** (`model_overrides`) wijzigt het model voor een specifieke agent. Dat is de juiste keuze als een enkele agent zwaarder werk krijgt dan de rest. Voorbeelden:

- De executor moet een complexe refactoring uitvoeren terwijl de rest standaardwerk doet → override executor naar opus
- De debugger moet een diepliggend probleem oplossen terwijl de fase verder soepel loopt → override debugger naar opus
- De verifier moet een fase met kritieke business logic controleren → override verifier naar sonnet (als je op budget draait)

### Hoe resolveModelInternal() dit afhandelt

De twee-traps lookup werkt als volgt: override heeft altijd voorrang op het profiel. Als `model_overrides` een waarde bevat voor de agent, wordt het profiel genegeerd. De volledige code staat in [Model Selectie](../01-architectuur/model-selectie.md#code-snippet-resolvemodelinternall).

```javascript
// core.cjs — vereenvoudigd:
const override = config.model_overrides?.[agentType]; // ← Trap 1: override?
if (override) return override === 'opus' ? 'inherit' : override;

const profile = config.model_profile || 'balanced';    // ← Trap 2: profiel
const resolved = agentModels[profile];
return resolved === 'opus' ? 'inherit' : resolved;     // ← opus → 'inherit' voor org-compatibiliteit
```

Merk op: `opus` wordt altijd omgezet naar `inherit`. Dit zorgt ervoor dat de agent het opus-model gebruikt dat in de gebruikerssessie is geconfigureerd, niet een hardcoded versie die mogelijk geblokkeerd is door de organisatie. Zie [Model Selectie — Het 'inherit' mysterie](../01-architectuur/model-selectie.md#het-inherit-mysterie--waarom-niet-gewoon-opus) voor de volledige uitleg.

---

## Kopieerbare templates

### Profielswitch voor architectuurfase

```json
// config.json: quality voor kritieke architectuurbesluiten
{
  "model_profile": "quality"
}
```

Gebruik dit aan het begin van een fase met veel onzekerheid. Schakel terug naar `balanced` zodra de architectuur staat.

### Gerichte override: executor op opus, rest balanced

```json
// config.json: executor op opus voor complexe refactoring, rest standaard
{
  "model_profile": "balanced",
  "model_overrides": {
    "gsd-executor": "opus"
  }
}
```

Gebruik dit wanneer een enkele fase zware executie vereist maar de planning, verificatie en research op standaardniveau kunnen draaien.

### Override via CLI

```bash
# Eenmalige override instellen
node "./.claude/get-shit-done/bin/gsd-tools.cjs" config set model_overrides.gsd-executor opus

# Override verwijderen na de fase
node "./.claude/get-shit-done/bin/gsd-tools.cjs" config set model_overrides.gsd-executor ""
```

Vergeet niet de override te verwijderen na de fase. Anders draait de executor op opus voor alle volgende fasen.

---

## Strategische combinaties

De drie mechanismen (profiel, override, profielswitch per fase) kunnen gecombineerd worden voor maximale controle:

**Fase 1-2 (architectuur):** `quality` profiel. Alle agents op maximale kwaliteit.

**Fase 3-N (executie):** `balanced` profiel. Opus alleen voor de planner.

**Specifieke zware fase halverwege:** `balanced` profiel + executor override naar opus. Na de fase: override verwijderen.

**Bulk afrondingsfasen:** `budget` profiel. Haiku voor research en verificatie, sonnet voor schrijfwerk.

Dit patroon bespaart significant op opus-gebruik zonder dat je architectuurkwaliteit verliest in de fasen waar het telt. Zie [Token Management](token-management.md) voor de kwantificeerbare kostenberekening van deze strategie.

---

## De matrix lezen: profielfilosofie

De drie profielen zijn niet willekeurig samengesteld. Elk profiel weerspiegelt een bewuste afweging tussen redeneerdiepte en kosten.

**quality** maximaliseert redeneerdiepte. Zeven van de twaalf agents krijgen opus. De twee uitzonderingen (research-synthesizer en codebase-mapper op sonnet) zijn agents die geen strategische keuzes maken. Quality is ontworpen voor fasen waar fouten in de planning of executie kostbare herstelcycli veroorzaken.

**balanced** concentreert opus op het enige punt waar het meetbaar verschil maakt: de planner. Alle andere agents draaien op sonnet, behalve de codebase-mapper (haiku). Dit profiel gaat uit van de aanname dat executie-agents expliciete plannen volgen en daarvoor geen opus-niveau redeneerdiepte nodig hebben. Voor de meeste fasen klopt die aanname.

**budget** elimineert opus volledig en introduceert haiku voor alle agents waarvan het taakprofiel mechanisch is: researchers, synthesizer, mapper, checkers, auditor. De executieve kern (planner, executor, roadmapper, debugger) blijft op sonnet. Dit profiel is ontworpen voor hoog-volume werk waar de marginale kwaliteitsverbetering van sonnet boven haiku voor ondersteunende agents de meerkosten niet rechtvaardigt.

---

## Veelgemaakte fouten

**Alles op quality laten staan.** Quality is ontworpen voor fasen met onzekerheid. Voor standaard executie is het geldverspilling — de executor volgt een expliciet plan en presteert niet merkbaar beter op opus dan op sonnet.

**Budget voor een eerste fase.** Budget geeft de planner sonnet in plaats van opus. Als de planning niet klopt, kosten de herstelcycli meer dan het verschil in model-aanroepen.

**Override vergeten te verwijderen.** Een executor-override naar opus blijft staan tot je hem expliciet verwijdert. Na drie fasen heb je ongemerkt opus-kosten gemaakt waar sonnet volstond.

**Profielswitch midden in een fase.** Een profielswitch geldt voor de volgende agent-spawn. Als er al agents draaien, verandert er niets voor die sessie. Wissel profiel tussen fasen, niet tijdens.

---

## Zie ook

- [Model Selectie](../01-architectuur/model-selectie.md) — basisarchitectuur: matrix, resolveModelInternal(), inherit mechanisme, override via CLI
- [Token Management](token-management.md) — kwantificeerbare kostenberekening per profiel, haiku-geschiktheidstabel, optimalisatiestrategieen
- [Model Profiel Optimaliseren](../recepten/model-profiel-optimaliseren.md) — stap-voor-stap recept voor profielwisseling
