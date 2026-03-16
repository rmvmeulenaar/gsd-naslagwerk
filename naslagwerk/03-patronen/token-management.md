# Token Management

**PAT-06** | Optimalisatie | Gerelateerd: [Model Selectie Optimalisatie](model-selectie-optimalisatie.md), [Model Profiel Recept](../recepten/model-profiel-optimaliseren.md)

---

## Scenario: quota op halverwege het project

Je project heeft 15 fasen. De eerste twee waren kritiek — architectuurbeslissingen, onzekere requirements — dus je draaide op `quality`. Fase 3 tot 7 waren standaard executie, maar je vergat het profiel terug te schakelen. Nu is het fase 8, je quota zit op 80%, en je hebt nog 7 fasen te gaan.

Terugkijkend: fase 3 tot 7 hadden prima op `balanced` gekund. De executor voerde expliciete plannen uit. De researchers verzamelden bekende informatie. De verifier controleerde tegen duidelijke criteria. Allemaal taken waar sonnet net zo goed presteert als opus, maar tegen een fractie van de kosten.

De les: niet elke fase verdient hetzelfde model-budget. Token management gaat over bewust kiezen waar je je dure tokens aan besteedt, en waar goedkopere modellen hetzelfde resultaat leveren. Niet "zo goedkoop mogelijk" maar "zo duur als nodig, zo goedkoop als verantwoord".

---

## Haiku-geschiktheidstabel

Niet elke agent kan verantwoord op haiku draaien. De tabel hieronder classificeert alle 12 agents op basis van hun taakprofiel: mechanisch werk (instructies volgen, structureren, inventariseren) vs strategisch werk (redeneren, beslissen, ambiguiteit oplossen).

| Agent | Haiku geschikt? | Reden | Minimaal verantwoord model |
|-------|----------------|-------|---------------------------|
| gsd-planner | Nee | Architectuurbeslissingen: task breakdown, volgorde, scope-afbakening | opus (balanced) |
| gsd-roadmapper | Nee | Projectstructuur ontwerpen, faselogica bepalen | sonnet (balanced) |
| gsd-executor | Nee | Complexe multi-stap uitvoering, contextafhankelijke beslissingen | sonnet (balanced) |
| gsd-phase-researcher | Beperkt | Informatie verzamelen volgt instructies, maar vergt contextbegrip | sonnet (balanced), haiku acceptabel in budget |
| gsd-project-researcher | Beperkt | Vergelijkbaar met phase-researcher: instructie-gedreven maar contextafhankelijk | sonnet (balanced), haiku acceptabel in budget |
| gsd-research-synthesizer | Ja | Combineert input tot samenvatting volgens expliciete instructies | haiku (budget) |
| gsd-debugger | Nee | Root cause analyse vereist diep redeneren over meerdere lagen | sonnet (balanced) |
| gsd-codebase-mapper | Ja | Puur lezen en structureren: directory trees, imports, functie-signatures | haiku (balanced al haiku) |
| gsd-verifier | Nee | Goal-backward redeneren: vergelijkt output met oorspronkelijke doelen | sonnet (balanced) |
| gsd-plan-checker | Beperkt | Controleert plannen tegen criteria, maar mist nuance op haiku | sonnet (balanced), haiku acceptabel in budget |
| gsd-integration-checker | Beperkt | Controleert integratie tussen componenten, contextafhankelijk | sonnet (balanced), haiku acceptabel in budget |
| gsd-nyquist-auditor | Beperkt | Controleert test coverage, maar patronen zijn vrij voorspelbaar | sonnet (balanced), haiku acceptabel in budget |

### Kernonderscheid

De tabel komt neer op twee regels:

1. **Agents die beslissingen nemen** (planner, roadmapper, executor, debugger, verifier) moeten minimaal sonnet draaien. De planner heeft opus nodig.
2. **Agents die instructies volgen** (researchers, synthesizer, mapper, checkers, auditor) kunnen in budget-scenario's op haiku zonder merkbaar kwaliteitsverlies.

---

## Kwantificeerbare kostenrichtlijnen

### Relatieve kostenverhouding

