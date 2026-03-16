# Waves Systeem

`PAT-02 | Executie | Gerelateerd:` [Auto-Advance Chains](auto-advance-chains.md), [Command Flow](../01-architectuur/command-flow.md)

---

## Scenario

Je fase heeft vijf plannen. Plan 1 en 2 zijn onafhankelijk — ze raken verschillende bestanden en hebben elkaars output niet nodig. Plan 3 en 4 bouwen voort op plan 1, en plan 5 bouwt voort op plan 3 en 4. Als je alles sequentieel draait, wacht plan 2 nodeloos op plan 1, en plan 5 wacht op plannen die al lang klaar hadden kunnen zijn.

Waves lossen dit op door plannen te groeperen in uitvoeringsgolven. Wave 1 bevat de onafhankelijke plannen die parallel kunnen draaien. Wave 2 bevat plannen die afhankelijk zijn van wave 1-resultaten. Wave 3 bevat plannen die afhankelijk zijn van wave 2. Binnen elke wave worden plannen parallel uitgevoerd (als parallelisatie aanstaat) of sequentieel (als dat uit staat). Tussen waves is er altijd een synchronisatiepunt: wave 2 start pas als alle plannen in wave 1 klaar zijn.

Het resultaat: je fase draait in drie golven in plaats van vijf stappen. De totale doorlooptijd wordt bepaald door de langste keten van afhankelijkheden, niet door het totaal aantal plannen.

---

## Hoe Wave Discovery Werkt

GSD ontdekt de wave-indeling via het `phase-plan-index` commando. Dit is het enige integratiepunt dat je hoeft te kennen — de interne implementatie in `phase.cjs` is niet relevant voor gebruik.

```bash
PLAN_INDEX=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" phase-plan-index "${PHASE_NUMBER}")
# ← Geeft JSON terug met alle plannen, gegroepeerd per wave
```

De output heeft deze structuur:

```json
{
  "phase": "03",
  "waves": {
    "1": ["03-01", "03-02"],       // ← Onafhankelijke plannen, parallel uitvoerbaar
    "2": ["03-03", "03-04"],       // ← Afhankelijk van wave 1 resultaten
    "3": ["03-05"]                 // ← Afhankelijk van wave 2 resultaten
  },
  "plans": [
    {
      "id": "03-01",
      "wave": 1,
      "autonomous": true,
      "objective": "Schema ontwerpen",
      "files_modified": ["src/models/user.ts"],
      "task_count": 2,
      "has_summary": false         // ← false = nog niet uitgevoerd
    }
    // ... meer plannen
  ],
  "incomplete": ["03-01", "03-02", "03-03", "03-04", "03-05"],
  "has_checkpoints": false
}
```

De execute-phase orchestrator leest deze JSON en voert de waves in volgorde uit. Plannen met `has_summary: true` worden automatisch overgeslagen — zo werkt hervatting na een crash: je herstart `execute-phase`, het ontdekt welke plannen al een SUMMARY.md hebben, en gaat verder met de rest.

---

## Wave-Indeling Logica

De regels die bepalen in welke wave een plan terechtkomt:

1. **Wave 1** bevat alle plannen zonder `depends_on` — de onafhankelijke roots van je dependency-graaf.

2. **Wave N+1** bevat plannen die afhangen van resultaten uit wave N. Als plan 03-03 `depends_on: ["03-01"]` heeft en plan 03-01 in wave 1 zit, dan zit 03-03 in wave 2.

3. **Binnen een wave** worden plannen parallel uitgevoerd als `parallelization: true` in config.json staat (de default). Bij `parallelization: false` worden ze sequentieel uitgevoerd, in de volgorde van hun plan-nummer.

4. **Checkpoint-plannen** (`autonomous: false`) pauzeren de wave voor menselijke verificatie. De executor-agent stopt, presenteert de checkpoint aan de gebruiker, en wacht op een antwoord voordat de volgende wave start.

---

## Parallel vs Sequentieel: Wanneer-Keuze Criteria

Dit is de kerntabel voor wave-ontwerp. Gebruik hem bij het schrijven van je PLAN.md frontmatter:

