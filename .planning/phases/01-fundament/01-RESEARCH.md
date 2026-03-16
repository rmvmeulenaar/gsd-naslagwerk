# Phase 1: Fundament - Research

**Researched:** 2026-03-16
**Domain:** GSD framework internals — architectuur, command flow, state management, model selectie, config systeem, git integratie
**Confidence:** HIGH — alle bevindingen direct geverifieerd tegen broncode in `~/.claude/get-shit-done/`

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Code snippet strategie:**
- Geannoteerde excerpts: sleutelregels (3-15 regels) uit de werkelijke broncode met inline `// <- uitleg` annotaties
- Niet te kort (dan snap je de werking niet), niet hele functies (dan verdrinkt de lezer)
- Elke snippet bevat bestandsnaam + regelnummers als referentie: `// core.cjs:42-58`
- Pseudocode alleen als de werkelijke code te complex is voor inline uitleg
- Bij architectuurconcepten: minstens één snippet per subsysteem die het mechanisme illustreert

**Commando-documentatie format:**
- Twee lagen per commando:
  1. Referentiekaart (scanbaar): vast format met Wanneer / Waarom / Wat het doet / Varianten / Voorbeeld (max 15 regels)
  2. Deep dive (verdieping): uitgebreid blok met interne werking, code snippets, edge cases

**Architectuur-secties opbouw:**
- Use-case driven: elk subsysteem begint met een concreet scenario en ontrafel van daaruit
- Van concreet naar abstract, niet andersom
- Cross-references naar andere subsystemen waar de flow overlapt
- ARCH-01 command flow fungeert als de "rode draad" waar alle andere secties op inhaken

### Claude's Discretion
- Exacte keuze welke code snippets per concept het meest illustratief zijn
- Hoe cross-links tussen wiki-pagina's gestructureerd worden
- Volgorde van commando-categorieen binnen de commandosectie
- Keuze van scenario's per architectuursectie

### Deferred Ideas (OUT OF SCOPE)
- Recepten (stap-voor-stap walkthroughs) -- Phase 2
- Niet-software toepassingen en scenario's -- Phase 2
- Geavanceerde patronen (waves, auto-advance, token management) -- Phase 3
- Wiki cross-link validatie en boekformat generatie -- Phase 4
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| ARCH-01 | Volledige command flow: commando -> workflow -> agent -> tool | Init compound commands + workflow MD bestanden gedocumenteerd |
| ARCH-02 | gsd-tools.cjs anatomie met code snippets | CLI router switch/case volledig in kaart |
| ARCH-03 | State management: STATE.md structuur, YAML frontmatter sync, progression engine | state.cjs volledig geanalyseerd |
| ARCH-04 | Config systeem: config.json, dot-notation, global defaults, migraties | config.cjs + loadConfig() volledig gedocumenteerd |
| ARCH-05 | Model selectie matrix: 12 agents x 3 profielen, override mechanisme | MODEL_PROFILES tabel verbatim uit core.cjs |
| ARCH-06 | Context rot mechanisme: waarom /clear werkt | Orchestrator context window strategie uit workflow bestanden |
| ARCH-07 | @file: protocol voor grote payloads | output() functie in core.cjs exact gedocumenteerd |
| ARCH-08 | Phase numbering systeem: integer, letter suffix, decimal, sorting | comparePhaseNum() functie volledig geanalyseerd |
| ARCH-09 | Git integratie: commit wrapper, gitignore check, branch strategieen | cmdCommit() + planning-config.md referentie gedocumenteerd |
| ARCH-10 | Hooks systeem: event-driven automatisering | SessionStart hook (gsd-check-update.js) + Claude Code hooks architectuur |
| CMD-01 | Alle 30+ commando's individueel gedocumenteerd | Volledige command inventory gebouwd vanuit gsd-tools.cjs header + workflows directory |
| CMD-02 | Drie varianten per commando | Variant mechanisme via suffix-naming en aparte workflow bestanden |
| CMD-03 | Interne werking per commando: wat init doet, welke context het laadt | Alle 12 init compound commands geanalyseerd |
| CMD-04 | Decision trees: welk commando in welke situatie | Scenario-matrix gebouwd uit GSD-HANDLEIDING.md + workflow bestanden |
| CMD-05 | Commando categorieen geordend | 8 categorieen geidentificeerd uit GSD-HANDLEIDING.md + source |
</phase_requirements>

---

## Summary

GSD (Get Shit Done) versie 1.22.4 is een skill-gebaseerd projectmanagement-systeem voor Claude Code dat leeft in `~/.claude/get-shit-done/`. De architectuur bestaat uit drie lagen: (1) `/gsd:command` commando's die Claude Code vertalen naar workflow bestanden, (2) workflow bestanden (Markdown met XML-tags) die orchestrators instrueren, en (3) `gsd-tools.cjs` — een Node.js CLI van ~600 regels die alle infrastructurele taken afhandelt zodat agents lean blijven.

De kernarchitectuur draait om context-efficientie. Elke orchestrator laadt exact een "init" compound command (`node gsd-tools.cjs init execute-phase 1`) dat alle benodigde context bundelt als JSON. Agents krijgen een frisse 200k context window — de orchestrator houdt zichzelf op 10-15% gebruik. Dit is het "context rot" probleem opgelost door design: `/clear` gevolgd door een nieuw commando geeft elke volgende workflow maximale context.

State management is dubbel: STATE.md is voor mensen leesbaar (markdown), maar bevat ook YAML frontmatter die machine-leesbaar is via `state json`. Elke STATE.md write synchroniseert automatisch de frontmatter via `writeStateMd()` — de enige publieke schrijffunctie. Het config systeem ondersteunt zowel plat als genest JSON met dot-notation get/set, globale defaults op `~/.gsd/defaults.json`, en automatische migratie van deprecated keys.