Op basis van de publieke Anthropic API-pricing (maart 2026) gelden deze benaderde verhoudingen:

| Model | Relatieve kost (input) | Relatieve kost (output) |
|-------|----------------------|------------------------|
| opus | **15x** | **15x** |
| sonnet | **5x** | **5x** |
| haiku | **1x** (basis) | **1x** (basis) |

Haiku is de basislijn. Sonnet kost ongeveer 5x zoveel per token. Opus kost ongeveer 15x zoveel. Deze verhoudingen zijn benaderingen — exacte prijzen veranderen, de orde van grootte niet.

### Rekenvoorbeeld: 10-fase project

Neem een standaard project met 10 fasen. Per fase worden gemiddeld 10 agent-sessies gestart (planner, researcher, executor, verifier, en ondersteunende agents). Dat geeft ~100 agent-sessies totaal.

**Op `quality` profiel:**
- ~70 sessies op opus (7 agents met opus in quality)
- ~30 sessies op sonnet (5 agents met sonnet in quality)
- 0 sessies op haiku
- Relatieve kosten: (70 x 15) + (30 x 5) = **1200 eenheden**

**Op `balanced` profiel:**
- ~10 sessies op opus (alleen gsd-planner, 1 per fase)
- ~80 sessies op sonnet (8 agents op sonnet in balanced)
- ~10 sessies op haiku (gsd-codebase-mapper)
- Relatieve kosten: (10 x 15) + (80 x 5) + (10 x 1) = **560 eenheden**

**Op `budget` profiel:**
- 0 sessies op opus
- ~50 sessies op sonnet (5 agents op sonnet in budget)
- ~50 sessies op haiku (7 agents op haiku in budget)
- Relatieve kosten: (50 x 5) + (50 x 1) = **300 eenheden**

### Vergelijking

| Profiel | Relatieve kosten | % van quality | Opus-aandeel |
|---------|-----------------|--------------|-------------|
| quality | 1200 | 100% | 70% |
| balanced | 560 | 47% | 10% |
| budget | 300 | 25% | 0% |

**Conclusie:** `balanced` kost minder dan de helft van `quality` en levert voor de meeste projecten vergelijkbaar resultaat. Het enige verschil zit in de executor en researchers — en die presteren op sonnet goed genoeg voor standaard executie. Quality is gereserveerd voor fasen waar de executor of researchers echte ambiguiteit moeten oplossen.

Budget bespaart nog eens de helft ten opzichte van balanced, maar ten koste van verificatiekwaliteit (verifier en checkers op haiku). Gebruik dit alleen voor fasen met laag risico en repetitief werk.

---

## Drie optimalisatiestrategieen

### Strategie 1: Profielwisseling per fase

De eenvoudigste aanpak. Wissel het profiel aan het begin van elke fase op basis van het karakter van die fase.

**Wanneer:** Projecten met duidelijk verschillende fasetypes (architectuur, executie, bulk).

```json
// Fase 1-2: architectuur — quality
{ "model_profile": "quality" }

// Fase 3-12: standaard executie — balanced
{ "model_profile": "balanced" }

// Fase 13-15: bulk afrondingswerk — budget
{ "model_profile": "budget" }
```

**Geschatte besparing:** 40-50% ten opzichte van alles op quality. De exacte besparing hangt af van de verhouding architectuur- vs executiefasen.

### Strategie 2: Gerichte override

Houd een basisprofiel en upgrade alleen de agent die het nodig heeft.

**Wanneer:** Een specifieke fase vereist zware executie (complexe refactoring, moeilijke debugging) maar de rest van het project is standaard.

```json
// Balanced basis + executor op opus voor deze ene fase
{
  "model_profile": "balanced",
  "model_overrides": {
    "gsd-executor": "opus"
  }
}
```

**Geschatte besparing:** Vrijwel identiek aan balanced, met opus-kosten voor slechts 1 extra agent per fase. Vergeet de override te verwijderen na de fase.

### Strategie 3: Mixed — de goedkoopste goede configuratie

