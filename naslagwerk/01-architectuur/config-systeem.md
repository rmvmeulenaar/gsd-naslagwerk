# Config Systeem

> **ARCH-04** — GSD versie 1.22.4 | Bronnen: `~/.claude/get-shit-done/bin/lib/config.cjs`, `core.cjs`

---

## Scenario: dot-notation en config-set

Je werkt aan een snelle iteratie en wil de researcher agent overslaan: `config-set workflow.research false`. Wat doet GSD precies met die string `workflow.research`?

Het antwoord begint bij hoe GSD config opslaat: als genest JSON in `.planning/config.json`. De sleutel `workflow.research` is geen letterlijke JSON-key — het is een **pad** door de boomstructuur, opgesplitst op punten.

Nadat je het commando hebt uitgevoerd staat dit in `.planning/config.json`:

```json
{
  "model_profile": "balanced",
  "commit_docs": true,
  "workflow": {
    "research": false,
    "plan_check": true,
    "verifier": true,
    "nyquist_validation": true
  }
}
```

Alleen `workflow.research` is veranderd. De rest van de config is onaangeroerd.

---

## Twee niveaus: project en globaal

Config bestaat op twee niveaus:

| Niveau | Pad | Wanneer geladen |
|--------|-----|-----------------|
| **Project** | `.planning/config.json` | Bij elk gsd-tools.cjs commando in een projectdirectory |
| **Globaal** | `~/.gsd/defaults.json` | Alleen bij `config-ensure-section` (aanmaken nieuw project) |

Het globale niveau bestaat zodat je persoonlijke voorkeuren — zoals `model_profile: "quality"` — automatisch op elk nieuw project van toepassing zijn. Je configureert het eenmalig via `/gsd:settings` en vergeet het.

**Belangrijk onderscheid:** De globale defaults worden alleen gebruikt als basissjabloon bij het aanmaken van een nieuw `.planning/config.json`. Daarna leest GSD uitsluitend het projectbestand. Er is geen live "merge bij elke aanroep" vanuit `~/.gsd/defaults.json`.

---

## Code snippet 1: de merge-strategie bij aanmaken

Wanneer `config-ensure-section` een nieuw `config.json` aanmaakt, worden drie lagen samengevoegd. Dit is de enige plek waar globale defaults actief worden toegepast:

```javascript
// config.cjs:52-73 — merge: hardcoded ← userDefaults bij projectaanmaak
const hardcoded = {
  model_profile: 'balanced',       // ← GSD-standaard als niemand iets configureert
  commit_docs: true,               // ← planning bestanden committen naar git
  search_gitignored: false,        // ← rg zoekt niet in .gitignore bestanden
  branching_strategy: 'none',      // ← geen automatische git branches
  workflow: {
    research: true,
    plan_check: true,
    verifier: true,
    nyquist_validation: true,
  },
  parallelization: true,
};
const defaults = {
  ...hardcoded,
  ...userDefaults,                                           // ← ~/.gsd/defaults.json wint van hardcoded
  workflow: { ...hardcoded.workflow, ...(userDefaults.workflow || {}) }, // ← genest mergen
};
```

De spread-volgorde is bewust: `userDefaults` staat rechts van `hardcoded`, dus gebruikerswaarden overschrijven de GSD-standaarden. Het `workflow`-object wordt apart samengevoegd zodat je een enkel workflow-veld kunt overschrijven zonder de rest te verliezen.

---

## Code snippet 2: dot-notation traversal

Elke `config-set <pad> <waarde>` aanroep gaat door `cmdConfigSet()`. De kern is de traversal:

```javascript
// config.cjs:107-117 — dot-notation: "workflow.research" → config["workflow"]["research"]
const keys = keyPath.split('.');   // ← ["workflow", "research"]
let current = config;
for (let i = 0; i < keys.length - 1; i++) {
  const key = keys[i];
  if (current[key] === undefined || typeof current[key] !== 'object') {
    current[key] = {};             // ← maak tussenliggende objecten aan als ze niet bestaan
  }
  current = current[key];          // ← daal een niveau dieper
}
current[keys[keys.length - 1]] = parsedValue; // ← stel eindwaarde in op het diepste niveau
```

Dit werkt voor elk nestingsniveau: `workflow.research`, `model_overrides.gsd-executor`, en hypothetisch `a.b.c.d`. Ontbrekende tussenliggende objecten worden automatisch aangemaakt.

**Typeconversie:** Vóór de traversal parseert GSD de waarde:
- `"true"` / `"false"` → `boolean`
- Getal-strings → `number`
- Alles anders → `string`

---

## Code snippet 3: migratielogica in loadConfig()

`loadConfig()` in `core.cjs` draait bij vrijwel elk gsd-tools.cjs commando. Het bevat een eenmalige migratiecheck voor de deprecated `depth` key:

```javascript
// core.cjs:89-95 — automatische migratie bij elke config load
if ('depth' in parsed && !('granularity' in parsed)) {
  const depthToGranularity = { quick: 'coarse', standard: 'standard', comprehensive: 'fine' };
  parsed.granularity = depthToGranularity[parsed.depth] || parsed.depth; // ← map old → new
  delete parsed.depth;                                                    // ← verwijder deprecated key
  try { fs.writeFileSync(configPath, JSON.stringify(parsed, null, 2), 'utf-8'); } catch {}
  // ← schrijft gemigeerde config direct terug naar disk — eenmalig
}
```

De migratie is idempotent: de `&& !('granularity' in parsed)` check voorkomt dat een al-gemigeerd bestand opnieuw wordt aangepast. Na de eerste succesvolle load is `depth` weg en `granularity` aanwezig.

**Achtergrond:** In vroege versies heette de planningsgranulariteit `depth` met waarden `quick/standard/comprehensive`. Dit is hernoemd naar `granularity` met waarden `coarse/standard/fine` voor duidelijkheid.

---

## Volledige config keys tabel

Alle ondersteunde keys in `.planning/config.json`, hun defaults, en wat ze doen:

| Key | Default | Beschrijving |
|-----|---------|-------------|
| `model_profile` | `"balanced"` | Model profiel: `quality`, `balanced`, of `budget`. Bepaalt welke modellen per agent worden gebruikt. Zie [model-selectie.md](model-selectie.md). |
| `commit_docs` | `true` | Als `true`: planning bestanden (SUMMARY.md, STATE.md, ROADMAP.md) worden automatisch gecommit na elke plan completion. Als `false`: geen enkele commit via gsd-tools. |
| `search_gitignored` | `false` | Als `true`: research agents zoeken ook in bestanden die `.gitignore` uitsluit. |
| `branching_strategy` | `"none"` | Git-branch strategie: `none` (geen branches), `phase` (branch per fase), `milestone` (branch per milestone). |
| `phase_branch_template` | `"gsd/phase-{phase}-{slug}"` | Template voor branch-namen bij `branching_strategy: phase`. |
| `milestone_branch_template` | `"gsd/{milestone}-{slug}"` | Template voor branch-namen bij `branching_strategy: milestone`. |
| `parallelization` | `true` | Als `true`: plans binnen dezelfde wave worden parallel uitgevoerd. Als `false`: sequentieel. |
| `brave_search` | `false` | Als `true` en `~/.gsd/brave_api_key` bestaat: research agents gebruiken Brave Search API. |
| `model_overrides` | `null` | Object met per-agent model overrides. Voorbeeld: `{"gsd-executor": "sonnet"}`. |
| `granularity` | (geen) | Planningsgranulariteit: `coarse`, `standard`, of `fine`. Hogere granulariteit = meer PLAN.md bestanden per fase. |
| `workflow.research` | `true` | Researcher agent spawnen bij `/gsd:plan-phase`. |
| `workflow.plan_check` | `true` | Plan-checker agent spawnen na planning om kwaliteit te beoordelen. |
| `workflow.verifier` | `true` | Verifier agent spawnen na execute-phase. |
| `workflow.nyquist_validation` | `true` | Nyquist-auditor spawnen bij research (controleert op undersampling). |
| `workflow.auto_advance` | `false` | Als `true`: automatisch doorgaan naar volgende fase na verificatie. Zie Phase 3 documentatie. |
| `workflow._auto_chain_active` | `false` | Ephemere vlag. Wordt gezet door auto-advance chains. Niet handmatig instellen. |

---

## Backwards-compatibele lookup in loadConfig()

`loadConfig()` in `core.cjs` ondersteunt zowel geneste als platte config-structuren. Dit is relevant als je ooit een oud `config.json` hebt dat `research: true` bevat in plaats van `workflow.research`:

```javascript
// core.cjs:97-103 — backwards-compatibele get helper
const get = (key, nested) => {
  if (parsed[key] !== undefined) return parsed[key];       // ← plat: research: true
  if (nested && parsed[nested.section]                     // ← genest: workflow.research: true
      && parsed[nested.section][nested.field] !== undefined) {
    return parsed[nested.section][nested.field];
  }
  return undefined;
};
// Gebruik: get('research', { section: 'workflow', field: 'research' })
```

Dit zorgt dat GSD beide configuratievormen accepteert zonder foutmeldingen.

---

## Zie ook

- **[state-management.md](state-management.md)** — `config.commit_docs` bepaalt direct het gedrag van `writeStateMd()`: als `commit_docs: false`, worden STATE.md writes niet gecommit naar git.
- **[model-selectie.md](model-selectie.md)** — de `model_profile` key en `model_overrides` bepalen welke modellen per agent worden ingezet. De volledige MODEL_PROFILES matrix staat aldaar uitgelegd.