**Primary recommendation:** Gebruik `init execute-phase` als central use-case voor ARCH-01 architectuuruitleg — het toont in een flow: config laden, model resolven, phase vinden, branch berekenen, @file: protocol bij grote output. Alle 15 requirements zijn volledig verifieerbaar tegen de broncode.

---

## Source Architecture

### Bestanden en hun rol

```
~/.claude/get-shit-done/
|-- bin/
|   |-- gsd-tools.cjs          <- CLI entry point (600 regels), switch/case router
|   `-- lib/
|       |-- core.cjs           <- Gedeelde utils: MODEL_PROFILES, output(), loadConfig(), comparePhaseNum()
|       |-- state.cjs          <- STATE.md CRUD + progression engine + frontmatter sync
|       |-- config.cjs         <- config.json CRUD met dot-notation
|       |-- phase.cjs          <- Phase lifecycle: add, insert, remove, complete, find
|       |-- init.cjs           <- 12 compound init commands (de "context bundlers")
|       |-- commands.cjs       <- Standalone utility commands (commit, slug, timestamp, etc.)
|       |-- roadmap.cjs        <- ROADMAP.md parse en update operaties
|       |-- verify.cjs         <- Verification suite (summary, plan structure, health)
|       |-- milestone.cjs      <- Milestone complete + requirements mark-complete
|       |-- template.cjs       <- Template fill voor PLAN.md, SUMMARY.md, VERIFICATION.md
|       `-- frontmatter.cjs    <- YAML frontmatter extract/reconstruct voor alle .md bestanden
|-- workflows/                 <- 30+ workflow .md bestanden (orchestrator instructies)
|-- references/                <- Referentie .md bestanden voor agents
|-- templates/                 <- PLAN.md, SUMMARY.md, VERIFICATION.md templates
|-- VERSION                    <- "1.22.4"
`-- GSD-HANDLEIDING.md         <- Bestaande gebruikershandleiding (318 regels)
```

---

## Architecture Patterns

### ARCH-01: Volledige Command Flow

**Use-case scenario:** Wat gebeurt er als je `/gsd:execute-phase 1` typt?

```
Stap 1: Claude Code herkent /gsd:execute-phase als skill commando
         |
Stap 2: ~/.claude/get-shit-done/workflows/execute-phase.md wordt geladen
         | (orchestrator leest het workflow bestand)
Stap 3: Orchestrator voert init compound command uit:
         node gsd-tools.cjs init execute-phase 1
         -> Bundelt: config, model names, phase info, plan inventory, branch config
         -> Output: JSON object (of @file: pad als >50KB)
         |
Stap 4: Orchestrator parseert JSON, spawnt gsd-executor Task() agents
         Task(subagent_type="gsd-executor", model="sonnet", prompt="...")
         |
Stap 5: Elke executor agent leest zijn PLAN.md, voert taken uit, commit, schrijft SUMMARY.md
         |
Stap 6: Orchestrator verifica via gsd-tools.cjs: verify-summary, verify artifacts
         |
Stap 7: Orchestrator roept `phase complete` aan -> updatet ROADMAP.md + STATE.md
```

**De init compound command is de sleutel.** Zonder `init execute-phase` zou elke workflow zelf config lezen, phase zoeken, models resolven -- dat is 5-10 afzonderlijke bash calls. Met init: een call, een JSON.

Snippet uit init.cjs (cmdInitExecutePhase, regels 10-81):
```javascript
// init.cjs:26-72 -- de "context bundler" voor execute-phase
const result = {
  executor_model: resolveModelInternal(cwd, 'gsd-executor'),  // <- model op basis van profiel
  verifier_model: resolveModelInternal(cwd, 'gsd-verifier'),
  commit_docs: config.commit_docs,                            // <- commit toggle
  parallelization: config.parallelization,                    // <- parallel of sequentieel
  branching_strategy: config.branching_strategy,              // <- git strategie
  phase_dir: phaseInfo?.directory || null,                    // <- pad naar fase dir
  plans: phaseInfo?.plans || [],                              // <- alle plan bestanden
  incomplete_plans: phaseInfo?.incomplete_plans || [],        // <- alleen onafgemaakte plannen
  branch_name: /* berekend op basis van strategie */,         // <- pre-computed branch naam
};
output(result, raw);                                          // <- naar stdout als JSON
```

**Drie soorten agents die spawnen vanuit workflows:**
1. `gsd-executor` -- voert plan taken uit, schrijft code, maakt commits
2. `gsd-verifier` -- verifieert of de fase haar goal bereikt heeft
3. `gsd-planner` / `gsd-phase-researcher` / `gsd-plan-checker` -- bij plan-phase

### ARCH-02: gsd-tools.cjs Anatomie

De CLI heeft een entry point (`main()`) met een switch/case router op het eerste argument.

Snippet uit gsd-tools.cjs (regels 143-178):
```javascript
// gsd-tools.cjs:143-178 -- de CLI router
async function main() {
  const args = process.argv.slice(2);

  // Optionele --cwd override voor subagents die buiten project root draaien
  let cwd = process.cwd();
  const cwdEqArg = args.find(arg => arg.startsWith('--cwd='));  // <- --cwd=path of --cwd path
  // ... cwd normalisatie ...

  const rawIndex = args.indexOf('--raw');  // <- --raw: geeft ruwe string ipv JSON
  const raw = rawIndex !== -1;

  const command = args[0];

  switch (command) {         // <- router op eerste arg
    case 'state':     /* state subcommands */ break;
    case 'init':      /* compound init commands */ break;
    case 'commit':    /* git commit wrapper */ break;
    // ... 20+ andere cases ...
    default:
      error(`Unknown command: ${command}`);
  }
}
main();
```

**Kritieke design keuzes:**
- `--raw` flag: output als ruwe string (voor bash variabelen) ipv JSON
- `--cwd` flag: subagents kunnen buiten working directory draaien
- Alle library modules zijn CommonJS (.cjs) voor Node.js compatibiliteit zonder transpilatie

**Categorieen van commands in gsd-tools.cjs:**

| Categorie | Commands |
|-----------|----------|
| State CRUD | state load/json/update/get/patch/advance-plan/record-metric/update-progress/add-decision/add-blocker/resolve-blocker/record-session |
| Model | resolve-model |
| Phase queries | find-phase, phase-plan-index, phases list |
| Phase lifecycle | phase next-decimal/add/insert/remove/complete |
| Roadmap | roadmap get-phase/analyze/update-plan-progress |
| Requirements | requirements mark-complete |
| Milestone | milestone complete |
| Git | commit |
| Config | config-ensure-section, config-set, config-get |
| Compound init | init execute-phase/plan-phase/new-project/new-milestone/quick/resume/verify-work/phase-op/todos/milestone-op/map-codebase/progress |
| Verification | verify-summary, verify plan-structure/phase-completeness/references/commits/artifacts/key-links, validate consistency/health |
| Scaffolding | scaffold context/uat/verification/phase-dir |
| Templates | template fill/select |
| Frontmatter | frontmatter get/set/merge/validate |
| Utilities | generate-slug, current-timestamp, list-todos, verify-path-exists, history-digest, summary-extract, websearch, progress, todo complete, state-snapshot |

**Totaal: ~55 atomic commands + 12 compound init commands = 67 gsd-tools.cjs operations**

### ARCH-03: State Management

STATE.md heeft twee representaties die altijd in sync zijn:

**1. YAML frontmatter (machine-readable):**
```yaml
---
gsd_state_version: '1.0'
milestone: v1.0
current_phase: '1'
status: planning
progress:
  total_phases: 4
  completed_phases: 0