Budget profiel als basis, met een override voor de planner naar opus. Dit geeft de goedkoopste configuratie die nog steeds goede plannen produceert.

**Wanneer:** Groot project, veel fasen, quota is beperkt, maar planningskwaliteit mag niet lijden.

```json
// Budget basis + planner op opus = goedkoopst met goede plannen
{
  "model_profile": "budget",
  "model_overrides": {
    "gsd-planner": "opus"
  }
}
```

**Geschatte kosten:** (10 x 15) + (40 x 5) + (50 x 1) = **400 eenheden** — 33% van quality, met dezelfde planningskwaliteit als balanced.

**Trade-off:** De executor, debugger en verifier draaien op sonnet (budget geeft hen sonnet, niet haiku). Researchers en checkers draaien op haiku. Voor standaard executie is dit acceptabel. Voor complexe fasen niet — schakel dan tijdelijk naar strategie 2.

---

## Wanneer NIET besparen

Er zijn drie situaties waarin budget of haiku tot meetbaar kwaliteitsverlies leidt. In deze gevallen is de besparing niet de moeite waard.

### Planning op haiku of sonnet (als opus beschikbaar is)

De planner op sonnet (budget profiel) levert merkbaar slechtere task breakdowns bij complexe projecten. Taken worden te grof opgedeeld, afhankelijkheden worden gemist, scope-afbakening is vager. Het resultaat: meer gap-closure cycli, meer herwerk, uiteindelijk hogere totale kosten.

**Vuistregel:** Als het project meer dan 5 fasen heeft of architecturele complexiteit bevat, draai de planner op opus.

### Debugging op haiku

De debugger op haiku mist root causes. Haiku ziet het symptoom en stelt een oppervlakkige fix voor. De onderliggende oorzaak blijft bestaan en manifesteert zich later opnieuw. Sonnet is het minimum voor effectieve debugging.

**Vuistregel:** Debug-sessies altijd minimaal op sonnet. Bij hardnekkige bugs: override debugger naar opus.

### Verificatie met goal-backward redeneren op haiku

De verifier op haiku controleert oppervlakkig: "staat de output er? ja." Goal-backward redeneren — terugwerken vanuit het oorspronkelijke doel om te beoordelen of de output dat doel werkelijk bereikt — vereist minimaal sonnet. Op haiku worden subtiele gaps gemist die later als storingen terugkomen.

**Vuistregel:** Verifier minimaal op sonnet voor fasen met complexe success criteria. Haiku alleen voor fasen met triviale verificatie (bestand bestaat, test slaagt).

---

## Kopieerbaar template: mixed strategie

De mixed strategie (strategie 3) is voor de meeste langlopende projecten de optimale keuze: goedkoopste configuratie met behoud van planningskwaliteit.

```json
{
  "model_profile": "budget",
  "model_overrides": {
    "gsd-planner": "opus"
  }
}
```

Wissel naar strategie 2 (balanced + executor override) voor individuele complexe fasen. Wissel naar quality alleen voor fasen met echte architecturele onzekerheid.

---

## Praktische workflow

1. **Start het project op balanced.** Dit is de standaard en voor de meeste projecten de juiste keuze.
2. **Na fase 1-2:** beoordeel of de resterende fasen standaard executie zijn. Zo ja: blijf op balanced of schakel naar mixed strategie.
3. **Per fase:** vraag jezelf af of er een agent is die beter moet presteren. Zo ja: override. Zo nee: profiel volstaat.
4. **Na elke profielswitch of override:** verifieer met `/gsd:config-show` dat de configuratie klopt.
5. **Na een complexe fase:** verwijder overrides die niet meer nodig zijn.

---

## Zie ook

- [Model Selectie Optimalisatie](model-selectie-optimalisatie.md) — volledige 12x3 matrix, beslisregels per fasetype, override vs profielswitch
- [Model Selectie](../01-architectuur/model-selectie.md) — basisarchitectuur: resolveModelInternal(), inherit mechanisme, twee-traps lookup
- [Model Profiel Optimaliseren](../recepten/model-profiel-optimaliseren.md) — stap-voor-stap recept voor profielwisseling via CLI