| Situatie | Keuze | Reden |
|----------|-------|-------|
| Plannen raken verschillende bestanden | Parallel | Geen file-conflicten mogelijk |
| Plannen raken dezelfde bestanden | Sequentieel (`depends_on`) | Race conditions voorkomen |
| Plan B leest output van plan A | Sequentieel (`depends_on`) | Data-afhankelijkheid |
| Plannen zijn conceptueel onafhankelijk | Parallel | Snelheidswinst |
| Meer dan 3 parallelle agents | Overweeg sequentieel | Context-overhead bij veel agents |

De vuistregel: als twee plannen dezelfde bestanden in hun `files_modified` hebben, moeten ze in verschillende waves zitten met een expliciete `depends_on`. Als ze verschillende bestanden raken en geen data van elkaar nodig hebben, kunnen ze in dezelfde wave.

---

## Concreet Voorbeeld: Goede vs Foute Wave-Indeling

### FOUT: Alles in Wave 1

```yaml
# Plan 01: schema.prisma aanmaken           wave: 1, depends_on: []
# Plan 02: API endpoints schrijven          wave: 1, depends_on: []   # BUG!
# Plan 03: Frontend componenten bouwen      wave: 1, depends_on: []   # BUG!
```

**Gevolg:** Drie agents starten tegelijk. Plan 02 probeert API endpoints te schrijven die `schema.prisma` importeren — maar dat bestand wordt op hetzelfde moment nog geschreven door plan 01. Plan 02 faalt, of erger: het schrijft endpoints gebaseerd op een half-af schema. Plan 03 probeert frontend te bouwen die de API aanroept — maar de API bestaat nog niet. Cascadefalen.

### GOED: Correcte Dependencies

```yaml
# Plan 01: schema.prisma                    wave: 1, depends_on: []
# Plan 02: API endpoints                    wave: 2, depends_on: ["01-01"]
# Plan 03: Frontend componenten             wave: 3, depends_on: ["01-02"]
```

**Gevolg:** Plan 01 draait eerst. Als het klaar is, start plan 02 met een volledig schema. Als plan 02 klaar is, start plan 03 met een werkende API. Elke stap bouwt op een stabiele basis.

### NOG BETER: Parallelle Onafhankelijke Werk + Dependencies

```yaml
# Plan 01: schema.prisma                    wave: 1, depends_on: []
# Plan 02: Shared UI componenten            wave: 1, depends_on: []
# Plan 03: API endpoints                    wave: 2, depends_on: ["01-01"]
# Plan 04: Frontend pagina's                wave: 3, depends_on: ["01-02", "01-03"]
```

**Gevolg:** Plan 01 (schema) en plan 02 (UI componenten) draaien parallel in wave 1 — ze raken verschillende bestanden. Plan 03 (API) wacht op het schema. Plan 04 (frontend) wacht op zowel de API als de UI componenten. Maximale parallellisatie met correcte afhankelijkheden.

---

## PLAN.md Frontmatter Referentie

Dit zijn de velden in een PLAN.md die de wave-indeling bepalen:

```yaml
---
phase: 03-geavanceerde-patronen
plan: 02
type: execute
wave: 2                              # ← In welke wave dit plan zit
depends_on: ["03-01", "03-02"]       # ← Welke plannen eerst klaar moeten zijn
autonomous: true                     # ← false = checkpoint, pauzeert voor menselijke input
files_modified:                      # ← Welke bestanden dit plan aanraakt
  - naslagwerk/03-patronen/waves-systeem.md
  - naslagwerk/03-patronen/auto-advance-chains.md
---
```

Hoe execute-phase deze velden leest:

- **`wave`**: Bepaalt de groepering. Plannen met hetzelfde wave-nummer worden samen uitgevoerd.
- **`depends_on`**: Lijst van plan-IDs die eerst een SUMMARY.md moeten hebben. Dit is de harde dependency: als een van deze plannen faalt, kan dit plan niet starten.
- **`autonomous`**: Als `false`, stopt de executor na dit plan en presenteert een checkpoint aan de gebruiker. Gebruikt voor plannen die menselijke verificatie of een handmatige actie vereisen (bijvoorbeeld: "deploy naar staging en test handmatig").
- **`files_modified`**: Informatief voor de planner en checker. Wordt niet gebruikt voor automatische wave-berekening, maar is cruciaal voor het ontwerpen van correcte dependencies — als twee plannen dezelfde bestanden listen, moeten ze in verschillende waves.