---
```

**2. Markdown body (human-readable):**
```markdown
## Current Position
Phase: 1 of 4 (Fundament)
...
```

**De synchronisatie-engine:**

Snippet uit state.cjs (regels 679-682):
```javascript
// state.cjs:679-682 -- ALLE STATE.md writes gaan via deze functie
function writeStateMd(statePath, content, cwd) {
  const synced = syncStateFrontmatter(content, cwd);  // <- herbereken frontmatter
  fs.writeFileSync(statePath, synced, 'utf-8');        // <- schrijf atomisch
}
```

Snippet uit state.cjs (regels 558-662) -- de frontmatter builder:
```javascript
// state.cjs:558-662 -- buildStateFrontmatter() leest uit markdown body
function buildStateFrontmatter(bodyContent, cwd) {
  const currentPhase = stateExtractField(bodyContent, 'Current Phase');
  // ... extract alle velden uit markdown body ...
  // Normaliseer status naar: planning/discussing/executing/verifying/paused/completed/unknown
  let normalizedStatus = status || 'unknown';
  if (statusLower.includes('ready to execute')) normalizedStatus = 'executing';
  // ... tel plans/summaries op disk voor progress percentages ...
  return fm;  // <- YAML-klaar object
}
```

**Veldextractie ondersteunt twee formats:**
- `**Field:** value` (bold format -- standaard in STATE.md)
- `Field: value` (plain format -- legacy)

Snippet uit state.cjs (regels 196-208):
```javascript
// state.cjs:196-208 -- veld vervangen, ondersteunt beide formats
function stateReplaceField(content, fieldName, newValue) {
  const boldPattern = new RegExp(`(\*\*${escaped}:\*\*\s*)(.*)`, 'i');
  if (boldPattern.test(content)) {
    return content.replace(boldPattern, (_match, prefix) => `${prefix}${newValue}`);
  }
  const plainPattern = new RegExp(`(^${escaped}:\s*)(.*)`, 'im');
  if (plainPattern.test(content)) {
    return content.replace(plainPattern, (_match, prefix) => `${prefix}${newValue}`);
  }
  return null;  // <- null als veld niet gevonden
}
```

### ARCH-04: Config Systeem

Config leeft op twee niveaus:
1. **Projectniveau:** `.planning/config.json`
2. **Globaal niveau:** `~/.gsd/defaults.json` (opgeslagen via `/gsd:settings`)

**Config merge strategie** (config.cjs regels 52-73):
```javascript
// config.cjs:52-73 -- merge: hardcoded defaults <- user globals
const hardcoded = {
  model_profile: 'balanced',
  commit_docs: true,
  search_gitignored: false,
  branching_strategy: 'none',
  workflow: { research: true, plan_check: true, verifier: true, nyquist_validation: true },
  parallelization: true,
  brave_search: false,
};
const defaults = {
  ...hardcoded,
  ...userDefaults,             // <- ~/.gsd/defaults.json overschrijft hardcoded
  workflow: { ...hardcoded.workflow, ...(userDefaults.workflow || {}) },
};
```

**Automatische migratie** -- deprecated `depth` key wordt omgezet naar `granularity`:
```javascript
// core.cjs:90-95 -- migratielogica bij elke config load
if ('depth' in parsed && !('granularity' in parsed)) {
  const depthToGranularity = { quick: 'coarse', standard: 'standard', comprehensive: 'fine' };
  parsed.granularity = depthToGranularity[parsed.depth] || parsed.depth;
  delete parsed.depth;  // <- verwijder deprecated key
  // Schrijft gemigeerde config terug naar disk
}
```

**Dot-notation CRUD** -- `config-set workflow.research false`:
```javascript
// config.cjs:107-117 -- dot-notation traversal
const keys = keyPath.split('.');
let current = config;
for (let i = 0; i < keys.length - 1; i++) {
  const key = keys[i];
  if (current[key] === undefined || typeof current[key] !== 'object') {
    current[key] = {};     // <- maak tussenliggende objecten aan als nodig
  }
  current = current[key];
}
current[keys[keys.length - 1]] = parsedValue;  // <- stel eindwaarde in
```

**Alle config keys (met defaults):**

| Key | Default | Beschrijving |
|-----|---------|-------------|
| `model_profile` | `'balanced'` | Model profiel: quality/balanced/budget |
| `commit_docs` | `true` | Planning bestanden committen naar git |
| `search_gitignored` | `false` | rg searches ook in .gitignored bestanden |
| `branching_strategy` | `'none'` | Git branches: none/phase/milestone |
| `phase_branch_template` | `'gsd/phase-{phase}-{slug}'` | Branch naam template |
| `milestone_branch_template` | `'gsd/{milestone}-{slug}'` | Branch naam template |
| `workflow.research` | `true` | Researcher spawnen bij plan-phase |
| `workflow.plan_check` | `true` | Plan checker spawnen bij plan-phase |
| `workflow.verifier` | `true` | Verifier spawnen bij execute-phase |
| `workflow.nyquist_validation` | `true` | Validation architecture in research |
| `workflow.auto_advance` | `false` | Automatisch doorschakelen naar volgende fase |
| `workflow._auto_chain_active` | `false` | Ephemeer: active auto-advance chain vlag |
| `parallelization` | `true` | Plans parallel uitvoeren binnen wave |
| `brave_search` | `false` | Brave Search API inschakelen |
| `model_overrides` | `null` | Per-agent model overrides |

### ARCH-05: Model Selectie Matrix

Verbatim uit core.cjs (regels 18-31):
```javascript
// core.cjs:18-31 -- de volledige MODEL_PROFILES tabel
const MODEL_PROFILES = {
  'gsd-planner':              { quality: 'opus', balanced: 'opus',   budget: 'sonnet' },
  'gsd-roadmapper':           { quality: 'opus', balanced: 'sonnet', budget: 'sonnet' },
  'gsd-executor':             { quality: 'opus', balanced: 'sonnet', budget: 'sonnet' },
  'gsd-phase-researcher':     { quality: 'opus', balanced: 'sonnet', budget: 'haiku'  },
  'gsd-project-researcher':   { quality: 'opus', balanced: 'sonnet', budget: 'haiku'  },
  'gsd-research-synthesizer': { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku' },
  'gsd-debugger':             { quality: 'opus', balanced: 'sonnet', budget: 'sonnet' },
  'gsd-codebase-mapper':      { quality: 'sonnet', balanced: 'haiku', budget: 'haiku'  },
  'gsd-verifier':             { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku'  },
  'gsd-plan-checker':         { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku'  },
  'gsd-integration-checker':  { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku'  },
  'gsd-nyquist-auditor':      { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku'  },
};
```

**Resolution logica** (core.cjs regels 367-382):
```javascript
// core.cjs:367-382 -- twee-traps model lookup
function resolveModelInternal(cwd, agentType) {
  const config = loadConfig(cwd);

  // Trap 1: per-agent override in config.model_overrides
  const override = config.model_overrides?.[agentType];
  if (override) {
    return override === 'opus' ? 'inherit' : override;  // <- 'opus' -> 'inherit' (zie noot)
  }

  // Trap 2: profiel lookup
  const profile = config.model_profile || 'balanced';
  const agentModels = MODEL_PROFILES[agentType];
  if (!agentModels) return 'sonnet';                    // <- onbekende agent -> sonnet fallback
  const resolved = agentModels[profile] || agentModels['balanced'] || 'sonnet';
  return resolved === 'opus' ? 'inherit' : resolved;   // <- 'opus' -> 'inherit'
}
```

**Waarom `inherit` en niet `opus`?**
Claude Code's `"opus"` string verwijst naar een specifieke versie. Organisaties kunnen oudere opus versies blokkeren. `'inherit'` laat de agent de gebruikers geconfigureerde opus-versie erven -- vermijdt versieconflicten en stille fallbacks naar Sonnet. (Bron: `references/model-profiles.md`, regels 77-94)

**Profile filosofie:**
- `quality`: Opus voor beslissingen (planner/executor/researcher), Sonnet voor verificatie
- `balanced` (default): Opus alleen voor gsd-planner, Sonnet voor executie/research, Haiku voor lichte taken
- `budget`: Sonnet voor schrijfwerk, Haiku voor research/verificatie

### ARCH-06: Context Rot Mechanisme

**Waarom context rot bestaat:**
Claude Code's Bash tool heeft een buffer van ~50KB. Een typische sessie van research + planning + executie kan 100-200KB aan context opbouwen. Dit beinvloedt de kwaliteit van volgende beslissingen doordat eerdere (nu irrelevante) context de aandacht verdunt.

**Hoe GSD dit oplost:**

1. **Orchestrator houdt zichzelf lean (10-15% context)** -- workflows instrueren expliciet: "Pass paths only -- executors read files themselves with their fresh 200k context."

2. **`/clear` + nieuw commando = frisse 200k window** -- elke workflow begint met een init compound command dat alle relevante context opnieuw laadt. Er is geen context-state die verloren gaat: STATE.md, ROADMAP.md, en PLAN.md bestanden op disk bewaren de voortgang.

3. **Subagents krijgen altijd een eigen frisse context** -- `Task()` subagents beginnen met een leeg context window. De orchestrator geeft alleen paden mee, geen volledige content.

Bewijs uit execute-phase.md:
```
<!-- execute-phase.md -- context efficiency sectie -->
Orchestrator: ~10-15% context. Subagents: fresh 200k each.
No polling (Task blocks). No context bleed.
```

**Praktisch gevolg:** `/clear` tussen `/gsd:plan-phase` en `/gsd:execute-phase` is aanbevolen en zelfs aangeduid in de workflow output. Het verliest geen werk omdat alle work-in-progress in bestanden staat.

### ARCH-07: @file: Protocol

Wanneer gsd-tools.cjs een JSON output produceert die groter is dan 50KB, schrijft het naar een temp file en output alleen een pad:

Snippet uit core.cjs (regels 35-51):
```javascript
// core.cjs:35-51 -- @file: protocol voor grote payloads
function output(result, raw, rawValue) {
  const json = JSON.stringify(result, null, 2);
  // Grote payloads overschrijden Claude Code's Bash tool buffer (~50KB).
  // Schrijf naar tmpfile en output pad met @file: prefix zodat callers het detecteren.
  if (json.length > 50000) {
    const tmpPath = path.join(require('os').tmpdir(), `gsd-${Date.now()}.json`);
    fs.writeFileSync(tmpPath, json, 'utf-8');
    process.stdout.write('@file:' + tmpPath);  // <- trigger voor caller
  } else {
    process.stdout.write(json);               // <- normaal pad
  }
  process.exit(0);
}
```

**Hoe callers dit afhandelen** (standaard patroon uit ALLE GSD workflows):
```bash
# Standaard patroon in ALLE GSD workflows
INIT=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" init execute-phase "${PHASE}")
if [[ "$INIT" == @file:* ]]; then INIT=$(cat "${INIT#@file:}"); fi
# Nu bevat $INIT altijd de JSON content, ongeacht grootte
```

**Drempelwaarde:** exact 50.000 bytes, hardcoded in core.cjs regel 42.

### ARCH-08: Phase Numbering Systeem

GSD ondersteunt drie phase identifier formats:
- **Integer:** `1`, `2`, `12` -- standaard geplande fasen
- **Letter suffix:** `12A`, `12B` -- parallelle varianten van een fase
- **Decimal:** `2.1`, `3.1.2` -- urgent tussengeschoven werk

**Sorteervolgorde:** `12 < 12A < 12B < 12.1 < 12.1.2 < 12.2 < 13`

De `comparePhaseNum()` functie in core.cjs (regels 186-212):
```javascript
// core.cjs:186-212 -- de volledige phase sortering in een functie
function comparePhaseNum(a, b) {
  // Regex: groep 1=integer deel, groep 2=letter (optioneel), groep 3=decimal delen
  const pa = String(a).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);
  const pb = String(b).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);
  if (!pa || !pb) return String(a).localeCompare(String(b));

  const intDiff = parseInt(pa[1], 10) - parseInt(pb[1], 10);
  if (intDiff !== 0) return intDiff;    // <- eerst op integer deel sorteren

  // Geen letter sorteert VOOR letter: 12 < 12A < 12B
  const la = (pa[2] || '').toUpperCase();
  const lb = (pb[2] || '').toUpperCase();
  if (la !== lb) {
    if (!la) return -1;   // <- geen letter < letter
    if (!lb) return 1;
    return la < lb ? -1 : 1;
  }

  // Segment-voor-segment decimal: 12A < 12A.1 < 12A.1.2 < 12A.2
  const aDecParts = pa[3] ? pa[3].slice(1).split('.').map(Number) : [];
  const bDecParts = pb[3] ? pb[3].slice(1).split('.').map(Number) : [];
  if (aDecParts.length === 0 && bDecParts.length > 0) return -1;  // <- 12 < 12.1
  // ... element-voor-element vergelijking ...
}
```

**Directory naamgeving:** Phase directories krijgen zero-padded prefix: `01-naam`, `12A-naam`, `02.1-naam`. De `normalizePhaseName()` functie zorgt voor consistente opslag (`1` -> `01`, `12a` -> `12A`).

**Bij fase verwijderen:** `phase remove` hernoemt automatisch:
- Integer verwijdering (fase 3 weg): alle hogere fasen -1 (fase 4 -> fase 3, etc.)
- Decimal verwijdering (fase 3.2 weg): alleen hogere sibling decimals (fase 3.3 -> fase 3.2)

### ARCH-09: Git Integratie

**De commit wrapper** (commands.cjs regels 216-262):

```javascript
// commands.cjs:216-262 -- volledige commit wrapper met twee checks
function cmdCommit(cwd, message, files, raw, amend) {
  const config = loadConfig(cwd);

  // Check 1: commit_docs config
  if (!config.commit_docs) {
    output({ committed: false, reason: 'skipped_commit_docs_false' });
    return;   // <- stil skippen als commit_docs=false
  }

  // Check 2: is .planning gitignored?
  if (isGitIgnored(cwd, '.planning')) {    // <- gebruikt git check-ignore --no-index
    output({ committed: false, reason: 'skipped_gitignored' });
    return;   // <- stil skippen als .planning in .gitignore staat
  }

  // Stage files (default: .planning/)
  const filesToStage = files && files.length > 0 ? files : ['.planning/'];
  for (const file of filesToStage) {
    execGit(cwd, ['add', file]);
  }
  const commitResult = execGit(cwd, ['commit', '-m', message]);
  // ... hash ophalen en return ...
}
```

**Gitignore check -- de --no-index truc** (core.cjs regels 134-148):
```javascript
// core.cjs:134-148 -- git check-ignore met --no-index
function isGitIgnored(cwd, targetPath) {
  try {
    // --no-index: checkt .gitignore regels ONGEACHT of bestand getrackt is.
    // Zonder dit: git check-ignore geeft "not ignored" voor getrackte bestanden,
    // ook als .gitignore ze expliciet noemt. Veelgemaakte bron van verwarring.
    execSync('git check-ignore -q --no-index -- ' + targetPath, { cwd, stdio: 'pipe' });
    return true;   // <- exit code 0 = genegeerd
  } catch {
    return false;  // <- exit code 1 = niet genegeerd
  }
}
```

**Drie branch strategieen:**

| Strategie | Branch aangemaakt | Scope | Branch naam voorbeeld |
|-----------|-------------------|-------|----------------------|
| `none` (default) | Nooit | Direct op huidige branch | -- |
| `phase` | Bij execute-phase start | Een fase | `gsd/phase-03-authentication` |
| `milestone` | Bij eerste execute-phase | Hele milestone | `gsd/v1.0-mvp` |

Branch namen worden pre-computed in `init execute-phase` via template substitutie (init.cjs regels 55-63).

### ARCH-10: Hooks Systeem

**Bevinding (MEDIUM confidence):** GSD heeft geen eigen ingebouwd hooks systeem met event types zoals `before_execute` of `after_plan`. Dit is een gap ten opzichte van wat de requirements impliceren.

**Wat wel bestaat:**

1. **Claude Code SessionStart hook** -- GSD installeert `gsd-check-update.js` als een Claude Code SessionStart hook. Dit controleert bij elke nieuwe sessie of er een update beschikbaar is. Dit is een Claude Code feature, geen GSD-specifieke hooks API.

2. **STATE.md frontmatter als integration point** -- De frontmatter is ontworpen "to allow hooks and scripts to read state reliably via `state json` instead of fragile regex parsing" (commentaar state.cjs). Externe scripts of CI pipelines kunnen `gsd-tools state json` aanroepen en structured data krijgen.

3. **`workflow._auto_chain_active`** -- Een ephemere config vlag die fungeert als event propagation mechanisme: auto-advance chains zetten deze vlag, elke workflow leest hem bij start.

**Documentatie aanpak:** ARCH-10 moet eerlijk rapporteren wat er is: het hooks systeem bestaat uit Claude Code's eigen hook mechanism + de STATE.md frontmatter als read interface voor externe scripts. Geen rijke event-driven callback API.

---

## Command Inventory (CMD-01, CMD-02, CMD-05)

### Volledige command lijst

**Projectstart (3 commando's):**
```
/gsd:new-project          -- Nieuw project opzetten
/gsd:map-codebase         -- Bestaande code analyseren
/gsd:new-milestone        -- Nieuwe milestone starten
```

**Fase Voorbereiden (3 commando's):**
```
/gsd:discuss-phase N           -- Jouw visie en voorkeuren vastleggen in CONTEXT.md
/gsd:research-phase N          -- Diep technisch onderzoek (standalone)
/gsd:list-phase-assumptions N  -- Laat zien wat Claude van plan is
```

**Fase Plannen & Uitvoeren (3 commando's):**
```
/gsd:plan-phase N         -- PLAN.md bestanden aanmaken
/gsd:validate-phase N     -- Test-architectuur valideren (wave 0)
/gsd:execute-phase N      -- Alle plannen uitvoeren
```

**Testen & Debuggen (3 commando's):**
```
/gsd:verify-work N        -- Interactieve UAT
/gsd:diagnose-issues      -- Systematisch debuggen
/gsd:add-tests N          -- Extra tests toevoegen
```

**Snelle Taken (1 commando + flags):**
```
/gsd:quick [beschrijving]            -- Kleine taak direct
/gsd:quick --discuss [beschrijving]  -- Quick met discussie
/gsd:quick --full [beschrijving]     -- Quick met verificatie
```

**Roadmap Beheren (4 commando's):**
```
/gsd:add-phase [beschrijving]       -- Fase toevoegen aan einde
/gsd:insert-phase N [beschrijving]  -- Urgente fase tussenvoegen (-> N.1)
/gsd:remove-phase N                 -- Fase verwijderen + hernoem
/gsd:plan-milestone-gaps            -- Gaps uit audit naar fasen
```

**Milestone Afronden (2 commando's):**
```
/gsd:audit-milestone      -- Check of alle requirements gedekt zijn
/gsd:complete-milestone   -- Archiveer milestone, git tag
```

**Sessie Management (4 commando's):**
```
/gsd:progress             -- Status overzicht
/gsd:resume-work          -- Hervat werk met volledige context
/gsd:pause-work           -- Sla context op voor later
/gsd:debug [beschrijving] -- Debug sessie (overleeft /clear)
```

**Configuratie (3 commando's):**
```
/gsd:settings             -- Alle instellingen interactief aanpassen
/gsd:set-profile [quality|balanced|budget]  -- Snel profiel wisselen
/gsd:health [--repair]    -- Check .planning/ structuur
```

**Overig (4 commando's):**
```
/gsd:check-todos          -- Pending todos controleren
/gsd:add-todo             -- Todo toevoegen
/gsd:cleanup              -- Opruimen
/gsd:update               -- GSD framework updaten
```

**Totaal: ~33 user-facing commando's**

### Drie varianten per commando (CMD-02)

Elk "substantief" commando heeft optioneel drie extra varianten via suffix-naming. Elk suffix correspondeert met een aparte workflow file:

```
/gsd:execute-phase 3                     <- base: workflows/execute-phase.md
/gsd:execute-phase-team 3               <- workflows/execute-phase-team.md
/gsd:execute-phase-review-teamagents 3  <- workflows/execute-phase-review-teamagents.md
/gsd:execute-phase-review-codexcli 3    <- workflows/execute-phase-review-codexcli.md
```

| Variant | Suffix | Wat het toevoegt | Wanneer |
|---------|--------|-----------------|---------|
| Base | (geen) | Standaard workflow | Normaal gebruik |
| Team | `-team` | Specialisten werken samen als team | Complexe beslissingen |
| Review Teamagents | `-review-teamagents` | Onafhankelijke reviewers | Objectieve kwaliteitscontrole |
| Review Codex | `-review-codexcli` | Externe Codex CLI audit | Code security audit |

### Commando Categorieen Volgorde (CMD-05)

Aanbevolen volgorde voor documentatie (volgt de logische projectlevenscyclus):

1. Projectstart -- new-project, map-codebase, new-milestone
2. Fase Voorbereiding -- discuss-phase, research-phase, list-phase-assumptions
3. Fase Plannen & Uitvoeren -- plan-phase, validate-phase, execute-phase
4. Testen & Debuggen -- verify-work, diagnose-issues, add-tests
5. Snelle Taken -- quick (alle flags)
6. Roadmap Beheer -- add-phase, insert-phase, remove-phase, plan-milestone-gaps
7. Milestone Afsluiting -- audit-milestone, complete-milestone
8. Sessie Management -- progress, resume-work, pause-work, debug
9. Configuratie -- settings, set-profile, health

---

## Code Snippets Catalog per Requirement

| Requirement | Beste snippet bron | Regels |
|-------------|-------------------|--------|
| ARCH-01 | init.cjs cmdInitExecutePhase | 10-81 |
| ARCH-02 | gsd-tools.cjs main() router | 143-178 |
| ARCH-03 | state.cjs writeStateMd + buildStateFrontmatter | 558-662, 679-682 |
| ARCH-04 | config.cjs merge + core.cjs loadConfig | 52-73, 68-130 |
| ARCH-05 | core.cjs MODEL_PROFILES + resolveModelInternal | 18-31, 367-382 |
| ARCH-06 | execute-phase.md context_efficiency sectie | geen regelnr |
| ARCH-07 | core.cjs output() functie | 35-51 |
| ARCH-08 | core.cjs comparePhaseNum() | 186-212 |
| ARCH-09 | commands.cjs cmdCommit + core.cjs isGitIgnored | 216-262, 134-148 |
| ARCH-10 | state.cjs commentaar bij buildStateFrontmatter | 553-557 |

---

## Gaps vs Bestaande Handleiding (GSD-HANDLEIDING.md)

De bestaande handleiding (318 regels) dekt: command listing, use cases, team varianten (kort), config opties (oppervlakkig), profielen (alleen namen, geen matrix).

**Wat het naslagwerk moet toevoegen (NIET in handleiding):**

| Gap | Wat ontbreekt |
|-----|---------------|
| gsd-tools.cjs anatomy | De handleiding noemt het systeem nooit, laat staan de internals |
| MODEL_PROFILES matrix | Alleen "quality/balanced/budget" -- geen agent-per-agent uitsplitsing |
| `inherit` vs `opus` | Niet gedocumenteerd waarom GSD `inherit` teruggeeft ipv `opus` |
| @file: protocol | Niet gedocumenteerd, drempelwaarde onbekend |
| STATE.md frontmatter | Bestaan van YAML frontmatter niet vermeld |
| comparePhaseNum() algoritme | Phase sorting totaal niet gedocumenteerd |
| Git --no-index truc | Niet gedocumenteerd |
| Config merge strategie | ~/.gsd/defaults.json globale defaults niet gedocumenteerd |
| Dot-notation configuratie | Wel vermeld, nooit uitgelegd HOE het werkt |
| 12 compound init commands | Niet gedocumenteerd |
| Context efficiency design | "10-15% orchestrator" patroon niet gedocumenteerd |
| workflow._auto_chain_active | Ephemere vlag niet gedocumenteerd |
| --no-transition vlag | execute-phase --no-transition bij auto-advance niet gedocumenteerd |
| Checkpoint mechanisme | autonomous:false plans, continuation agents -- niet gedocumenteerd |
| Phase remove renumbering | Automatisch hernoemen van volgende fasen -- niet gedocumenteerd |
| Nyquist validation | Vermeld als config optie, nooit uitgelegd wat het doet |
| ~55 atomic gsd-tools commands | Alleen user-facing /gsd: commando's beschreven |

---

## Writing Approach

### Architectuursecties

Structuur per sectie:
1. Scenario opening -- concrete vraag ("Wat gebeurt er als...?")
2. Flow diagram -- stap-voor-stap ASCII pijldiagram
3. Code snippet -- 3-15 regels met `// <- annotaties` + `// bestand.cjs:regels` referentie
4. Systematische uitleg -- mechanisme, edge cases, gotchas
5. Zie ook -- cross-references naar aangrenzende secties

Scenario keuzes per ARCH requirement:
- ARCH-01: `/gsd:execute-phase 1` -- complete flow van commando tot commit
- ARCH-03: STATE.md schrijven na plan completion -- toont frontmatter sync
- ARCH-04: `config-set workflow.research false` -- toont dot-notation
- ARCH-08: `phase insert 3 "urgente fix"` -- toont decimal numbering
- ARCH-09: `commit "docs: update state"` -- toont beide gitignore checks

### Commando Secties

Structuur Laag 1 (referentiekaart, max 15 regels):
```
### /gsd:plan-phase N

**Wanneer:** Na /gsd:discuss-phase of direct als je doel duidelijk is
**Waarom:** Breekt de fase goal op in concrete PLAN.md bestanden met taken en waves
**Intern:** init plan-phase -> researcher (optioneel) -> planner -> plan-checker -> revision loop
**Varianten:** `-team`, `-review-teamagents`, `-review-codexcli`
**Voorbeeld:**
/gsd:plan-phase 2
/gsd:plan-phase 2 --prd spec.md    <- skip discuss, gebruik PRD als CONTEXT.md
/gsd:plan-phase 2 --gaps           <- alleen gap closure plans
```

Structuur Laag 2 (deep dive): init JSON fields, welke agents spawnen, wat `--gaps` doet, revision loop mechanisme (max 3 iteraties), hoe plan-phase en execute-phase koppelen via auto-advance.

---

## Common Pitfalls

### Pitfall 1: MODEL_PROFILES 'opus' vs 'inherit'
**Wat fout gaat:** Documentatie zegt "opus" maar gsd-tools geeft "inherit" terug.
**Feit:** `resolveModelInternal()` converteert altijd `opus` -> `inherit`.
**Verificatie:** `node gsd-tools.cjs resolve-model gsd-planner` -> output is `inherit`, niet `opus`.

### Pitfall 2: Hooks Systeem Overdrijven
**Wat fout gaat:** ARCH-10 beschrijft een rijke event-driven hooks API.
**Feit:** Broncode toont alleen: (1) Claude Code SessionStart hook, (2) STATE.md frontmatter als read interface.
**Verificatie:** Geen `on_event`, `hook`, of event-emitter code in lib/*.cjs.

### Pitfall 3: Config Keys Nesting Backwards Compatibility
**Wat fout gaat:** Documentatie toont `workflow.research` maar sommige config.json bestanden hebben plat `research: true`.
**Feit:** loadConfig() heeft backwards-compatibele lookup via nested sectie fallback.
**Verificatie:** core.cjs regels 97-103.

### Pitfall 4: @file: Threshold Specifiek Getal
**Wat fout gaat:** Documentatie zegt "bij grote payloads" zonder getal.
**Feit:** Threshold is exact 50.000 bytes, hardcoded in core.cjs regel 42.

### Pitfall 5: Phase Directory Naamgeving
**Wat fout gaat:** Aannemen dat phase 1 altijd -> directory `01-naam`.
**Feit:** `normalizePhaseName()` pad-left op 2 cijfers: "1" -> "01", "12" -> "12", "12A" -> "12A", "2.1" -> "02.1".

---

## Open Questions

1. **Variant workflow bestanden volledigheid**
   - Wat we weten: GSD-HANDLEIDING.md beschrijft drie varianten (-team, -review-teamagents, -review-codexcli)
   - Wat onduidelijk is: Niet alle variant .md bestanden individueel gelezen
   - Aanbeveling: Schrijftaak moet `ls workflows/` doen en variant bestanden verificeren

2. **SessionStart hook locatie en mechanisme**
   - Wat we weten: update.md refereert aan `gsd-check-update.js` als SessionStart hook
   - Wat onduidelijk is: Exact pad en volledig mechanisme niet geverifieerd
   - Confidence: LOW -- ARCH-10 moet voorzichtig documenteren

3. **auto_advance interactie bij interrupts**
   - Wat we weten: Twee vlagen, een persistent (auto_advance), een ephemer (_auto_chain_active)
   - Wat onduidelijk is: Exacte gedrag bij mid-chain interrupts
   - Aanbeveling: Valt onder Phase 3 (geavanceerde patronen), niet Phase 1

---

## Sources

### Primary (HIGH confidence)
- `~/.claude/get-shit-done/bin/gsd-tools.cjs` -- Volledige CLI router gelezen
- `~/.claude/get-shit-done/bin/lib/core.cjs` -- MODEL_PROFILES, output(), loadConfig(), comparePhaseNum(), resolveModelInternal() gelezen
- `~/.claude/get-shit-done/bin/lib/state.cjs` -- Volledig gelezen
- `~/.claude/get-shit-done/bin/lib/config.cjs` -- Volledig gelezen
- `~/.claude/get-shit-done/bin/lib/init.cjs` -- Alle 12 compound init commands gelezen
- `~/.claude/get-shit-done/bin/lib/commands.cjs` -- cmdCommit() volledig gelezen
- `~/.claude/get-shit-done/bin/lib/phase.cjs` -- comparePhaseNum() context, phase lifecycle gelezen
- `~/.claude/get-shit-done/workflows/execute-phase.md` -- Volledig gelezen
- `~/.claude/get-shit-done/workflows/plan-phase.md` -- Volledig gelezen
- `~/.claude/get-shit-done/workflows/settings.md` -- Volledig gelezen
- `~/.claude/get-shit-done/references/model-profiles.md` -- Volledig gelezen
- `~/.claude/get-shit-done/references/planning-config.md` -- Volledig gelezen
- `~/.claude/get-shit-done/GSD-HANDLEIDING.md` -- Volledig gelezen
- `~/.claude/get-shit-done/VERSION` -- "1.22.4"

### Secondary (MEDIUM confidence)
- `~/.claude/get-shit-done/workflows/update.md` -- Eerste 50 regels gelezen (SessionStart hook referentie)

### Tertiary (LOW confidence)
- Variant workflow bestanden (-team, -review-teamagents, -review-codexcli) -- niet individueel gelezen

---

## Metadata

**Confidence breakdown:**
- Standard Stack: HIGH -- alle lib bestanden direct gelezen
- Architecture ARCH-01 t/m ARCH-09: HIGH -- broncode direct geverifieerd
- Architecture ARCH-10 (Hooks): MEDIUM -- SessionStart hook niet volledig geverifieerd
- Command Inventory CMD-01..05: HIGH voor base commands, MEDIUM voor variant details
- Gaps analyse: HIGH -- directe vergelijking handleiding vs broncode

**Research date:** 2026-03-16
**GSD versie:** 1.22.4
**Valid until:** Stabiel totdat GSD versie verandert