---

## Kopieerbaar Template: Een Fase met 3 Waves

Kopieer dit als startpunt voor je eigen fase-indeling en pas de bestanden en afhankelijkheden aan:

```yaml
# Plan 01 frontmatter — Wave 1 (onafhankelijk)
---
wave: 1
depends_on: []
autonomous: true
files_modified:
  - src/models/user.ts
  - src/models/product.ts
---

# Plan 02 frontmatter — Wave 1 (onafhankelijk, parallel met plan 01)
---
wave: 1
depends_on: []
autonomous: true
files_modified:
  - src/utils/validation.ts
  - src/utils/formatting.ts
---

# Plan 03 frontmatter — Wave 2 (afhankelijk van beide wave 1 plannen)
---
wave: 2
depends_on: ["01-01", "01-02"]
autonomous: true
files_modified:
  - src/app/dashboard.tsx
  - src/app/api/routes.ts
---

# Plan 04 frontmatter — Wave 2, checkpoint (menselijke verificatie)
---
wave: 2
depends_on: ["01-01"]
autonomous: false
files_modified:
  - deployment/staging.yml
---

# Plan 05 frontmatter — Wave 3 (afhankelijk van wave 2)
---
wave: 3
depends_on: ["01-03", "01-04"]
autonomous: true
files_modified:
  - src/app/integration-tests.ts
---
```

---

## Config: Parallelisatie Aan/Uit

Standaard staat parallelisatie aan (`true`). Plannen binnen dezelfde wave draaien dan gelijktijdig. Je kunt dit uitschakelen:

```json
// config.json: parallelisatie uitschakelen
{
  "parallelization": false
}
```

**Wanneer uitschakelen:**

- **Resource-constrained machines** — meerdere parallelle Claude-agents verbruiken significant geheugen en CPU.
- **Debugging** — als een wave faalt en je wilt precies zien welk plan het probleem veroorzaakt, is sequentiele executie makkelijker te traceren.
- **Overlappende bestanden** — als je wave-indeling niet perfect is en plannen toch dezelfde bestanden raken, voorkomt sequentiele executie race conditions (al is de betere oplossing: fix je dependencies).

Let op: dit schakelt parallelisatie uit voor ALLE waves in de fase. Er is geen per-wave instelling.

---

## Execute-Phase: Wave Executie in de Praktijk

Zo rapporteert execute-phase de wave-uitvoering:

```
## Execution Plan

**Phase 3: Geavanceerde Patronen** — 5 plans across 3 waves

| Wave | Plans | What it builds |
|------|-------|----------------|
| 1 | 03-01, 03-02 | Model selectie docs, waves systeem docs |
| 2 | 03-03, 03-04 | CLAUDE.md patterns, MCP integratie |
| 3 | 03-05 | Recovery en token management |
```

Na elke wave rapporteert de orchestrator wat er gebouwd is en wat het volgende wave mogelijk maakt. Bij een falen in een wave krijg je de keuze: "Retry plan?" of "Continue with remaining waves?" — waarbij je moet beseffen dat afhankelijke plannen in latere waves waarschijnlijk ook falen als hun dependency niet gelukt is.

**Hervatting na crash:** Herstart gewoon `execute-phase`. Het detecteert via `has_summary` in de plan-index welke plannen al klaar zijn en gaat verder met de eerste incomplete wave. Er is geen handmatig state-management nodig.

---

## Zie Ook

- [Auto-Advance Chains](auto-advance-chains.md) — hoe waves automatisch doorschakelen naar de volgende fase
- [Command Flow](../01-architectuur/command-flow.md) — waar wave execution past in de GSD command flow
- [Config Systeem](../01-architectuur/config-systeem.md) — `parallelization` en andere relevante config keys
- [Hooks Systeem](../01-architectuur/hooks.md) — `_auto_chain_active` vlag die wave-ketens stuurt
