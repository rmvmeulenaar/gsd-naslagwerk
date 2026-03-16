# GSD Meesterschap — Compleet Naslagwerk

Versie 1.0 | 16 maart 2026

---

## Inhoudsopgave

### [Deel 1: Architectuur](#deel-1-architectuur)

- [Volledige Command Flow](#arch-01-volledige-command-flow)
- [gsd-tools.cjs Anatomie](#arch-02-gsd-toolscjs-anatomie)
- [State Management](#state-management)
- [Config Systeem](#config-systeem)
- [Model Selectie](#model-selectie--welk-model-krijgt-welke-agent)
- [Context Rot](#context-rot--waarom-clear-werkt-zonder-dataverlies)
- [File Protocol](#file-protocol--grote-payloads-via-file)
- [Phase Nummering](#phase-nummering)
- [Git Integratie](#git-integratie)
- [Hooks Systeem](#hooks-systeem)

### [Deel 2: Commando-referentie](#deel-2-commando-referentie)

- [Overzicht en Categorieen](#gsd-commandos--overzicht-en-categorieen)
- [Volledige Referentie](#gsd-commandos--volledige-referentie)

### [Deel 3: Geavanceerde Patronen](#deel-3-geavanceerde-patronen)

- [Model Selectie Optimalisatie](#model-selectie-optimalisatie)
- [Token Management](#token-management)
- [Waves Systeem](#waves-systeem)
- [Auto-Advance Chains](#auto-advance-chains)
- [CLAUDE.md als Stuurinstrument](#claudemd-als-stuurinstrument)
- [Vastgelopen Fase Recovery](#vastgelopen-fase-recovery)
- [MCP Server Combinaties](#mcp-server-combinaties)
- [Hooks Patronen](#hooks-patronen)

### [Deel 4: Software Toepassingen](#deel-4-software-toepassingen)

- [Greenfield Project Walkthrough](#sw-01-greenfield-project-walkthrough)
- [Recept: Eerste Project Opzetten](#rec-01-eerste-project-opzetten)
- [Brownfield Walkthrough](#sw-02-brownfield-walkthrough)
- [Recept: Codebase Overnemen en Uitbreiden](#recept-codebase-overnemen-en-uitbreiden)
- [Debug Scenario Walkthrough](#sw-03-debug-scenario-walkthrough)
- [Recept: Vastgelopen Fase Diagnosticeren](#recept-vastgelopen-fase-diagnosticeren)
- [Quick Tasks Walkthrough](#sw-05-quick-tasks-walkthrough)
- [TDD Patronen in GSD](#sw-04-tdd-patronen-in-gsd)

### [Deel 5: Niet-Software Toepassingen](#deel-5-niet-software-toepassingen)

- [Het Output-Agnostisch Principe](#nsw-01-het-output-agnostisch-principe)
- [Boek Schrijven via GSD](#nsw-02-boek-schrijven-via-gsd)
- [Recept: Boek Schrijven](#recept-boek-schrijven-via-gsd)
- [Wetenschappelijk Onderzoek via GSD](#nsw-06-wetenschappelijk-onderzoek-via-gsd)
- [Recept: Wetenschappelijk Paper](#recept-wetenschappelijk-paper-via-gsd)
- [Contentstrategie via GSD](#nsw-03-contentstrategie-via-gsd)
- [Businessplan via GSD](#nsw-04-businessplan-via-gsd)
- [Juridische Documentatie via GSD](#nsw-05-juridische-documentatie-via-gsd)
- [GSD voor elk creatief of strategisch domein](#nsw-07-gsd-voor-elk-creatief-of-strategisch-domein)

### [Appendix A: Overige Recepten](#appendix-a-overige-recepten)

- [Recept: Mid-Project Scope Change](#recept-mid-project-scope-change)
- [Recept: Model Profiel Optimaliseren](#recept-model-profiel-optimaliseren)

### [Appendix B: PDF Genereren](#appendix-b-pdf-genereren)

### [Changelog](#changelog)

---

# Deel 1: Architectuur

---

## ARCH-01: Volledige Command Flow

> Rode draad van het naslagwerk. Elk GSD-commando volgt dezelfde zeven stappen.
> Alle andere architectuurpagina's beschrijven een subsysteem van deze flow.

---

### Scenario: wat gebeurt er als je `/gsd:execute-phase 1` typt?

Je typt `/gsd:execute-phase 1` in Claude Code. In de volgende seconden gebeurt het volgende:

1. Claude Code herkent het als een skill-commando
2. Het workflow-bestand wordt geladen
3. Een init compound command bundelt alle context in één JSON-call
4. De orchestrator parseert de JSON en spawnt executor-agents
5. Elke executor voert zijn PLAN.md uit en schrijft een SUMMARY.md
6. De orchestrator verifieert de output
7. STATE.md en ROADMAP.md worden bijgewerkt

Elk van deze stappen wordt hieronder uitgelegd.

---

### Flow diagram: zeven stappen van commando tot output

```
Je typt: /gsd:execute-phase 1
         |
         v
Stap 1:  Claude Code herkent /gsd:execute-phase als skill-commando
         Skill: ~/.claude/get-shit-done/
         |
         v
Stap 2:  Workflow-bestand wordt geladen
         ~/.claude/get-shit-done/workflows/execute-phase.md
         (Markdown met XML-tags -- orchestrator-instructies)
         |
         v
Stap 3:  Init compound command uitvoeren (één call, alle context)
         node gsd-tools.cjs init execute-phase 1
         -> laadt config, resolveert models, zoekt fase-dir, inventariseert plans
         -> output: JSON object (of @file: pad als >50KB)
         |
         v
Stap 4:  Orchestrator parseert JSON, spawnt gsd-executor agents
         Task(subagent_type="gsd-executor", model="sonnet", prompt="...")
         Elke executor krijgt: zijn PLAN.md pad + frisse 200k context window
         |
         v
Stap 5:  Executor agents voeren PLAN.md taken uit
         - Lezen broncode, schrijven bestanden, maken commits
         - Schrijven SUMMARY.md bij voltooiing
         - STATE.md progressie-update na elke plan
         |
         v
Stap 6:  Orchestrator verifieert via gsd-tools
         node gsd-tools.cjs verify-summary .planning/phases/01-.../*.md
         node gsd-tools.cjs verify artifacts .planning/phases/01-.../01-01-PLAN.md
         |
         v
Stap 7:  Afsluiting: state + roadmap bijwerken
         node gsd-tools.cjs phase complete 1
         node gsd-tools.cjs roadmap update-plan-progress 1
         -> ROADMAP.md progressietabel bijgewerkt
         -> STATE.md: fase +1, voortgangsbalk herberekend
```

---

### Stap 3 in detail: het init compound command

Het init compound command is de sleutel tot de gehele GSD-architectuur. Zonder `init execute-phase` zou elke workflow zelf 5-10 losse bash-calls moeten doen: config lezen, modellen resolven, fase zoeken, branch-naam berekenen. Met init: één call, één JSON.

De volledige functie `cmdInitExecutePhase` in `init.cjs` (regels 10-81):

```javascript
// init.cjs:26-72 -- de "context bundler" voor execute-phase
const result = {
  // Models: geresolveerd op basis van project model_profile
  executor_model: resolveModelInternal(cwd, 'gsd-executor'), // <- 'sonnet' bij balanced profiel
  verifier_model: resolveModelInternal(cwd, 'gsd-verifier'), // <- 'sonnet' bij balanced profiel

  // Config flags: direct uit .planning/config.json
  commit_docs: config.commit_docs,          // <- true/false: commits planningsdocs naar git
  parallelization: config.parallelization,  // <- true: plans parallel uitvoeren binnen wave

  // Phase info: gevonden via findPhaseInternal()
  phase_found: !!phaseInfo,                 // <- false als fase-dir niet bestaat -> error
  phase_dir: phaseInfo?.directory || null,  // <- '.planning/phases/01-fundament'
  plans: phaseInfo?.plans || [],            // <- ['01-01-PLAN.md', '01-02-PLAN.md']
  incomplete_plans: phaseInfo?.incomplete_plans || [], // <- plans zonder matching SUMMARY

  // Branch naam: pre-computed, vermijdt herberekening in workflow
  branch_name: /* berekend op basis van branching_strategy */ null,
};
output(result, raw); // <- naar stdout als JSON (of @file: bij >50KB)
```

De orchestrator hoeft dan alleen te lezen: `executor_model`, `phase_dir`, `incomplete_plans`. Alles staat klaar.

---

### De drie lagen van GSD

De command flow is georganiseerd in drie lagen die elk een eigen verantwoordelijkheid hebben:

| Laag | Wat | Voorbeeld |
|------|-----|-----------|
| **Commando** | `/gsd:X` in Claude Code | `/gsd:execute-phase 1` |
| **Workflow** | Markdown-bestand met instructies voor de orchestrator | `execute-phase.md` |
| **Agent** | Claude-instantie die een specifieke taak uitvoert | `gsd-executor`, `gsd-verifier` |

De workflow-laag bevat nooit code. Het zijn instructiebestanden (Markdown met XML-tags) die de orchestrator vertellen welke gsd-tools commands te draaien, welke agents te spawnen, en hoe de output te verwerken.

---

### De drie agent-types

Vanuit de workflows worden drie soorten agents gespawnd, elk met een eigen rol en model:

| Agent | Rol | Model (balanced profiel) |
|-------|-----|--------------------------|
| `gsd-executor` | Voert PLAN.md taken uit, schrijft code/tekst, maakt commits | `sonnet` |
| `gsd-verifier` | Verifieert of de fase haar doel bereikt heeft | `sonnet` |
| `gsd-planner` | Maakt PLAN.md bestanden aan vanuit fase-context | `opus` (via `inherit`) |
| `gsd-phase-researcher` | Technisch onderzoek als voorbereiding op plannen | `sonnet` |
| `gsd-plan-checker` | Controleert of PLAN.md bestanden logisch en uitvoerbaar zijn | `sonnet` |

Elke agent spawnt met een **frisse 200k context window**. De orchestrator houdt zichzelf bewust lean (10-15% contextgebruik) en geeft agents alleen bestandspaden mee — geen volledige inhoud. Dit is het GSD-antwoord op context rot: werkvoortgang staat op disk, niet in het geheugen van de orchestrator.

---

### Stap 3b: hoe de orchestrator de init output consumeert

Wanneer de init-output groter is dan 50KB, schrijft `gsd-tools.cjs` naar een tijdelijk bestand en output alleen het pad met een `@file:` prefix. Elke workflow vangt dit op met hetzelfde patroon:

```bash
# execute-phase.md -- standaard init patroon in ALLE GSD workflows
INIT=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" init execute-phase "${PHASE_ARG}")
if [[ "$INIT" == @file:* ]]; then INIT=$(cat "${INIT#@file:}"); fi
# Nu bevat $INIT altijd de volledige JSON, ongeacht de grootte
```

Dit patroon staat letterlijk in elke GSD-workflow die een init compound command gebruikt. Het is de standaard manier om met grote JSON-payloads om te gaan. Zie ARCH-07: @file: Protocol voor de implementatie in `core.cjs`.

---

### Waarom init compound commands bestaan

Voor GSD's init compound commands zou een typische workflow eruitzien:

```bash
# Zonder compound commands: 8 losse calls
MODEL=$(node gsd-tools.cjs resolve-model gsd-executor)
PHASE_DIR=$(node gsd-tools.cjs find-phase 1)
COMMIT_DOCS=$(node gsd-tools.cjs config-get commit_docs)
PARALLEL=$(node gsd-tools.cjs config-get parallelization)
BRANCH=$(node gsd-tools.cjs config-get branching_strategy)
STATE_OK=$(node gsd-tools.cjs verify-path-exists .planning/STATE.md)
PLANS=$(node gsd-tools.cjs phase-plan-index 1)
MILESTONE=$(node gsd-tools.cjs state get milestone)
```

Met een compound command:

```bash
# Met compound command: 1 call, alles beschikbaar
INIT=$(node gsd-tools.cjs init execute-phase 1)
# INIT bevat: executor_model, phase_dir, commit_docs, parallelization,
#             branching_strategy, plans, incomplete_plans, branch_name,
#             state_exists, roadmap_exists, milestone_version, ...
```

Er zijn twaalf compound commands, één per GSD-workflow:
`init execute-phase`, `init plan-phase`, `init new-project`, `init new-milestone`,
`init quick`, `init resume`, `init verify-work`, `init phase-op`,
`init todos`, `init milestone-op`, `init map-codebase`, `init progress`.

---

### Zie ook

- gsd-tools-anatomie — de CLI die alle init compound commands implementeert (stap 3)
- state-management — hoe STATE.md wordt bijgewerkt na stap 7
- model-selectie — hoe `resolveModelInternal()` het juiste model bepaalt per agent-type
- file-protocol — het `@file:` mechanisme voor grote init-outputs (stap 3b)
- context-rot — waarom agents een frisse context krijgen en orchestrators lean blijven

---

## ARCH-02: gsd-tools.cjs Anatomie

> De centrale CLI van het GSD-framework. Elke GSD-workflow delegeert infrastructurele
> taken aan gsd-tools.cjs via shell-calls. Agents lezen nimmer config of state zelf —
> ze vragen het via gsd-tools.

---

### Scenario: hoe weet GSD welke code er moet draaien?

Je typt `/gsd:plan-phase 2`. De orchestrator-instructies in `plan-phase.md` bevatten:

```bash
node "./.claude/get-shit-done/bin/gsd-tools.cjs" init plan-phase 2
```

Maar hoe weet gsd-tools wat `init plan-phase` betekent? Het antwoord is de CLI-router in de `main()` functie: een `switch/case` structuur die het eerste argument afhandelt en delegeert naar de juiste library-module.

---

### De CLI-router

De entry point van gsd-tools.cjs is een `async main()` functie (bestand: `bin/gsd-tools.cjs`):

```javascript
// gsd-tools.cjs:143-178 -- de CLI-router (vereenvoudigd weergegeven)
async function main() {
  const args = process.argv.slice(2); // <- alle argumenten na 'node gsd-tools.cjs'

  // --cwd override: subagents draaien soms buiten project root
  let cwd = process.cwd();
  const cwdEqArg = args.find(arg => arg.startsWith('--cwd=')); // <- --cwd=path syntax
  const cwdIdx = args.indexOf('--cwd');                        // <- --cwd path syntax
  // ... cwd normalisatie en validatie ...

  const rawIndex = args.indexOf('--raw');  // <- --raw: geeft ruwe string ipv JSON object
  const raw = rawIndex !== -1;

  const command = args[0]; // <- eerste argument bepaalt de route

  switch (command) {       // <- router op eerste argument
    case 'state':  state.cmdStateLoad(cwd, raw); break;
    case 'init':   init.cmdInitExecutePhase(cwd, args[2], raw); break; // <- subswitch binnen
    case 'commit': commands.cmdCommit(cwd, message, files, raw); break;
    // ... 20+ andere cases ...
    default:
      error(`Unknown command: ${command}`); // <- heldere foutmelding bij typo
  }
}
main(); // <- direct aanroepen (geen export — dit is een CLI binary)
```

#### Twee kritieke flags

**`--raw`:** Geeft output als ruwe string in plaats van JSON. Wordt gebruikt wanneer bash-scripts een variabele willen assignen zonder JSON-parsing:

```bash
# Met --raw: directe waarde
MODEL=$(node gsd-tools.cjs resolve-model gsd-executor --raw)
# -> "sonnet"

# Zonder --raw: JSON object
MODEL=$(node gsd-tools.cjs resolve-model gsd-executor)
# -> "sonnet"  (bij enkelvoudige waarden identiek, bij compound commands: object)
```

**`--cwd`:** Subagents spawnen soms met een andere working directory dan het project root. Met `--cwd=/pad/naar/project` kunnen ze alsnog de juiste `.planning/` directory vinden. Beide syntaxes worden ondersteund: `--cwd=/pad` en `--cwd /pad`.

---

### De elf library-modules

gsd-tools.cjs delegeert alle logica naar library-modules in `bin/lib/`. Elke module heeft één heldere verantwoordelijkheid:

| Module | Bestand | Verantwoordelijkheid |
|--------|---------|----------------------|
| **core** | `core.cjs` | Gedeelde utilities: `MODEL_PROFILES`, `output()`, `loadConfig()`, `findPhaseInternal()`, `resolveModelInternal()`, `comparePhaseNum()` |
| **state** | `state.cjs` | STATE.md CRUD + progression engine + YAML frontmatter sync |
| **config** | `config.cjs` | config.json CRUD met dot-notation, globale defaults, migraties |
| **phase** | `phase.cjs` | Phase lifecycle: add, insert, remove, complete, find, index |
| **init** | `init.cjs` | 12 compound init commands (de "context bundlers" voor elke workflow) |
| **commands** | `commands.cjs` | Standalone utility commands: commit, slug, timestamp, todos, history |
| **roadmap** | `roadmap.cjs` | ROADMAP.md parse en update operaties |
| **verify** | `verify.cjs` | Verification suite: summary check, plan structure, health, artifacts |
| **milestone** | `milestone.cjs` | Milestone complete + requirements mark-complete |
| **template** | `template.cjs` | Template fill voor PLAN.md, SUMMARY.md, VERIFICATION.md |
| **frontmatter** | `frontmatter.cjs` | YAML frontmatter extract/reconstruct voor alle .md bestanden |

Alle modules zijn CommonJS (`.cjs` extensie). Dit is een bewuste design keuze: Node.js kan `.cjs` laden zonder transpilatie of `type: "module"` in package.json. GSD installeert als een skill in `~/.claude/` — geen build stap, geen npm install, direct uitvoerbaar.

---

### Alle commando-categorieen

gsd-tools.cjs biedt ~55 atomaire commands en 12 compound init commands. Totaal: 67 operaties.

#### State CRUD (13 commands)

| Command | Wat |
|---------|-----|
| `state load` | Laad project config + STATE.md |
| `state json` | Output STATE.md frontmatter als JSON |
| `state update <field> <value>` | Update een STATE.md veld |
| `state get [section]` | Haal STATE.md inhoud of sectie op |
| `state patch --field val ...` | Batch update STATE.md velden |
| `state advance-plan` | Verhoog plan-teller (detecteert laatste plan edge case) |
| `state record-metric` | Sla executiemetrics op (duur, taken, bestanden) |
| `state update-progress` | Herbereken voortgangsbalk vanuit SUMMARY-tellingen op disk |
| `state add-decision` | Voeg beslissing toe aan STATE.md |
| `state add-blocker` | Voeg blocker toe |
| `state resolve-blocker` | Verwijder blocker |
| `state record-session` | Update sessie-continuïteit (Stopped At, Resume file) |
| `state-snapshot` | Gestructureerde parse van STATE.md |

#### Phase queries en lifecycle (8 commands)

| Command | Wat |
|---------|-----|
| `find-phase <phase>` | Zoek fase-directory op nummer |
| `phase-plan-index <phase>` | Indexeer plans met waves en status |
| `phases list` | Lijst alle fase-directories |
| `phase next-decimal <phase>` | Bereken volgend decimaal fase-nummer |
| `phase add <beschrijving>` | Voeg nieuwe fase toe aan einde van roadmap |
| `phase insert <after> <beschrijving>` | Voeg decimale fase in na bestaande (-> N.1) |
| `phase remove <phase> [--force]` | Verwijder fase, hernummer alle volgende |
| `phase complete <phase>` | Markeer fase als afgerond |

#### Roadmap operaties (3 commands)

| Command | Wat |
|---------|-----|
| `roadmap get-phase <phase>` | Extraheer fase-sectie uit ROADMAP.md |
| `roadmap analyze` | Volledige roadmap parse met disk-status |
| `roadmap update-plan-progress <N>` | Update voortgangstabel-rij vanuit PLAN vs SUMMARY tellingen op disk |

#### Requirements en milestone (2 commands)

| Command | Wat |
|---------|-----|
| `requirements mark-complete <ids>` | Markeer requirement-IDs als compleet in REQUIREMENTS.md |
| `milestone complete <version>` | Archiveer milestone, maak MILESTONES.md aan |

#### Verificatie suite (8 commands)

| Command | Wat |
|---------|-----|
| `verify-summary <path>` | Verifieer een SUMMARY.md bestand |
| `verify plan-structure <file>` | Check PLAN.md structuur + taken |
| `verify phase-completeness <phase>` | Check of alle plans een summary hebben |
| `verify references <file>` | Check @-refs + paden lossen op |
| `verify commits <h1> [h2] ...` | Batch verifieer commit-hashes |
| `verify artifacts <plan-file>` | Check must_haves.artifacts |
| `verify key-links <plan-file>` | Check must_haves.key_links |
| `validate consistency` | Check fase-nummering en disk/roadmap sync |
| `validate health [--repair]` | Check .planning/ integriteit, optioneel repareer |

#### Config (3 commands)

| Command | Wat |
|---------|-----|
| `config-ensure-section` | Initialiseer .planning/config.json |
| `config-set <key> <value>` | Stel config-waarde in (dot-notation: `workflow.research`) |
| `config-get <key>` | Haal config-waarde op |

#### Scaffolding en templates (7 commands)

| Command | Wat |
|---------|-----|
| `scaffold context --phase <N>` | Maak CONTEXT.md template aan |
| `scaffold uat --phase <N>` | Maak UAT.md template aan |
| `scaffold verification --phase <N>` | Maak VERIFICATION.md template aan |
| `scaffold phase-dir --phase <N> --name <naam>` | Maak fase-directory aan |
| `template fill summary --phase N` | Maak vooringevulde SUMMARY.md |
| `template fill plan --phase N` | Maak vooringevulde PLAN.md |
| `template fill verification --phase N` | Maak vooringevulde VERIFICATION.md |

#### Frontmatter CRUD (4 commands)

| Command | Wat |
|---------|-----|
| `frontmatter get <file> [--field k]` | Extraheer frontmatter als JSON |
| `frontmatter set <file> --field k --value v` | Update frontmatter-veld |
| `frontmatter merge <file> --data '{json}'` | Merge JSON in frontmatter |
| `frontmatter validate <file> --schema plan\|summary` | Valideer verplichte velden |

#### Utility commands (9 commands)

| Command | Wat |
|---------|-----|
| `commit <message> [--files f1 f2]` | Commit planningsdocs naar git |
| `resolve-model <agent-type>` | Haal modelkeuze op voor agent op basis van profiel |
| `generate-slug <text>` | Converteer tekst naar URL-veilige slug |
| `current-timestamp [format]` | Haal tijdstempel op (full\|date\|filename) |
| `list-todos [area]` | Tel en enumereer pending todos |
| `verify-path-exists <path>` | Controleer bestaan van bestand/directory |
| `history-digest` | Aggregeer alle SUMMARY.md data |
| `summary-extract <path>` | Extraheer gestructureerde data uit SUMMARY.md |
| `websearch <query>` | Zoek via Brave API (indien geconfigureerd) |
| `progress [json\|table\|bar]` | Render voortgang in diverse formaten |
| `todo complete <filename>` | Verplaats todo van pending naar completed |

#### Compound init commands (12 commands)

| Command | Voor welke workflow |
|---------|---------------------|
| `init execute-phase <phase>` | execute-phase workflow |
| `init plan-phase <phase>` | plan-phase workflow |
| `init new-project` | new-project workflow |
| `init new-milestone` | new-milestone workflow |
| `init quick <beschrijving>` | quick workflow |
| `init resume` | resume-project workflow |
| `init verify-work <phase>` | verify-work workflow |
| `init phase-op <phase>` | Generieke fase-operatie context |
| `init todos [area]` | todo workflows |
| `init milestone-op` | milestone-operaties |
| `init map-codebase` | map-codebase workflow |
| `init progress` | progress workflow |

---

### Voorbeeld: hoe een command handler werkt

`resolve-model` is een compact voorbeeld dat het twee-traps model-lookup mechanisme toont. De handler staat in `core.cjs`:

```javascript
// core.cjs:367-382 -- twee-traps model lookup
function resolveModelInternal(cwd, agentType) {
  const config = loadConfig(cwd);

  // Trap 1: per-agent override in config.model_overrides (optioneel)
  const override = config.model_overrides?.[agentType];
  if (override) {
    return override === 'opus' ? 'inherit' : override; // <- 'opus' -> 'inherit' (versie-safe)
  }

  // Trap 2: profiel lookup in MODEL_PROFILES tabel
  const profile = config.model_profile || 'balanced'; // <- 'quality', 'balanced', of 'budget'
  const agentModels = MODEL_PROFILES[agentType];
  if (!agentModels) return 'sonnet'; // <- onbekende agent: sonnet als veilige fallback
  const resolved = agentModels[profile] || agentModels['balanced'] || 'sonnet';
  return resolved === 'opus' ? 'inherit' : resolved;  // <- altijd 'inherit', nooit 'opus'
}
```

Wanneer je `node gsd-tools.cjs resolve-model gsd-planner` aanroept:

1. De switch-case router stuit op `case 'resolve-model'`
2. Delegeert naar `commands.cmdResolveModel(cwd, 'gsd-planner', raw)`
3. Die roept `resolveModelInternal(cwd, 'gsd-planner')` aan
4. Model profile is `'balanced'` (uit config.json)
5. `MODEL_PROFILES['gsd-planner']['balanced']` = `'opus'`
6. `'opus'` wordt omgezet naar `'inherit'`
7. Output: `"inherit"`

**Waarom `inherit` en niet `opus`?** Claude Code's `"opus"` string verwijst naar een specifieke versie. Met `'inherit'` erft de agent de gebruikers geconfigureerde opus-versie — vermijdt versieconflicten en stille fallbacks naar Sonnet. Zie ook de sectie Model Selectie.

---

### Design keuzes

#### CommonJS (.cjs) voor maximale compatibiliteit

Alle library-modules gebruiken `.cjs` extensie en `require()` in plaats van ES Modules `import`. GSD installeert als een skill in `~/.claude/get-shit-done/` — er is geen `package.json` build-pipeline. `.cjs` werkt in elke Node.js versie zonder configuratie.

#### `--raw` voor bash-variabelen

Bash-scripts kunnen JSON niet direct in een variabele assignen zonder parsing. Met `--raw` geeft gsd-tools een ruwe string:

```bash
MODEL=$(node gsd-tools.cjs resolve-model gsd-executor --raw)
# $MODEL bevat letterlijk: sonnet
```

Zonder `--raw` geeft `resolve-model` een string terug (JSON-encoded), maar compound `init` commands geven altijd een JSON object — hier is `--raw` niet bruikbaar.

#### `--cwd` voor subagents

Claude Code's Task() subagents starten met de working directory van de host-machine, niet van het project. Met `--cwd=/absoluut/pad/naar/project` kan elke gsd-tools call de juiste `.planning/` directory vinden, ongeacht waar de agent gestart is.

---

### Zie ook

- command-flow — hoe gsd-tools past in de bredere command flow (stap 3)
- state-management — `state.cjs`: de STATE.md engine
- model-selectie — `core.cjs`: MODEL_PROFILES en resolveModelInternal()
- config-systeem — `config.cjs` en `core.cjs` loadConfig()
- file-protocol — `core.cjs` output() en het @file: protocol
- git-integratie — `commands.cjs` cmdCommit() en isGitIgnored()
- phase-numbering — `core.cjs` comparePhaseNum() en normalizePhaseName()

---

## State Management

> **ARCH-03** — GSD versie 1.22.4 | Bron: `~/.claude/get-shit-done/bin/lib/state.cjs`

---

### Scenario: wat weet GSD na een voltooide plan?

Je hebt net `/gsd:execute-phase 1` uitgevoerd. Plan 01-02 is klaar. De executor schrijft een SUMMARY.md en roept `state advance-plan` aan. Hoe weet GSD nu dat je bij plan 3 van 5 bent — en hoe blijft het op schema als je de volgende dag je terminal opent en `/gsd:resume-work` typt?

Het antwoord ligt in de dubbele representatie van STATE.md: één bestand dat zowel door mensen als door machines wordt gelezen.

---

### Dubbele representatie

STATE.md heeft twee lagen die altijd gesynchroniseerd zijn:

**Laag 1 — YAML frontmatter (machine-leesbaar):**

```yaml
---
gsd_state_version: '1.0'
current_phase: '1'
current_phase_name: Fundament
current_plan: '3'
status: executing
last_updated: '2026-03-16T14:32:00.000Z'
last_activity: '2026-03-16 — Completed plan 01-02'
progress:
  total_phases: 4
  completed_phases: 0
  total_plans: 8
  completed_plans: 2
  percent: 25
---
```

**Laag 2 — Markdown body (human-leesbaar):**

```markdown
## Current Position

**Phase:** 1 of 4 (Fundament)
**Current Plan:** 3
**Status:** Executing
**Last Activity:** 2026-03-16 — Completed plan 01-02
```

De frontmatter is ontworpen voor hooks en scripts: `node gsd-tools.cjs state json` geeft de frontmatter terug als JSON, zodat callers nooit fragiele regex hoeven te schrijven op de markdown body. De markdown body is voor de gebruiker die STATE.md opent in zijn editor.

Beide lagen zijn altijd identiek — ze bevatten dezelfde informatie in een ander formaat.

---

### De synchronisatie-engine

Er is één publieke schrijffunctie voor STATE.md. Geen enkele andere plek in de codebase roept `fs.writeFileSync` aan op STATE.md direct:

```javascript
// state.cjs:679-682 — ALLE STATE.md writes gaan via deze functie
function writeStateMd(statePath, content, cwd) {
  const synced = syncStateFrontmatter(content, cwd); // ← herbereken frontmatter uit body
  fs.writeFileSync(statePath, synced, 'utf-8');       // ← schrijf atomisch naar disk
}
```

`syncStateFrontmatter()` doet het zware werk:

```javascript
// state.cjs:668-673 — de sync-wrapper
function syncStateFrontmatter(content, cwd) {
  const body = stripFrontmatter(content);       // ← verwijder oude frontmatter
  const fm = buildStateFrontmatter(body, cwd);  // ← bouw nieuwe frontmatter uit body
  const yamlStr = reconstructFrontmatter(fm);   // ← serialiseer naar YAML string
  return `---\n${yamlStr}\n---\n\n${body}`;     // ← prepend aan body
}
```

Het patroon is: schrijvers werken altijd met de markdown body, en de frontmatter wordt automatisch herberekend. De frontmatter is nooit de "bron van waarheid" — de body is dat.

---

### Code snippet 2: buildStateFrontmatter()

`buildStateFrontmatter()` extraheert velden uit de markdown body en bouwt het YAML-klare object op. Een selectie van de sleutellogica (volledige functie: state.cjs:558-662):

```javascript
// state.cjs:558-613 — velden extraheren + progress van disk tellen
function buildStateFrontmatter(bodyContent, cwd) {
  const currentPhase = stateExtractField(bodyContent, 'Current Phase');
  const currentPlan  = stateExtractField(bodyContent, 'Current Plan');
  const status       = stateExtractField(bodyContent, 'Status');
  // ... meer velden ...

  // Tel plans en summaries op disk — dit is de echte progress teller
  if (cwd) {
    const phaseDirs = fs.readdirSync(phasesDir, { withFileTypes: true })
      .filter(e => e.isDirectory()).map(e => e.name); // ← alle fase-directories
    for (const dir of phaseDirs) {
      const files = fs.readdirSync(path.join(phasesDir, dir));
      const plans     = files.filter(f => f.match(/-PLAN\.md$/i)).length;     // ← tel PLANs
      const summaries = files.filter(f => f.match(/-SUMMARY\.md$/i)).length;  // ← tel SUMMARYs
      diskTotalPlans += plans;
      diskTotalSummaries += summaries;
      if (plans > 0 && summaries >= plans) diskCompletedPhases++;  // ← fase klaar als alle plans afgerond
    }
  }

  return fm; // ← YAML-klaar object, klaar voor reconstructFrontmatter()
}
```

Dit betekent dat de `progress` waarden in de frontmatter nooit "handmatig" worden bijgehouden — ze worden elke keer herberekend vanuit de aanwezigheid van `-PLAN.md` en `-SUMMARY.md` bestanden op disk.

---

### Code snippet 3: stateReplaceField()

STATE.md gebruikt twee veldformaten naast elkaar (historisch gegroeid). `stateReplaceField()` handelt beide af zodat oude STATE.md bestanden compatibel blijven:

```javascript
// state.cjs:196-208 — veld vervangen, ondersteunt bold EN plain format
function stateReplaceField(content, fieldName, newValue) {
  const escaped = fieldName.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');

  // Probeer eerst **Field:** bold format (standaard in huidige STATE.md)
  const boldPattern = new RegExp(`(\\*\\*${escaped}:\\*\\*\\s*)(.*)`, 'i');
  if (boldPattern.test(content)) {
    return content.replace(boldPattern, (_match, prefix) => `${prefix}${newValue}`);
  }

  // Fallback: plain Field: format (legacy bestanden)
  const plainPattern = new RegExp(`(^${escaped}:\\s*)(.*)`, 'im');
  if (plainPattern.test(content)) {
    return content.replace(plainPattern, (_match, prefix) => `${prefix}${newValue}`);
  }

  return null; // ← null als veld niet bestaat in het bestand
}
```

De twee patterns zijn:
- **Bold:** `**Current Plan:** 3` — standaard in STATE.md bestanden aangemaakt met GSD >= 1.x
- **Plain:** `Current Plan: 3` — aangetroffen in handmatig aangemaakte of oudere bestanden

---

### Progression engine: advance-plan en update-progress

Wanneer een executor `state advance-plan` aanroept (na elke afgeronde PLAN.md), doet `cmdStateAdvancePlan()` het volgende:

1. Leest `Current Plan` en `Total Plans in Phase` uit de body via `stateExtractField()`
2. Als `currentPlan < totalPlans`: zet `Current Plan` naar `currentPlan + 1`, status naar `Executing`
3. Als `currentPlan >= totalPlans`: zet status naar `Ready for verification` (fase klaar voor verificatie)
4. Schrijft via `writeStateMd()` — frontmatter wordt automatisch gesynchroniseerd

`update-progress` herberekent de voortgangsbalk (`[████░░░░░░] 40%`) vanuit het werkelijke aantal SUMMARY.md bestanden op disk — nooit vanuit een teller in STATE.md zelf.

**Status-normalisatie:** `buildStateFrontmatter()` normaliseert de vrije-tekst status naar een van zeven gedefinieerde waarden:

| Vrije tekst in body | Genormaliseerde status |
|---------------------|------------------------|
| "Ready to plan", "planning" | `planning` |
| "Executing", "in progress", "ready to execute" | `executing` |
| "discussing" | `discussing` |
| "verif..." (elk woord met verif) | `verifying` |
| "complete", "done" | `completed` |
| "paused", "stopped", of `Paused At:` aanwezig | `paused` |
| alles anders | `unknown` |

Dit maakt STATE.md robuust tegen typefouten en schrijfstijlvariaties.

---

### Zie ook

- **config-systeem** — `config.commit_docs` bepaalt of STATE.md commits worden aangemaakt. De `writeStateMd()` aanroep zelf schrijft altijd naar disk, maar de commit-wrapper controleert `commit_docs` voordat hij git aanroept.
- **command-flow** — hoe state writes plaatsvinden in de context van de volledige execute-phase flow: executor -> `state advance-plan` -> `state record-metric` -> `state record-session` -> final commit.

---

## Config Systeem


> **ARCH-04** — GSD versie 1.22.4 | Bronnen: `~/.claude/get-shit-done/bin/lib/config.cjs`, `core.cjs`

---

### Scenario: dot-notation en config-set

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

### Twee niveaus: project en globaal

Config bestaat op twee niveaus:

| Niveau | Pad | Wanneer geladen |
|--------|-----|-----------------|
| **Project** | `.planning/config.json` | Bij elk gsd-tools.cjs commando in een projectdirectory |
| **Globaal** | `~/.gsd/defaults.json` | Alleen bij `config-ensure-section` (aanmaken nieuw project) |

Het globale niveau bestaat zodat je persoonlijke voorkeuren — zoals `model_profile: "quality"` — automatisch op elk nieuw project van toepassing zijn. Je configureert het eenmalig via `/gsd:settings` en vergeet het.

**Belangrijk onderscheid:** De globale defaults worden alleen gebruikt als basissjabloon bij het aanmaken van een nieuw `.planning/config.json`. Daarna leest GSD uitsluitend het projectbestand. Er is geen live "merge bij elke aanroep" vanuit `~/.gsd/defaults.json`.

---

### Code snippet 1: de merge-strategie bij aanmaken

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

### Code snippet 2: dot-notation traversal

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

### Code snippet 3: migratielogica in loadConfig()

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

### Volledige config keys tabel

Alle ondersteunde keys in `.planning/config.json`, hun defaults, en wat ze doen:

| Key | Default | Beschrijving |
|-----|---------|-------------|
| `model_profile` | `"balanced"` | Model profiel: `quality`, `balanced`, of `budget`. Bepaalt welke modellen per agent worden gebruikt. Zie model-selectie.md. |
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

### Backwards-compatibele lookup in loadConfig()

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

### Zie ook

- **state-management.md** — `config.commit_docs` bepaalt direct het gedrag van `writeStateMd()`: als `commit_docs: false`, worden STATE.md writes niet gecommit naar git.
- **model-selectie.md** — de `model_profile` key en `model_overrides` bepalen welke modellen per agent worden ingezet. De volledige MODEL_PROFILES matrix staat aldaar uitgelegd.



---


## Model Selectie — Welk model krijgt welke agent?


**ARCH-05** | Categorie: Runtime-gedrag | Gerelateerd: Config Systeem, Command Flow

---

### Scenario: van commando naar model

Je draait `/gsd:execute-phase 3` op het `balanced` profiel. Welk model krijgt de executor? En de verifier?

Wat er achter de schermen gebeurt:

1. De orchestrator leest `.planning/config.json` en vindt `"model_profile": "balanced"`
2. Er zijn geen `model_overrides` ingesteld voor `gsd-executor`
3. GSD zoekt `gsd-executor` op in de MODEL_PROFILES tabel → **sonnet**
4. De verifier (`gsd-verifier`) wordt ook opgezocht → **sonnet**
5. Beide agents worden gespawnd met hun respectievelijke modellen

Wil je de executor tijdelijk op opus zetten? Dan lees je de sectie [Override mechanisme](#override-mechanisme).

---

### De volledige MODEL_PROFILES matrix

Elke agent heeft voor elk profiel een vastgelegd model. Hieronder de volledige tabel, verbatim uit `core.cjs` regels 18-31:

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

Opvallende keuzes:
- `gsd-planner` krijgt ook in `balanced` opus — plannen is de enige plek waar architectuurbeslissingen worden genomen
- `gsd-codebase-mapper` krijgt in `balanced` al haiku — puur lezen en structureren, geen redeneerdiepte nodig
- `gsd-research-synthesizer` krijgt nooit opus — synthese volgt expliciete instructies, geen strategische keuzes

---

### Code snippet: resolveModelInternal()

Dit is de functie die bij elke agent-spawn wordt aangeroepen. Ze implementeert de twee-traps lookup: eerst override, dan profiel.

```javascript
// core.cjs:367-382
function resolveModelInternal(cwd, agentType) {
  const config = loadConfig(cwd);

  // Trap 1: kijk of er een per-agent override is ingesteld
  const override = config.model_overrides?.[agentType]; // ← leest uit model_overrides in config.json
  if (override) {
    return override === 'opus' ? 'inherit' : override; // ← opus → 'inherit' (zie hieronder)
  }

  // Trap 2: gebruik het actieve profiel
  const profile = config.model_profile || 'balanced';       // ← default is balanced
  const agentModels = MODEL_PROFILES[agentType];
  if (!agentModels) return 'sonnet';                         // ← onbekende agent: veilige fallback
  const resolved = agentModels[profile] || agentModels['balanced'] || 'sonnet';
  return resolved === 'opus' ? 'inherit' : resolved;         // ← ook hier: opus → 'inherit'
}
```

De logica is bewust eenvoudig: twee vragen, dan een antwoord. Geen uitzonderingen, geen cache.

---

### Het 'inherit' mysterie — waarom niet gewoon 'opus'?

Je ziet in de code dat elke keer dat het resultaat `'opus'` zou zijn, er in plaats daarvan `'inherit'` wordt teruggegeven. Waarom?

**Reden:** Claude Code's `"opus"` string verwijst naar een specifieke modelversie. Organisaties (via Anthropic Console) kunnen oudere opus-versies blokkeren terwijl ze nieuwere toestaan. Als GSD letterlijk `"opus"` zou meegeven aan een Task-aanroep, zou die falen bij gebruikers van wie de organisatie die specifieke versie heeft geblokkeerd.

Door `"inherit"` terug te geven erft de gespawnde agent het model dat de gebruiker zelf heeft geconfigureerd in zijn Claude Code sessie — doorgaans de nieuwste opus. Zo werkt GSD in alle organisatieomgevingen zonder aanpassingen.

Bron: `references/model-profiles.md` regels 92-93:
> "GSD returns `'inherit'` for opus-tier agents, causing them to use whatever opus version the user has configured in their session."

---

### Override mechanisme

Je kunt voor specifieke agents het profielmodel overschrijven zonder het hele profiel te wisselen.

**Via CLI:**
```bash
/gsd:config-set model_overrides.gsd-executor opus
```

**Resultaat in config.json:**
```json
{
  "model_profile": "balanced",
  "model_overrides": {
    "gsd-executor": "opus"
  }
}
```

`resolveModelInternal()` vindt de override in trap 1 en converteert `"opus"` naar `"inherit"`. De executor draait nu op de beste beschikbare opus, terwijl alle andere agents op het balanced profiel blijven.

Geldige waarden voor overrides: `opus`, `sonnet`, `haiku`.

---

### Profiel filosofie

De drie profielen zijn niet willekeurig — ze weerspiegelen een expliciete afweging:

**quality** — Maximale redeneerdiepte voor alle agents
Gebruik wanneer: kritieke architectuurfase, quota ruim beschikbaar

**balanced** (standaard) — Slimme toewijzing
- Opus alleen voor planning (architectuurbeslissingen)
- Sonnet voor executie (volgt expliciete instructies uit PLAN.md)
- Sonnet voor verificatie (vereist goal-backward redeneren, niet alleen patroonherkenning)

**budget** — Minimaal opusgebruik
- Haiku voor research en verificatie
- Sonnet voor alles wat schrijft
Gebruik wanneer: hoge volume werk, minder kritieke fasen, quota zuinig

---

### Zie ook

- Config Systeem — `model_profile` en `model_overrides` config keys, hoe je profielen permanent instelt
- Command Flow — waar `resolveModelInternal()` wordt aangeroepen in de orchestratorflow, hoe het model als parameter aan Task wordt meegegeven



---


## Context Rot — Waarom /clear werkt zonder dataverlies


**ARCH-06** | Categorie: Runtime-gedrag | Gerelateerd: Command Flow, File Protocol

---

### Scenario: een vol context window

Na een uur plan-phase zit je context window vol. Je typt `/clear` en dan `/gsd:execute-phase 1`. Waarom werkt dat zonder dataverlies?

Het antwoord ligt in hoe GSD state opslaat en hoe context windows worden gebruikt.

---

### Wat is context rot?

Claude Code's context window is ~200.000 tokens. Naarmate een sessie vordert vult dit window zich met:
- Alle berichten heen en weer
- Gelezen bestanden
- Tool outputs (bash commando's, search resultaten)
- Tussentijdse redenering

**Context rot** treedt op wanneer dit window voor 50-70% gevuld is. De kwaliteit van uitvoer degradeert omdat:
- Eerdere (nu irrelevante) context verdunt de aandacht voor huidige instructies
- Het model moet aandacht verdelen over meer tokens
- Vroege berichten krijgen minder gewicht dan late — ook al zijn ze cruciaal

Na een uitgebreide research- en planfase is dit precies de situatie die kan ontstaan.

---

### Hoe GSD dit oplost

GSD hanteert drie mechanismen die context rot structureel voorkomen:

#### Mechanisme 1: Orchestrator houdt zichzelf lean

De orchestrator-agent legt zichzelf een strikte context-limiet op. Uit `execute-phase.md`:

> "Orchestrator: ~10-15% context. Subagents: fresh 200k each. No polling (Task blocks). No context bleed."

De orchestrator leest alleen wat hij nodig heeft om te coördineren: plan-index, wave-structuur, resultaten. Hij leest geen volledige bronbestanden of uitgebreide outputs.

#### Mechanisme 2: /clear + nieuw commando = frisse 200k

`/clear` wist het volledige context window van de huidige sessie. Maar alle relevante state staat op disk:
- `.planning/STATE.md` — huidige positie, beslissingen, blockers
- `.planning/ROADMAP.md` — voortgang per fase
- `.planning/phases/XX-*/` — plan-bestanden en SUMMARY.md's

Wanneer je daarna `/gsd:execute-phase 1` typt, laadt de nieuwe orchestrator al die state opnieuw. Er gaat niets verloren — de state leefde nooit in het context window, alleen op disk.

#### Mechanisme 3: Subagents krijgen eigen frisse context

Elke agent die de orchestrator spawnt (executor, verifier, researcher) start met een leeg 200k window. Ze ontvangen alleen de informatie die ze nodig hebben voor hun specifieke taak — niet de volledige sessiegeschiedenis.

Dit is by design: orchestrator coördineert, agents voeren uit. Scheiding van verantwoordelijkheden heeft ook een context-efficiency reden.

---

### Praktisch advies

**Aanbevolen workflow:**

```
/gsd:plan-phase 1     # planning in sessie A
/clear                # wis context
/gsd:execute-phase 1  # executie start fris in sessie B
```

Dit is niet verplicht, maar aanbevolen bij grotere projecten of na intensieve planningssessies.

**Wanneer /clear niet nodig is:**
- Korte projecten met weinig research
- Direct `/gsd:execute-phase` na een verse sessie start
- Wanneer je weet dat je context nog ruim is

**Signalen dat context rot optreedt:**
- Agents herhalen eerder gegeven instructies
- Outputs worden vager of missen details
- Verificatiestap mist evidente issues

---

### Zie ook

- Command Flow — subagent spawning mechanisme, hoe agents worden gespawnd met frisse context
- File Protocol — hoe grote payloads worden doorgegeven zonder het context window te belasten



---


## File Protocol — Grote payloads via @file:


**ARCH-07** | Categorie: Runtime-gedrag | Gerelateerd: Command Flow, Context Rot

---

### Scenario: 80KB aan JSON

`init execute-phase` voor een groot project genereert 80KB aan JSON — plan-index, model-toewijzingen, fase-metadata, requirement-IDs. Hoe krijgt de orchestrator die data zonder dat de Bash tool buffer overloopt?

Het antwoord is het `@file:` protocol.

---

### Code snippet: de output() functie

Elke GSD CLI-tool sluit af met een aanroep van `output()`. Deze functie beslist of het resultaat direct als tekst terugkomt of via een tijdelijk bestand.

```javascript
// core.cjs:35-51
function output(result, raw, rawValue) {
  if (raw && rawValue !== undefined) {
    process.stdout.write(String(rawValue));   // ← raw modus: directe string output
  } else {
    const json = JSON.stringify(result, null, 2);
    // Grote payloads overschrijden Claude Code's Bash tool buffer (~50KB).
    // Schrijf naar tmpfile en stuur het pad terug met @file: prefix.
    if (json.length > 50000) {                // ← drempelwaarde: exact 50.000 bytes
      const tmpPath = path.join(require('os').tmpdir(), `gsd-${Date.now()}.json`);
      fs.writeFileSync(tmpPath, json, 'utf-8'); // ← schrijf naar /tmp/gsd-{timestamp}.json
      process.stdout.write('@file:' + tmpPath); // ← stuur alleen het pad terug
    } else {
      process.stdout.write(json);             // ← klein genoeg: direct als JSON output
    }
  }
  process.exit(0);
}
```

De functie is bewust eenvoudig: één drempelwaarde, één gedragsswitch.

---

### De drempelwaarde: exact 50.000 bytes

De grens van 50.000 bytes is hardcoded in `core.cjs` regel 42. Dit is niet willekeurig: Claude Code's Bash tool heeft een interne buffergrens van ~50KB. Output die groter is wordt afgekapt, wat leidt tot ongeldig JSON — en daarna een kapotte orchestrator die niet verder kan.

Het `@file:` protocol omzeilt dit door alleen het bestandspad terug te sturen. Een pad is altijd korter dan 50KB.

---

### Het afhandelpatroon in workflows

Elke workflow die een GSD CLI-tool aanroept die potentieel grote output genereert, gebruikt dit standaardpatroon:

```bash
INIT=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" init execute-phase "${PHASE}")
if [[ "$INIT" == @file:* ]]; then INIT=$(cat "${INIT#@file:}"); fi
```

Regels uitgelegd:
1. Roep de CLI aan, sla output op in `$INIT`
2. Controleer of output begint met `@file:` prefix
3. Als ja: lees het bestandsinhoud via `cat`, strip de prefix met `${INIT#@file:}`
4. `$INIT` bevat nu de volledige JSON-inhoud, ongeacht de grootte

Dit patroon staat letterlijk zo in `execute-phase.md` en alle andere workflows die `init` aanroepen.

---

### Waarom dit nodig is

Zonder het `@file:` protocol zou een groot project stilzwijgend falen:
- CLI genereert 80KB JSON
- Bash tool kapt af op ~50KB
- Orchestrator ontvangt ongeldig JSON
- JSON parse fout → orchestrator stopt

Met het protocol:
- CLI detecteert grote output, schrijft naar `/tmp/gsd-{timestamp}.json`
- Bash tool stuurt terug: `@file:/tmp/gsd-1773670043.json`
- Orchestrator herkent prefix, leest bestand, heeft volledige data

Het protocol is transparant voor de orchestrator-logica: na de twee regels afhandeling bevat `$INIT` altijd geldige JSON.

---

### Zie ook

- Command Flow — waar `output()` wordt aangeroepen in de GSD CLI-flow, welke commando's grote output genereren
- Context Rot — context-efficiëntie in bredere zin: hoe GSD context window beheer combineert met file protocol



---


## Phase Nummering


### Scenario

Midden in fase 3 komt een urgente security fix. Je typt `/gsd:insert-phase 3 'security patch'`. Wat gebeurt er met de bestaande nummering? Fase 3 schuift op naar fase 4, fase 4 naar 5, enzovoort. Maar wat als je geen complete nummers wil verschuiven? GSD biedt drie formats die je laten kiezen hoe granulair je wil opsplitsen.

---

### Drie Phase Identifier Formats

GSD ondersteunt drie manieren om een fase te identificeren:

#### 1. Integer (geheel getal)

```
1, 2, 3, 12
```

Het standaard format. Gebruik dit voor de hoofdfasen van een project. Bij verwijdering worden hogere fasen automatisch hergenummerd (-1).

#### 2. Letter Suffix

```
12A, 12B, 12C
```

Gebruik dit wanneer je een fase wilt splitsen in parallelle varianten die los van elkaar kunnen worden uitgevoerd. De letter geeft aan dat het om een variant gaat van fase 12, niet om een subfase. Volgorde: `12A < 12B < 12C`.

#### 3. Decimal (decimaal)

```
2.1, 3.1.2, 12.2
```

Gebruik dit voor subfasen: werk dat logisch onder een bovenliggende fase valt. Een decimal fase is een kind van haar bovenliggende integer fase. Bij verwijdering worden alleen de sibling decimals hergenummerd.

---

### Sorteervolgorde

GSD sorteert fase-identifiers numeriek, niet alfabetisch. De volledige volgorde voor een set met gemengde formats:

```
12 < 12A < 12B < 12.1 < 12.1.2 < 12.2 < 13
```

Waarom komen letters voor decimals? Omdat letter-suffix varianten (12A, 12B) naast hun bovenliggende fase staan — ze zijn parallelle varianten, geen sub-onderverdeling. Decimals (12.1, 12.2) zijn kinderen van 12 en komen pas daarna.

---

### Code Snippet: `comparePhaseNum()`

De sorteerfunctie handelt alle drie de formats af in drie opeenvolgende stappen:

```javascript
// core.cjs:186-212
function comparePhaseNum(a, b) {
  const pa = String(a).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i); // ← parse: int + letter + decimals
  const pb = String(b).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);
  if (!pa || !pb) return String(a).localeCompare(String(b)); // ← fallback voor onbekend format

  const intDiff = parseInt(pa[1], 10) - parseInt(pb[1], 10); // ← stap 1: vergelijk integer deel
  if (intDiff !== 0) return intDiff;                          // ← 12 vs 13: hier al beslist

  const la = (pa[2] || '').toUpperCase();                    // ← stap 2: vergelijk letter suffix
  const lb = (pb[2] || '').toUpperCase();
  if (la !== lb) {
    if (!la) return -1;  // ← geen letter < letter: 12 < 12A
    if (!lb) return 1;
    return la < lb ? -1 : 1;  // ← 12A < 12B
  }

  // Stap 3: segment-voor-segment decimaal vergelijking
  const aDecParts = pa[3] ? pa[3].slice(1).split('.').map(p => parseInt(p, 10)) : [];
  const bDecParts = pb[3] ? pb[3].slice(1).split('.').map(p => parseInt(p, 10)) : [];
  if (aDecParts.length === 0 && bDecParts.length > 0) return -1; // ← 12A < 12A.1
  if (bDecParts.length === 0 && aDecParts.length > 0) return 1;
  for (let i = 0; i < Math.max(aDecParts.length, bDecParts.length); i++) {
    const av = Number.isFinite(aDecParts[i]) ? aDecParts[i] : 0;
    const bv = Number.isFinite(bDecParts[i]) ? bDecParts[i] : 0;
    if (av !== bv) return av - bv;  // ← 12.1 < 12.2, ook 12.1 < 12.1.2
  }
  return 0;
}
```

De drie stappen zijn bewust sequentieel: integer-verschil beslist eerst, letter-suffix daarna, decimals als laatste. Dit garandeert dat `12 < 12A < 12.1` altijd correct uitkomt, ongeacht de volgorde waarin fases zijn aangemaakt.

---

### Directory Naamgeving: `normalizePhaseName()`

GSD slaat fasen op als directories onder `.planning/phases/`. De naam volgt altijd het patroon `<genormaliseerd-nummer>-<slug>`. De normalisatie zorgt voor consistente alfabetische sortering op schijf:

```javascript
// core.cjs:177-184
function normalizePhaseName(phase) {
  const match = String(phase).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);
  if (!match) return phase;
  const padded = match[1].padStart(2, '0'); // ← "1" → "01", "9" → "09", "12" → "12"
  const letter = match[2] ? match[2].toUpperCase() : ''; // ← "12a" → "12A"
  const decimal = match[3] || '';                         // ← ".1.2" blijft ".1.2"
  return padded + letter + decimal;
}
```

Zero-padding regels:
- Integers korter dan 2 cijfers krijgen een voorloopnul: `1` → `01`, `9` → `09`
- Integers van 2 of meer cijfers worden niet gepad: `12` → `12`, `100` → `100`
- Letter suffix wordt altijd naar hoofdletter geconverteerd
- Decimale segmenten worden niet gepad

Voorbeelden van directory-namen:

| Input | Normalized | Directory naam |
|-------|-----------|----------------|
| `1` | `01` | `01-fundament/` |
| `12a` | `12A` | `12A-variant/` |
| `3.1` | `03.1` | `03.1-subfase/` |

---

### Herindeling bij Verwijdering

Wanneer je een fase verwijdert met `/gsd:remove-phase`, herindelt GSD de overblijvende fasen automatisch. Het gedrag hangt af van het format:

#### Integer fase verwijderd

Alle hogere integer fasen schuiven één omlaag. Als je fase `03` verwijdert:
- `04-naam` → `03-naam`
- `05-naam` → `04-naam`
- `04A-naam` → `03A-naam` (letter-suffix fasen schuiven mee)
- `04.1-naam` → `03.1-naam` (decimal kinderen schuiven mee met hun bovenliggende fase)

ROADMAP.md en STATE.md worden tegelijkertijd bijgewerkt.

#### Decimal fase verwijderd

Alleen de sibling decimals van dezelfde bovenliggende fase schuiven omlaag. Als je fase `06.2` verwijdert:
- `06.3-naam` → `06.2-naam`
- `06.4-naam` → `06.3-naam`
- `07-naam` blijft `07-naam` (andere bovenliggende fase, niet aangeraakt)

Dit gedrag staat in `phase.cjs:492-539` (decimal) en `phase.cjs:541-617` (integer).

---

### Zie ook

- command-flow.md — Fase lifecycle in de uitvoeringsflow
- state-management.md — Hoe fase-nummers worden bijgehouden in STATE.md



---


## Git Integratie


### Scenario

Je executor agent heeft plan 01 afgerond. Nu moet het werk gecommit worden. Maar wacht — staat `.planning/` in `.gitignore`? En is `commit_docs` wel op `true` gezet? GSD's commit-wrapper controleert beide voorwaarden voordat er ook maar één bestand gestaged wordt.

---

### De Commit Wrapper: `cmdCommit()`

GSD's commit-commando is een wrapper om `git commit` heen. Het voert twee checks uit vóór de daadwerkelijke commit, en slaat de hele operatie stil over als een van de checks faalt:

```javascript
// commands.cjs:216-262
function cmdCommit(cwd, message, files, raw, amend) {
  const config = loadConfig(cwd);

  // Check 1: commit_docs moet true zijn in config.json
  if (!config.commit_docs) {
    output({ committed: false, reason: 'skipped_commit_docs_false' }, raw, 'skipped');
    return; // <- stil overgeslagen, geen error
  }

  // Check 2: .planning/ mag niet in .gitignore staan
  if (isGitIgnored(cwd, '.planning')) {
    output({ committed: false, reason: 'skipped_gitignored' }, raw, 'skipped');
    return; // <- stil overgeslagen, geen error
  }

  // Stage bestanden (default: hele .planning/ directory)
  const filesToStage = files && files.length > 0 ? files : ['.planning/'];
  for (const file of filesToStage) {
    execGit(cwd, ['add', file]); // <- individuele bestanden of .planning/ als fallback
  }

  // Commit of amend
  const commitArgs = amend
    ? ['commit', '--amend', '--no-edit']  // <- amend mode: bericht ongewijzigd
    : ['commit', '-m', message];
  const commitResult = execGit(cwd, commitArgs);

  // Geef hash terug bij succes
  const hashResult = execGit(cwd, ['rev-parse', '--short', 'HEAD']);
  output({ committed: true, hash: hashResult.stdout }, raw, hashResult.stdout);
}
```

De twee checks zijn opzettelijk stil: een overgeslagen commit is geen fout, maar een geconfigureerde keuze. De aanroeper ontvangt `{ committed: false, reason: '...' }` en kan daarnaar handelen.

---

### De `--no-index` Truc: `isGitIgnored()`

De gitignore-check gebruikt een niet-voor-de-hand-liggende vlag:

```javascript
// core.cjs:134-148
function isGitIgnored(cwd, targetPath) {
  try {
    // --no-index checkt .gitignore regels onafhankelijk van of het bestand al getrackt is.
    // Zonder --no-index geeft git check-ignore "not ignored" voor getrackte bestanden,
    // ook als .gitignore ze expliciet noemt — verwarrend gedrag bij bestanden die
    // ooit gecommit waren voordat ze aan .gitignore toegevoegd werden.
    execSync(
      'git check-ignore -q --no-index -- ' + targetPath.replace(/[^a-zA-Z0-9._\-/]/g, ''),
      { cwd, stdio: 'pipe' }
    );
    return true;  // <- exit code 0 = bestand is genegeerd
  } catch {
    return false; // <- non-zero exit = bestand is NIET genegeerd
  }
}
```

Waarom `--no-index` essentieel is: stel, `.planning/` werd in een vroeg commit-stadium al gecommit, en daarna aan `.gitignore` toegevoegd. Zonder `--no-index` zou `git check-ignore` rapporteren "not ignored" omdat het bestand getrackt is — de check zou onterecht groen lichten. Met `--no-index` evalueert git puur de `.gitignore`-regels, los van de tracking-status.

---

### Drie Branch Strategieën

GSD ondersteunt drie manieren om branches te beheren. De strategie wordt ingesteld via `branching_strategy` in `config.json`:

| Strategie | Waarde | Branch aangemaakt | Naam template |
|-----------|--------|-------------------|---------------|
| Geen (standaard) | `none` | Nooit — werk gaat op huidige branch | n.v.t. |
| Per fase | `phase` | Bij start van elke fase | `phase_branch_template` |
| Per milestone | `milestone` | Bij start van elke milestone | `milestone_branch_template` |

#### `none` (standaard)

Geen branch management. GSD commit direct op de actieve branch. Geschikt voor projecten die hun eigen branching-strategie hanteren buiten GSD.

#### `phase`

```json
{
  "branching_strategy": "phase",
  "phase_branch_template": "gsd/{phase}-{slug}"
}
```

Elke fase krijgt een eigen branch. Template-variabelen: `{phase}` (fase-nummer zoals `01`), `{slug}` (slugified fase-naam). Voorbeeld: `gsd/01-fundament`.

#### `milestone`

```json
{
  "branching_strategy": "milestone",
  "milestone_branch_template": "milestone/{milestone}-{slug}"
}
```

Alle fasen binnen een milestone werken op dezelfde branch. Template-variabelen: `{milestone}` (versienummer), `{slug}` (slugified milestone-naam). Voorbeeld: `milestone/1.0-mvp`.

---

### Branch Naam Pre-Computation

GSD berekent de branch-naam niet op het moment van committen, maar al bij de initialisatie van `execute-phase`. Dit staat in `init.cjs:55-63`:

```javascript
// init.cjs:55-63
branch_name: config.branching_strategy === 'phase' && phaseInfo
  ? config.phase_branch_template
      .replace('{phase}', phaseInfo.phase_number)     // <- bijv. "01"
      .replace('{slug}', phaseInfo.phase_slug || 'phase')  // <- bijv. "fundament"
  : config.branching_strategy === 'milestone'
    ? config.milestone_branch_template
        .replace('{milestone}', milestone.version)    // <- bijv. "1.0"
        .replace('{slug}', generateSlugInternal(milestone.name) || 'milestone')
    : null,  // <- null als branching_strategy === 'none'
```

De branch-naam wordt als `branch_name` teruggegeven in het init-resultaat. De executor agent gebruikt deze waarde om bij de start van de fase naar de juiste branch te checkoutten (of hem aan te maken als hij niet bestaat).

---

### Zie ook

- config-systeem.md — `commit_docs` en `branching_strategy` configuratiesleutels
- command-flow.md — Waar de commit-stap in de uitvoeringsflow zit



---


## Hooks Systeem


### Scenario

Je wilt dat er automatisch iets gebeurt wanneer een fase wordt afgerond — een Slack-notificatie sturen, een CI-pipeline triggeren, of een externe service aanroepen. Heeft GSD hiervoor hooks? Het eerlijke antwoord: beperkt. Er is geen eigen event-driven hooks API in GSD. Wat er wel is, zijn drie mechanismen die je kunt benutten.

---

### Wat Er WEL Is

#### 1. Claude Code SessionStart Hook

GSD registreert één hook in Claude Code's `settings.json`: de update-checker. Deze wordt uitgevoerd bij elke nieuwe Claude Code-sessie:

```json
// ~/.claude/settings.json (of equivalent runtime config)
"SessionStart": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "node \"/Users/pviminimac/.claude/hooks/gsd-check-update.js\""
      }
    ]
  }
]
```

Dit is een **Claude Code feature**, niet een GSD-specifieke hooks API. GSD installeert de hook bij setup, maar het mechanisme zelf komt van Claude Code (of een compatible runtime zoals OpenCode, Gemini).

Wat `gsd-check-update.js` doet:
- Detecteert de geinstalleerde GSD-versie (lokaal of globaal)
- Checkt npm in de achtergrond op een nieuwere versie
- Schrijft het resultaat naar een cache-bestand (`~/.claude/cache/gsd-update-check.json`)
- Bij de volgende sessie leest GSD de cache en toont een update-melding indien beschikbaar

Dit is de enige hook die GSD zelf registreert. Er zijn geen andere lifecycle-hooks.

#### 2. `state json` als Read-Interface

GSD's STATE.md bevat een YAML-frontmatter die machine-leesbare projectstatus biedt. Externe scripts kunnen deze opvragen via:

```bash
node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json
```

Dit geeft gestructureerde JSON terug met de huidige fase, plan-nummers, status en voortgang. Het is een **read-interface**, geen callback-systeem: je pollt het actief, GSD belt niet naar jou terug.

Waarom bestaat de frontmatter? De state.cjs-code zegt het expliciet:

```javascript
// state.cjs:553-557
/**
 * Extract machine-readable fields from STATE.md markdown body and build
 * a YAML frontmatter object. Allows hooks and scripts to read state
 * reliably via `state json` instead of fragile regex parsing.
 */
```

Gebruik dit als integratiepunt voor externe scripts die weten wanneer een plan of fase voltooid is.

#### 3. `workflow._auto_chain_active` als Event Propagation

GSD gebruikt een ephemere config-vlag als intern signaal voor auto-advance ketens:

```bash
## Instellen (bij start van een automatische keten)
node "./.claude/get-shit-done/bin/gsd-tools.cjs" config-set workflow._auto_chain_active true

## Lezen (door workflows bij elk nieuwe stap)
AUTO_CHAIN=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" config-get workflow._auto_chain_active)
```

Dit is geen echte event-emitter. Het is een vlag in `config.json` die fungeert als "is er momenteel een auto-keten actief?". Workflows lezen hem bij start en gedragen zich anders als hij `true` is (checkpoints worden overgeslagen, beslissingen worden automatisch gemaakt). Bij een milestone-grens of handmatige interventie wordt hij teruggezet op `false`.

---

### Wat Er NIET Is

GSD heeft geen eigen hooks-registratie systeem. In de broncode (`lib/*.cjs`) zijn er geen:

- `on_event()` registraties
- `before_execute` / `after_plan` callbacks
- Event-emitter instanties
- Plugin systeem voor lifecycle hooks

Als je zocht naar iets als `hooks.register('phase:complete', myCallback)` of een `hooks.js` configuratiebestand — dat bestaat niet in GSD. De broncode bevat geen hook-registratie code.

---

### Praktische Alternatieven

Als je automatisering wilt op basis van GSD-events, zijn er drie werkende patronen:

#### Polling via `state json`

```bash
##!/bin/bash
## Extern script dat wacht tot een plan compleet is
while true; do
  STATUS=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json | python3 -c "import sys,json; print(json.load(sys.stdin).get('status',''))")
  if [ "$STATUS" = "complete" ]; then
    echo "Fase klaar, stuur notificatie..."
    break
  fi
  sleep 30
done
```

#### CI/CD via Git Hooks

Omdat GSD werkt naar git commits, kun je standaard git hooks gebruiken:

```bash
## .git/hooks/post-commit
## Wordt getriggerd na elke GSD-commit (commit_docs: true)
if git log -1 --pretty=%B | grep -q "^docs("; then
  echo "GSD metadata commit gedetecteerd"
  # trigger CI, stuur webhook, etc.
fi
```

Dit is een git hook, niet een GSD hook — maar het werkt omdat GSD zijn metadata commit met een herkenbaar commit-format schrijft.

#### Shell Aliases

```bash
## In ~/.zshrc of ~/.bashrc
alias gsd-execute='node ./.claude/get-shit-done/bin/gsd-tools.cjs && mijn-post-execute-script.sh'
```

Eenvoudig maar effectief voor persoonlijk gebruik.

---

### Zie ook

- state-management.md — STATE.md frontmatter als data source voor `state json`
- config-systeem.md — `workflow._auto_chain_active` en `workflow.auto_advance` vlaggen



---

# Deel 2: Commando-referentie

---

## GSD Commando's — Overzicht en Categorieen


> Startpagina voor de commando-referentie. Gebruik deze pagina als je wilt weten: "welk commando
> gebruik ik nu?" via de decision trees, of als je een overzicht wilt van alle ~33 user-facing
> commando's gegroepeerd per levenscyclusfase.
>
> Voor de volledige documentatie per commando: zie commando-referentie.md.

---

### De 8 categorieen

GSD's ~33 commando's volgen de projectlevenscyclus: van projectstart tot milestone-afsluiting.
De volgorde hieronder is de logische volgorde van gebruik.

---

#### 1. Projectstart

Commando's om een project op te zetten of een bestaande codebase te onboarden.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:new-project` | Nieuw project starten: vragen, requirements, roadmap aanmaken |
| `/gsd:map-codebase` | Bestaande codebase analyseren en in kaart brengen |
| `/gsd:new-milestone` | Nieuwe milestone starten (v2, v3...) na afsluiting van vorige |

**Typische volgorde:** `map-codebase` (bij bestaande code) → `new-project` → begin met fasen.

---

#### 2. Fase Voorbereiding

Optionele maar krachtige stappen om een fase te verkennen voordat je plant en uitvoert.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:discuss-phase N` | Jouw visie en voorkeuren vastleggen als "locked decisions" |
| `/gsd:research-phase N` | Diep technisch onderzoek via parallelle onderzoeksagents |
| `/gsd:list-phase-assumptions N` | Bekijk wat GSD van plan is voor deze fase |

**Typische volgorde:** `discuss-phase` (jouw richting) → `research-phase` (technische diepgang) → plan.

---

#### 3. Fase Plannen en Uitvoeren

De kern van GSD: plannen maken en uitvoeren.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:plan-phase N` | Gedetailleerd plan met taken en waves aanmaken |
| `/gsd:validate-phase N` | Test-architectuur valideren (wave 0) na planning |
| `/gsd:execute-phase N` | Alle plannen uitvoeren (parallel waar mogelijk) |

**Typische volgorde:** `plan-phase` → `execute-phase`. `validate-phase` is optioneel maar aanbevolen bij complexe fasen.

---

#### 4. Testen en Debuggen

Verificatie van uitvoerd werk en systematisch debuggen.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:verify-work N` | Interactieve User Acceptance Testing (UAT) per feature |
| `/gsd:diagnose-issues` | Systematisch debuggen met parallelle analyse-agents |
| `/gsd:add-tests N` | Extra tests toevoegen bij onvoldoende test coverage |

**Typische volgorde:** `verify-work` (wat werkt/niet?) → `diagnose-issues` (wat is het probleem?) → fix → opnieuw `verify-work`.

---

#### 5. Snelle Taken

Voor werk dat buiten de fase-structuur valt: kleine fixes, quick wins, refactors.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:quick "beschrijving"` | Kleine taak direct uitvoeren, geen roadmap nodig |
| `/gsd:quick "beschrijving" --discuss` | Quick taak met korte discussie voor richting |
| `/gsd:quick "beschrijving" --full` | Quick taak met verificatie erbij |

**Vuistregel:** Gebruik `quick` voor alles dat minder dan 30 minuten kost. Geen fase-ceremonie nodig.

---

#### 6. Roadmap Beheer

Fasen toevoegen, herordenen of verwijderen als het plan verandert.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:add-phase "naam"` | Nieuwe fase toevoegen aan het einde van de roadmap |
| `/gsd:insert-phase N "naam"` | Urgente fase tussenvoegen (wordt fase N.1) |
| `/gsd:remove-phase N` | Fase verwijderen die nog niet gestart is |
| `/gsd:plan-milestone-gaps` | Gaps uit audit omzetten in nieuwe fasen |

**Tip:** Gebruik `insert-phase` (niet `add-phase`) als je mid-project werk ontdekt dat blokkerend is.

---

#### 7. Milestone Afsluiting

Controleren of alles klopt, archiveren en afsluiten.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:audit-milestone` | Controleer of alle requirements gedekt zijn (vindt gaps) |
| `/gsd:complete-milestone` | Archiveer milestone, maak git-tag aan, schrijf retrospective |

**Typische volgorde:** `audit-milestone` → gaps fixen → `complete-milestone`.

---

#### 8. Sessie Management

Dagelijkse workflow-commando's: start, stop, herstel, debug.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:progress` | Statusoverzicht met voortgang en suggestie voor volgende stap |
| `/gsd:resume-work` | Hervat werk met volledige context na een pauze |
| `/gsd:pause-work` | Sla context op voor later, zodat je kunt hervatten |
| `/gsd:debug "bug"` | Debug-sessie die overleeft na `/clear` |

**Tip:** Begin elke sessie met `/gsd:progress`. Sluit elke sessie af met `/gsd:pause-work`.

---

#### 9. Configuratie

Project-instellingen beheren.

| Commando | Beschrijving |
|----------|-------------|
| `/gsd:settings` | Alle instellingen interactief aanpassen |
| `/gsd:set-profile quality\|balanced\|budget` | Snel wisselen van modelprofiel |
| `/gsd:health` | Check .planning/ structuurintegriteit; `--repair` fixt automatisch |

---

### De drie varianten per commando

Elk "substantief" commando (execute-phase, plan-phase, verify-work, etc.) heeft drie optionele
varianten die extra review-lagen toevoegen.

| Variant | Suffix | Wat het toevoegt | Wanneer gebruiken |
|---------|--------|-----------------|-------------------|
| **Base** | *(geen)* | Standaard workflow, snel en efficiënt | Default; geschikt voor de meeste situaties |
| **Team** | `-team` | Specialisten werken samen als team; debat + consensus | Complexe beslissingen met meerdere technische invalshoeken |
| **Review Teamagents** | `-review-teamagents` | Onafhankelijke reviewers (geen samenwerking); parallelle audit | Objectieve kwaliteitscontrole; reviewers zien elkaars feedback niet |
| **Review Codex** | `-review-codexcli` | Externe Codex CLI audit (GPT-4 model) met fallback naar teamagents | Code security audit via een ander model; extra zekerheid bij kritiek werk |

**Welk workflow-bestand wordt geladen per variant?**

| Variant | Workflow-bestand |
|---------|-----------------|
| Base | `workflows/execute-phase.md` |
| `-team` | `workflows/execute-phase-team.md` (of vergelijkbaar) |
| `-review-teamagents` | `workflows/execute-phase-review-teamagents.md` |
| `-review-codexcli` | `workflows/execute-phase-review-codexcli.md` |

**Voorbeeld:** voor `execute-phase`:
```
/gsd:execute-phase 3                      ← standaard
/gsd:execute-phase-team 3                 ← team-variant
/gsd:execute-phase-review-teamagents 3    ← onafhankelijke review
/gsd:execute-phase-review-codexcli 3      ← Codex CLI audit
```

**Vuistregel:** Start altijd met de base variant. Gebruik varianten alleen als je extra vertrouwen
nodig hebt bij kritieke of complexe fasen — ze kosten meer tokens en tijd.

---

### Decision Trees: welk commando gebruik ik?

#### Scenario A: "Ik begin een nieuw project"

```
Heb je al bestaande code?
├── NEE → /gsd:new-project
│            (GSD stelt vragen, maakt requirements + roadmap)
└── JA  → Eerst: /gsd:map-codebase
              (GSD analyseert de codebase structuur)
           Dan: /gsd:new-project  OF  /gsd:new-milestone
              Was dit al een GSD-project? ─ JA → /gsd:new-milestone
                                         └ NEE → /gsd:new-project
```

---

#### Scenario B: "Ik wil een fase uitvoeren"

```
Weet je precies wat je wilt?
│
├── NEE (onbekend domein of technologie)
│     └── /gsd:research-phase N
│           (parallelle onderzoeksagents, duurt 10-20 min)
│
├── JA, maar ik wil mijn voorkeuren vastleggen
│     └── /gsd:discuss-phase N
│           (locked decisions -> planner houdt ze aan)
│
├── Wil je zien wat GSD van plan is?
│     └── /gsd:list-phase-assumptions N
│           (leest bestaande RESEARCH/CONTEXT, toont aannames)
│
└── Klaar om te plannen en uit te voeren
      └── /gsd:plan-phase N
            └── /gsd:execute-phase N
                  └── /gsd:verify-work N
                        │
                        └── Gaps gevonden?
                              JA → /gsd:diagnose-issues
                                   /gsd:plan-phase N --gaps
                                   /gsd:execute-phase N --gaps-only
                                   /gsd:verify-work N  (opnieuw)
```

---

#### Scenario C: "Er gaat iets mis"

```
Wat is het probleem?
│
├── Tests falen / features werken niet zoals verwacht
│     └── /gsd:verify-work N
│           (systematische UAT per feature; toont wat wel/niet werkt)
│
├── Ik weet dat er een bug is, maar niet waar
│     └── /gsd:diagnose-issues
│           (parallelle debug-agents; root cause analyse)
│
├── Ik moet een specifieke bug debuggen en wil context bewaren over /clear
│     └── /gsd:debug "beschrijving van de bug"
│           (overleeft /clear; persistente debug-sessie)
│
└── .planning/ structuur lijkt kapot / commando's werken niet
      └── /gsd:health --repair
            (controleert en repareert .planning/ structuur automatisch)
```

---

#### Scenario D: "Ik wil iets kleins doen"

```
Hoeveel werk is het?
│
├── Klein (< 30 min), ik weet precies wat
│     └── /gsd:quick "beschrijf de taak"
│
├── Klein, maar ik wil eerst even bespreken
│     └── /gsd:quick "beschrijf de taak" --discuss
│
├── Klein maar kritiek (kwaliteit belangrijk)
│     └── /gsd:quick "beschrijf de taak" --full
│           (voegt verificatiestap toe)
│
└── Groter dan 30 min → gebruik normale fase-workflow
      /gsd:plan-phase N  →  /gsd:execute-phase N
```

---

### Zie ook

- commando-referentie.md — Individuele documentatie per commando met referentiekaart (wanneer/waarom/wat) en deep dive (interne werking, init JSON, agent spawning)
- ../01-architectuur/gsd-tools-anatomie.md — Technische diepgang: hoe de CLI-router en library-modules werken die alle commando's ondersteunen
- ../01-architectuur/command-flow.md — De zeven stappen van commando-invoer tot output: workflow-laad, init compound command, agent-spawning



---


## GSD Commando's — Volledige Referentie


> Per commando: een **referentiekaart** (scanbaar, max 15 regels) en een **deep dive** (interne
> werking, init JSON velden, agent spawning, code snippets). Commando's zijn gegroepeerd per
> categorie, in dezelfde volgorde als overzicht-en-categorieen.md.
>
> Zie ../01-architectuur/command-flow.md voor de overkoepelende
> zeven-stappen flow van commando-invoer tot output.

---

### Categorie 1: Projectstart

---

#### /gsd:new-project

**Wanneer:** Bij het starten van een nieuw project — greenfield (lege codebase) of brownfield (bestaande code).
**Waarom:** Zet de volledige .planning/ structuur op: PROJECT.md, REQUIREMENTS.md, ROADMAP.md met fasen.
**Wat het doet:** Spawnt research-agents die je project analyseren, een synthesizer die de bevindingen bundelt, en een roadmapper die de fase-indeling maakt.
**Varianten:** `-team`, `-review-teamagents`, `-review-codexcli`
**Voorbeeld:**
```
/gsd:new-project
/gsd:new-project --prd mijn-spec.md
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init new-project
```

**Init JSON velden (init.cjs:188-217):**

```javascript
// init.cjs:188-217 -- context bundler voor new-project
{
  // Models (drie gespecialiseerde roles)
  researcher_model: resolveModelInternal(cwd, 'gsd-project-researcher'), // <- sonnet bij balanced
  synthesizer_model: resolveModelInternal(cwd, 'gsd-research-synthesizer'), // <- sonnet
  roadmapper_model: resolveModelInternal(cwd, 'gsd-roadmapper'), // <- inherit (opus) bij balanced

  // Brownfield detectie: scant op code/package files
  has_existing_code: hasCode,       // <- true als *.ts/*.py/*.go etc. gevonden
  is_brownfield: hasCode || hasPackageFile, // <- stuurde brownfield-pad
  needs_codebase_map: is_brownfield && !has_codebase_map, // <- suggest map-codebase eerst

  // Brave Search beschikbaarheid
  brave_search_available: hasBraveSearch, // <- controleert ~/.gsd/brave_api_key
}
```

**Agent spawning:**
1. `gsd-project-researcher` — stelt vragen aan gebruiker, verzamelt project-informatie
2. `gsd-research-synthesizer` — bundelt onderzoeksresultaten tot requirements
3. `gsd-roadmapper` — vertaalt requirements naar ROADMAP.md met fasen

**Edge cases:**
- Als `needs_codebase_map` = true: workflow suggereert eerst `/gsd:map-codebase`
- Als `.planning/` al bestaat: vraagt bevestiging voor overschrijven
- Als `--prd` flag meegegeven: slaat interactieve vragenronde over, gebruikt het PRD-bestand direct

---

#### /gsd:map-codebase

**Wanneer:** Vóór `new-project` als er al bestaande code is; of om een bestaand project te re-indexeren.
**Waarom:** Maakt een gestructureerd overzicht van de codebase: architectuur, dependencies, bestandsstructuur.
**Wat het doet:** Spawnt een `gsd-codebase-mapper` agent die de codebase analyseert en `.planning/codebase/*.md` bestanden schrijft.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:map-codebase
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init map-codebase
```

**Init JSON velden (init.cjs:575-597):**

```javascript
// init.cjs:575-597 -- context bundler voor map-codebase
{
  mapper_model: resolveModelInternal(cwd, 'gsd-codebase-mapper'), // <- sonnet

  // Config flags
  search_gitignored: config.search_gitignored,   // <- false: skip .gitignored files
  parallelization: config.parallelization,        // <- parallelle map-agents bij grote codebases

  // Bestaande maps
  existing_maps: existingMaps,    // <- lijst van *.md in .planning/codebase/
  has_maps: existingMaps.length > 0, // <- true = update-modus, false = eerste keer
}
```

**Output:** `.planning/codebase/` directory met Markdown-bestanden per onderdeel van de codebase.

**Edge cases:**
- `search_gitignored: false` (default) — `.gitignored` bestanden worden overgeslagen
- Bij update-modus (`has_maps: true`) — bestaande maps worden bijgewerkt, niet overschreven

---

#### /gsd:new-milestone

**Wanneer:** Na het afsluiten van een milestone (via `complete-milestone`) om een nieuwe te starten (v2, v3...).
**Waarom:** Reset de roadmap voor de volgende milestone zonder de .planning/ structuur te verwijderen.
**Wat het doet:** Vraagt om nieuwe milestone-beschrijving, maakt een nieuwe ROADMAP.md sectie aan, werkt STATE.md bij.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:new-milestone
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init new-milestone
```

**Init JSON velden (init.cjs:221-251):**

```javascript
// init.cjs:221-251 -- context bundler voor new-milestone
{
  // Dezelfde models als new-project (researcher + roadmapper)
  researcher_model: resolveModelInternal(cwd, 'gsd-project-researcher'),
  roadmapper_model: resolveModelInternal(cwd, 'gsd-roadmapper'),

  // Huidige milestone (voor continuïteit)
  current_milestone: milestone.version,       // <- bijv. "v1.0"
  current_milestone_name: milestone.name,     // <- bijv. "MVP"

  research_enabled: config.research, // <- of research-stap uitgevoerd wordt
}
```

**Relatie met andere commando's:** `complete-milestone` → `new-milestone` → `plan-phase 1`

---

### Categorie 2: Fase Voorbereiding

---

#### /gsd:discuss-phase

**Wanneer:** Als je specifieke wensen, constraints of beslissingen hebt voor een fase.
**Waarom:** Legt jouw visie vast als "locked decisions" die de planner verplicht moet volgen.
**Wat het doet:** Interactieve sessie: GSD stelt vragen, jij geeft antwoorden, resultaat wordt opgeslagen in `*-CONTEXT.md` in de fase-directory.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:discuss-phase 3
/gsd:discuss-phase 2.1
```

##### Deep dive

Geen eigen init compound command. Gebruikt `init phase-op` voor context-loading.

**Workflow (discuss-phase.md):**
1. Laad fase-context via `init phase-op N`
2. Lees bestaande CONTEXT.md als die bestaat
3. Stel gerichte vragen aan gebruiker over: technologie-keuzes, constraints, scope, preferenties
4. Sla antwoorden op als "locked decisions" in `CONTEXT.md`

**Output:** `.planning/phases/NN-naam/NN-CONTEXT.md` met locked decisions sectie.

**Edge case:** Als `discuss-phase` gevolgd wordt door `research-phase`, leest de researcher de locked decisions en respecteert ze. De planner is verplicht de locked decisions te volgen.

---

#### /gsd:research-phase

**Wanneer:** Bij technisch onbekend domein, nieuwe library/framework, of complexe architectuurbeslissingen.
**Waarom:** Verzamelt diepgaande technische kennis via parallelle onderzoeksagents zodat de planner goed geïnformeerd plant.
**Wat het doet:** Spawnt 4 parallelle `gsd-phase-researcher` agents die elk een ander aspect onderzoeken; resultaten worden gebundeld in `*-RESEARCH.md`.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:research-phase 2
/gsd:research-phase 3 --focus "authentication libraries"
```

##### Deep dive

Gebruikt `init phase-op` voor fase-context. `research_enabled` flag in config bepaalt of dit ook automatisch door `plan-phase` wordt aangeroepen.

**Agent spawning:** Typisch 4 parallelle `gsd-phase-researcher` agents:
- Agent 1: Technologie-landschap en library-vergelijking
- Agent 2: Best practices en patronen
- Agent 3: Edge cases en bekende valkuilen
- Agent 4: Integratie met bestaande stack

**Output:** `.planning/phases/NN-naam/NN-RESEARCH.md`

---

#### /gsd:list-phase-assumptions

**Wanneer:** Als je wilt controleren of GSD je wensen correct heeft begrepen vóór het plannen.
**Waarom:** Transparantie: toont exact welke aannames de planner zal maken op basis van CONTEXT.md en RESEARCH.md.
**Wat het doet:** Leest fase-context en presenteert een lijst van aannames en beslissingen die de planner zou maken.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:list-phase-assumptions 2
```

##### Deep dive

Lichtgewicht commando zonder eigen init. Leest direct:
- `CONTEXT.md` (locked decisions van `discuss-phase`)
- `RESEARCH.md` (bevindingen van `research-phase`)
- ROADMAP.md fase-doelen

Presenteert: aannames over technologie, scope, volgorde, en vraagt bevestiging.

---

### Categorie 3: Fase Plannen en Uitvoeren

---

#### /gsd:plan-phase

**Wanneer:** Standaard stap vóór `execute-phase`: maakt PLAN.md bestanden aan voor alle taken in een fase.
**Waarom:** Vertaalt fase-doelen naar uitvoerbare PLAN.md bestanden met gegroepeerde waves voor parallelle executie.
**Wat het doet:** Spawnt `gsd-planner` die PLAN.md bestanden schrijft; optioneel `gsd-phase-researcher` voor extra research; `gsd-plan-checker` verifieert de plannen.
**Varianten:** `-team`, `-review-teamagents`, `-review-codexcli`
**Voorbeeld:**
```
/gsd:plan-phase 2
/gsd:plan-phase 2 --prd spec.md
/gsd:plan-phase 2 --gaps
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init plan-phase 2
```

**Init JSON velden (init.cjs:98-133):**

```javascript
// init.cjs:98-133 -- context bundler voor plan-phase
{
  // Drie agent-models
  researcher_model: resolveModelInternal(cwd, 'gsd-phase-researcher'), // <- sonnet
  planner_model: resolveModelInternal(cwd, 'gsd-planner'),            // <- inherit (opus)
  checker_model: resolveModelInternal(cwd, 'gsd-plan-checker'),       // <- sonnet

  // Workflow flags uit config.json
  research_enabled: config.research,           // <- true: research-stap voor planning
  plan_checker_enabled: config.plan_checker,   // <- true: plan-checker na planning
  nyquist_validation_enabled: config.nyquist_validation, // <- sampling-gebaseerde check

  // Fase-artifacts (al aanwezig?)
  has_research: phaseInfo?.has_research,       // <- true: RESEARCH.md bestaat al
  has_context: phaseInfo?.has_context,         // <- true: CONTEXT.md met locked decisions
  has_plans: phaseInfo?.plans?.length > 0,     // <- true: herplanning of gap-run
  phase_req_ids,                               // <- requirement-IDs uit ROADMAP.md
}
```

**Agent spawning:**
1. (Optioneel) `gsd-phase-researcher` — als `research_enabled` en geen bestaand RESEARCH.md
2. `gsd-planner` — schrijft PLAN.md bestanden (één per plan, gegroepeerd in waves)
3. (Optioneel) `gsd-plan-checker` — verifieert of plannen logisch en uitvoerbaar zijn (max 3 revisie-iteraties)

**Flags:**
- `--prd <bestand>` — gebruikt een PRD-document als input, slaat interactieve discussie over
- `--gaps` — herplanning alleen voor geïdentificeerde gaps (na `verify-work`)
- `--skip-research` — forceert overslaan van research-stap

**Relatie:** `plan-phase` output (PLAN.md bestanden) is de directe input voor `execute-phase`.

---

#### /gsd:validate-phase

**Wanneer:** Na `plan-phase`, vóór `execute-phase`: optionele test-architectuur validatie.
**Waarom:** Controleert of de test-aanpak in de plannen haalbaar en volledig is (wave 0 check).
**Wat het doet:** Analyseert PLAN.md bestanden op test-strategie, dekking van requirements, en realiseerbaarheid van de wave-structuur.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:validate-phase 2
```

##### Deep dive

Lichtgewicht validatie-commando. Leest de PLAN.md bestanden in de fase-directory en controleert:
- Wave-afhankelijkheden zijn consistent
- Test-taken dekken de functionele requirements
- Geen circulaire afhankelijkheden tussen waves

Output: validatie-rapport; bij problemen: gedetailleerde aanbevelingen voor herplanning.

---

#### /gsd:execute-phase

**Wanneer:** Na `plan-phase`: de centrale uitvoeringsstap waar het daadwerkelijke werk gebeurt.
**Waarom:** Voert alle PLAN.md taken uit via wave-gebaseerde parallelle executie; elke plan krijgt een frisse 200k context window.
**Wat het doet:** Leest PLAN.md bestanden, groepeert ze per wave, spawnt `gsd-executor` agents per plan, verzamelt SUMMARY.md output, werkt STATE.md en ROADMAP.md bij.
**Varianten:** `-team`, `-review-teamagents`, `-review-codexcli`
**Voorbeeld:**
```
/gsd:execute-phase 1
/gsd:execute-phase 2 --gaps-only
/gsd:execute-phase-team 3
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init execute-phase 1
```

**Init JSON velden (init.cjs:26-80):**

```javascript
// init.cjs:26-80 -- de "context bundler" voor execute-phase
const result = {
  // Models voor twee agent-types
  executor_model: resolveModelInternal(cwd, 'gsd-executor'),   // <- sonnet bij balanced
  verifier_model: resolveModelInternal(cwd, 'gsd-verifier'),   // <- sonnet bij balanced

  // Config flags: parallelisatie en git-strategie
  commit_docs: config.commit_docs,          // <- true: planningsdocs worden gecommit
  parallelization: config.parallelization,  // <- true: plans in dezelfde wave parallel
  branching_strategy: config.branching_strategy, // <- 'none' | 'phase' | 'milestone'

  // Fase-inventory: welke plans moeten uitgevoerd worden?
  phase_dir: phaseInfo?.directory,                      // <- '.planning/phases/01-fundament'
  plans: phaseInfo?.plans,                              // <- alle PLAN.md bestanden
  incomplete_plans: phaseInfo?.incomplete_plans,        // <- plans zonder SUMMARY.md
  plan_count: phaseInfo?.plans?.length,                 // <- totaal aantal plans
  incomplete_count: phaseInfo?.incomplete_plans?.length, // <- hoeveel te doen

  // Pre-computed git branch naam (vermijdt herberekening)
  branch_name: /* berekend op basis van branching_strategy */ null,

  // Milestone context
  milestone_version: milestone.version,     // <- bijv. "v1.0"
};
```

**Agent spawning:**
1. Orchestrator leest init JSON, groepeert `incomplete_plans` per wave
2. Per wave: spawnt `gsd-executor` agents (één per plan) — parallel als `parallelization: true`
3. Na alle waves: optionele `gsd-verifier` agent als `verifier_enabled: true`
4. Afsluiting: `state advance-plan`, `roadmap update-plan-progress`, `phase complete` (als alle plans klaar)

**Wave-structuur:**
Elke PLAN.md heeft frontmatter `wave: N` en `depends_on: [planid]`. De orchestrator sorteert plans op wave-nummer; plans in dezelfde wave worden parallel uitgevoerd.

**Zie ook:** command-flow.md voor de volledige zeven-stappen flow.

---

### Categorie 4: Testen en Debuggen

---

#### /gsd:verify-work

**Wanneer:** Na `execute-phase`: voor feature-voor-feature UAT (User Acceptance Testing).
**Waarom:** Systematische verificatie of het gebouwde werk echt werkt zoals verwacht; documenteert gaps.
**Wat het doet:** Spawnt een verificatie-agent die elke requirement/feature doorloopt, test, en rapporteert. Bij gaps: automatisch `diagnose-issues` + `plan-phase --gaps` + `execute-phase --gaps-only`.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:verify-work 2
/gsd:verify-work 3 --interactive
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init verify-work 2
```

**Init JSON velden (init.cjs:343-361):**

```javascript
// init.cjs:343-361 -- context bundler voor verify-work
{
  // Models voor verificatie en gap-planning
  planner_model: resolveModelInternal(cwd, 'gsd-planner'),           // <- voor gap-planning
  checker_model: resolveModelInternal(cwd, 'gsd-plan-checker'),      // <- voor plan-check

  // Fase-info
  phase_dir: phaseInfo?.directory,
  phase_number: phaseInfo?.phase_number,
  phase_name: phaseInfo?.phase_name,

  // Bestaande verificatie-artifacts
  has_verification: phaseInfo?.has_verification, // <- VERIFICATION.md bestaat al
}
```

**Automatische gap-herstel cyclus:**
1. Verificatie agent test alle features
2. Gaps gevonden → `diagnose-issues` identificeert root cause
3. `plan-phase N --gaps` → nieuwe PLAN.md bestanden voor de gaps
4. `execute-phase N --gaps-only` → alleen de gap-plans uitvoeren
5. Opnieuw `verify-work` → loop totdat alle gaps opgelost zijn

---

#### /gsd:diagnose-issues

**Wanneer:** Als tests falen, bugs opduiken, of als je niet weet waarom iets niet werkt.
**Waarom:** Systematische root-cause analyse via parallelle agents die elk een ander hypothese onderzoeken.
**Wat het doet:** Spawnt parallelle `gsd-executor` agents die hypothesen testen; bundelt bevindingen in een diagnose-rapport.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:diagnose-issues
/gsd:diagnose-issues "API calls returnen 403 na deployment"
```

##### Deep dive

Geen eigen init compound command. Werkt zonder fase-context.

**Agent spawning:** Typisch 3-4 parallelle diagnose-agents:
- Agent 1: Reproduceert het probleem stap voor stap
- Agent 2: Analyseert logs en error messages
- Agent 3: Onderzoekt recente code-wijzigingen (git log/diff)
- Agent 4: Controleert configuratie en environment

Output: diagnose-rapport met root cause, bewijsmateriaal, en aanbevolen fixes.

---

#### /gsd:add-tests

**Wanneer:** Na `execute-phase` als test coverage onvoldoende is, of specifieke edge cases ontbreken.
**Waarom:** Voegt gerichte tests toe zonder de hele fase te herplannen.
**Wat het doet:** Analyseert bestaande tests, identificeert gaps in coverage, schrijft gerichte test-cases.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:add-tests 2
/gsd:add-tests 3 "edge cases voor auth token expiry"
```

##### Deep dive

Lichtgewicht commando dat fase-context laadt via `init phase-op`.

Identificeert:
- Ongedekte requirements
- Missing edge cases
- Integratie-tests die ontbreken

Schrijft test-bestanden direct (geen aparte PLAN.md cyclus).

---

### Categorie 5: Snelle Taken

---

#### /gsd:quick

**Wanneer:** Voor kleine taken (< 30 minuten) die buiten de fase-structuur vallen: fixes, utility functions, refactors, kleine features.
**Waarom:** Volledige fase-ceremonie is overkill voor kleine werkstukken. Quick biedt dezelfde agentstructuur zonder de planning-overhead.
**Wat het doet:** Maakt een tijdelijke task-directory aan in `.planning/quick/`, spawnt planner + executor, optioneel verifier.
**Varianten:** `--discuss`, `--full`
**Voorbeeld:**
```
/gsd:quick "fix de date parsing in utils.ts"
/gsd:quick "voeg een email-validator utility toe" --discuss
/gsd:quick "refactor de auth middleware" --full
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init quick "fix de date parsing"
```

**Init JSON velden (init.cjs:271-301):**

```javascript
// init.cjs:271-301 -- context bundler voor quick
{
  // Vier agent-models (alle roles beschikbaar)
  planner_model: resolveModelInternal(cwd, 'gsd-planner'),
  executor_model: resolveModelInternal(cwd, 'gsd-executor'),
  checker_model: resolveModelInternal(cwd, 'gsd-plan-checker'),
  verifier_model: resolveModelInternal(cwd, 'gsd-verifier'),

  // Quick-specifieke velden
  next_num: nextNum,        // <- auto-incrementerende task-nummer
  slug: slug,               // <- URL-veilige slug van de beschrijving
  description: description, // <- originele beschrijving

  // Task directory
  task_dir: `.planning/quick/${nextNum}-${slug}`, // <- bijv. '.planning/quick/3-fix-date-parsing'
}
```

**Flags:**
- `--discuss` — voegt een korte discussie-stap toe vóór executie (richting meegeven)
- `--full` — voegt verificatie-stap toe na executie (kwaliteitscheck)

**Relatie:** Quick-taken worden niet in ROADMAP.md of fase-planning opgenomen. Ze zijn zichtbaar via `list-todos` en worden opgeslagen in `.planning/quick/`.

---

### Categorie 6: Roadmap Beheer

---

#### /gsd:add-phase

**Wanneer:** Als je nieuw gepland werk wilt toevoegen aan het einde van de roadmap.
**Waarom:** Breidt de roadmap uit zonder bestaande fasen te verstoren.
**Wat het doet:** Voegt een nieuwe fase-sectie toe aan ROADMAP.md met automatische nummering; maakt fase-directory aan.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:add-phase "Performance optimalisatie"
/gsd:add-phase "Mobile responsiveness"
```

##### Deep dive

Gebruikt `phase add` gsd-tools command intern:
```bash
node gsd-tools.cjs phase add "Performance optimalisatie"
```

Automatische nummering: als laatste fase 4 is, wordt nieuwe fase 5. Hernummering van bestaande fasen vindt niet plaats.

---

#### /gsd:insert-phase

**Wanneer:** Als je mid-project werk ontdekt dat blokkerend is en direct na een specifieke fase moet komen.
**Waarom:** Voegt een fase in zonder de rest van de roadmap te hernummeren — gebruikt decimale nummering (bijv. 3.1).
**Wat het doet:** Voegt fase `N.1` in na fase `N` in ROADMAP.md; bestaande fasen (N+1, N+2, ...) houden hun nummers.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:insert-phase 3 "API abstractielaag"
/gsd:insert-phase 2 "Security hardening"
```

##### Deep dive

Gebruikt `phase insert` gsd-tools command:
```bash
node gsd-tools.cjs phase insert 3 "API abstractielaag"
```

**Decimale nummering:** Fase 3.1 wordt ingevoegd. Als 3.1 al bestaat, wordt 3.2 gebruikt. Zie ../01-architectuur/phase-numbering.md voor het `comparePhaseNum()` algoritme.

**Tip:** Gebruik `insert-phase` (tussenvoegen) in plaats van `add-phase` (achteraan) als het werk blokkerend is voor een bestaande fase.

---

#### /gsd:remove-phase

**Wanneer:** Als gepland werk toch niet nodig blijkt te zijn, en de fase nog niet gestart is.
**Waarom:** Ruimt de roadmap op; hernummert fasen zodat er geen gaten ontstaan.
**Wat het doet:** Verwijdert de fase uit ROADMAP.md en hernummert alle volgende fasen.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:remove-phase 4
/gsd:remove-phase 3.1
```

##### Deep dive

Gebruikt `phase remove` gsd-tools command:
```bash
node gsd-tools.cjs phase remove 4
## of: node gsd-tools.cjs phase remove 4 --force  (als fase-directory bestaat)
```

**Beveiliging:** Als de fase-directory al bestanden bevat, vereist het `--force` flag. Bedoeld als bescherming tegen per ongeluk verwijderen van werk in uitvoering.

---

#### /gsd:plan-milestone-gaps

**Wanneer:** Na `audit-milestone` als er gaps gevonden zijn die nieuwe fasen vereisen.
**Waarom:** Converteert audit-bevindingen direct naar uitvoerbare fasen in de roadmap.
**Wat het doet:** Leest het audit-rapport, identificeert gaps, maakt nieuwe fase-entries aan in ROADMAP.md.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:plan-milestone-gaps
```

##### Deep dive

Leest het meest recente audit-rapport (gegenereerd door `audit-milestone`). Per gap:
1. Analyseert scope en impact
2. Maakt een nieuwe fase aan via `phase add` of `phase insert`
3. Schrijft een beknopte fase-omschrijving met doelen

Typische use case: `audit-milestone` → `plan-milestone-gaps` → `plan-phase N` → `execute-phase N` → opnieuw `audit-milestone`.

---

### Categorie 7: Milestone Afsluiting

---

#### /gsd:audit-milestone

**Wanneer:** Als je denkt dat alle fasen klaar zijn en je wilt controleren of alles echt gedekt is.
**Waarom:** Cross-checkt alle requirements uit REQUIREMENTS.md tegen de uitgevoerde fasen; vindt gaps.
**Wat het doet:** Spawnt een audit-agent die systematisch alle requirements doorloopt, controleert of ze gebouwd en geverifieerd zijn, en een rapport schrijft met gaps.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:audit-milestone
```

##### Deep dive

Gebruikt `init milestone-op` voor context loading.

**Init JSON velden (init.cjs:536-563):**

```javascript
// init.cjs:536-563 -- context bundler voor milestone-operaties
{
  // Milestone info
  milestone_version: milestone.version,
  milestone_name: milestone.name,

  // Fase-completeness
  phase_count: phaseCount,            // <- totaal aantal fasen op disk
  completed_phases: completedPhases,  // <- fasen met minstens één SUMMARY.md
  all_phases_complete: phaseCount === completedPhases, // <- true: klaar voor audit

  // Archiefgeschiedenis
  archived_milestones: archivedMilestones, // <- vorige milestones in .planning/archive/
}
```

**Controles:** requirements vs SUMMARY.md bestanden vs VERIFICATION.md. Output: audit-rapport met ✓ (gedekt) / ✗ (gap) / ⚠ (gedeeltelijk) per requirement.

---

#### /gsd:complete-milestone

**Wanneer:** Nadat `audit-milestone` groen is en alle requirements gedekt zijn.
**Waarom:** Formeel afsluiten: archiveren, git-tag aanmaken, retrospective schrijven.
**Wat het doet:** Archiveert `.planning/` naar `.planning/archive/vN.M/`, maakt git-tag, schrijft MILESTONES.md, reset STATE.md voor nieuwe milestone.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:complete-milestone
```

##### Deep dive

Gebruikt `init milestone-op` voor context loading.

**Stappen:**
1. `milestone complete <version>` gsd-tools command
2. Verplaatst huidige fasen naar `.planning/archive/vN.M/`
3. Maakt git-tag `vN.M`
4. Schrijft retrospective in MILESTONES.md
5. Reset STATE.md voor nieuwe milestone

**Beveiliging:** Als `all_phases_complete` = false (fasen zonder SUMMARY.md), vraagt bevestiging vóór afsluiting.

---

### Categorie 8: Sessie Management

---

#### /gsd:progress

**Wanneer:** Altijd; dit is je startpunt voor elke werksessie.
**Waarom:** Toont exact waar je staat: huidige fase, volgende stap, voortgangsbalk, openstaande items.
**Wat het doet:** Analyseert .planning/ structuur op disk, berekent voortgang, en geeft een concrete aanbeveling voor de volgende actie.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:progress
/gsd:progress --json
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init progress
```

**Init JSON velden (init.cjs:659-693):**

```javascript
// init.cjs:659-693 -- context bundler voor progress
{
  // Models (voor eventuele aanbevelingen)
  executor_model: resolveModelInternal(cwd, 'gsd-executor'),
  planner_model: resolveModelInternal(cwd, 'gsd-planner'),

  // Milestone context
  milestone_version: milestone.version,
  milestone_name: milestone.name,

  // Fase-overzicht: ALLE fasen met status berekend vanuit disk
  phases: phases,                    // <- array van fase-objecten
  phase_count: phases.length,
  completed_count: completedCount,   // <- fasen met alle SUMMARY.md bestanden
  in_progress_count: inProgressCount, // <- fasen met gedeeltelijke SUMMARY.md

  // Huidige staat
  current_phase: currentPhase,       // <- eerste incomplete fase met plans
  next_phase: nextPhase,             // <- eerste fase zonder plans (pending)
  paused_at: pausedAt,               // <- STATE.md "Paused At" waarde
  has_work_in_progress: !!currentPhase,
}
```

**Fase-status berekening:**
```javascript
// status op basis van PLAN vs SUMMARY count op disk
const status = summaries.length >= plans.length && plans.length > 0 ? 'complete' :
               plans.length > 0 ? 'in_progress' :
               hasResearch ? 'researched' : 'pending';
```

**Aanbeveling logic:** Als `current_phase` bestaat → suggereer `execute-phase`. Als `next_phase` bestaat → suggereer `plan-phase`. Als alles compleet → suggereer `audit-milestone`.

---

#### /gsd:resume-work

**Wanneer:** Na een pauze of na het starten van een nieuwe chat: om werk te hervatten met volledige context.
**Waarom:** Laadt alle relevante context (STATE.md, lopende fase, open items) om snel te kunnen doorgaan.
**Wat het doet:** Controleert of er een onderbroken agent is, laadt PROJECT.md + STATE.md + ROADMAP.md, suggereert concrete volgende stap.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:resume-work
```

##### Deep dive: init compound command

```bash
node gsd-tools.cjs init resume
```

**Init JSON velden (init.cjs:312-333):**

```javascript
// init.cjs:312-333 -- context bundler voor resume
{
  // Alle kritieke planning-bestanden
  state_exists: pathExistsInternal(cwd, '.planning/STATE.md'),
  roadmap_exists: pathExistsInternal(cwd, '.planning/ROADMAP.md'),
  project_exists: pathExistsInternal(cwd, '.planning/PROJECT.md'),

  // Onderbroken agent detectie
  has_interrupted_agent: !!interruptedAgentId,    // <- true als current-agent-id.txt bestaat
  interrupted_agent_id: interruptedAgentId,        // <- agent ID om te hervatten
}
```

**Edge case:** Als `has_interrupted_agent` = true, biedt de workflow aan de onderbroken agent te hervatten. Dit is relevant als een execute-phase agent halverwege werd afgebroken.

**Verschil met `progress`:** `resume-work` laadt meer context (PROJECT.md inhoud, alle STATE.md secties) en is bedoeld als uitgebreide oriëntatie na een langere pauze. `progress` is sneller en geeft alleen de voortgangsstatus.

---

#### /gsd:pause-work

**Wanneer:** Als je stopt met werken en context wilt bewaren voor de volgende sessie.
**Waarom:** Slaat de huidige werkstatus op zodat `resume-work` precies weet waar te hervatten.
**Wat het doet:** Schrijft een "Paused At" entry in STATE.md met een beschrijving van de huidige staat.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:pause-work
/gsd:pause-work "halverwege execute-phase 3, plan 2 nog te doen"
```

##### Deep dive

Geen eigen init compound command. Lichtgewicht write naar STATE.md:
```bash
node gsd-tools.cjs state record-session --stopped-at "beschrijving"
```

Optioneel: schrijft een `resume-context.md` bestand in de huidige fase-directory met details over open items.

---

#### /gsd:debug

**Wanneer:** Voor hardnekkige bugs die je wilt onderzoeken over meerdere `/clear` heen.
**Waarom:** Een debug-sessie die overleeft na `/clear`: context wordt op disk bewaard, niet alleen in geheugen.
**Wat het doet:** Maakt een debug-sessie-bestand aan in `.planning/`, spawnt parallelle debug-agents, schrijft bevindingen persistent.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:debug "JWT tokens verlopen na 5 minuten ipv 24 uur"
/gsd:debug "intermittente race condition in de upload handler"
```

##### Deep dive

Maakt een debug-sessie bestand aan: `.planning/debug-{timestamp}.md`.

**Agent spawning:** Parallelle debug-agents (elk met frisse context):
- Agent 1: Reproductie van het probleem
- Agent 2: Code-analyse en hypothesen
- Agent 3: Environment en configuratie-check

De orchestrator aggregeert bevindingen en schrijft ze naar het debug-sessie-bestand. Na `/clear` kan de sessie hervat worden door het bestand te lezen.

---

### Categorie 9: Configuratie

---

#### /gsd:settings

**Wanneer:** Bij eerste inrichting van een project, of als je voorkeuren wilt wijzigen.
**Waarom:** Alle GSD-instellingen interactief beheren via een menugestuurde interface.
**Wat het doet:** Toont alle configuratie-opties met huidige waarden; laat je ze interactief aanpassen; schrijft naar `.planning/config.json`.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:settings
```

##### Deep dive

Leest `.planning/config.json` via `config-get`. Toont een menu van alle beschikbare instellingen:

| Instelling | Opties | Effect |
|-----------|--------|--------|
| `mode` | `yolo` / `interactive` | Auto-approve of bevestiging bij checkpoints |
| `parallelization` | `true` / `false` | Parallelle of sequentiële fase-executie |
| `model_profile` | `quality` / `balanced` / `budget` | Modelkeuze per agent-type |
| `workflow.research` | `true` / `false` | Automatisch research voor elke fase |
| `workflow.plan_check` | `true` / `false` | Plannen verifiëren door plan-checker |
| `workflow.verifier` | `true` / `false` | Na executie automatisch verifiëren |
| `commit_docs` | `true` / `false` | Planning-docs naar git committen |

Schrijft wijzigingen via:
```bash
node gsd-tools.cjs config-set mode yolo
node gsd-tools.cjs config-set model_profile balanced
```

---

#### /gsd:set-profile

**Wanneer:** Als je snel van modelprofiel wilt wisselen: meer kwaliteit of meer snelheid/kosten-efficiëntie.
**Waarom:** Één commando wijzigt alle model-keuzes tegelijk op basis van een voorgedefinieerd profiel.
**Wat het doet:** Schrijft `model_profile` naar `.planning/config.json`; geldt onmiddellijk voor alle volgende commando's.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:set-profile quality
/gsd:set-profile balanced
/gsd:set-profile budget
```

##### Deep dive

Eenvoudig wrapper-commando:
```bash
node gsd-tools.cjs config-set model_profile quality
```

**Drie profielen en hun model-keuzes:**

| Agent | `quality` | `balanced` | `budget` |
|-------|-----------|-----------|---------|
| `gsd-planner` | `inherit` (opus) | `inherit` (opus) | `sonnet` |
| `gsd-executor` | `sonnet` | `sonnet` | `sonnet` |
| `gsd-verifier` | `sonnet` | `sonnet` | `sonnet` |
| `gsd-phase-researcher` | `sonnet` | `sonnet` | `sonnet` |
| `gsd-roadmapper` | `inherit` (opus) | `inherit` (opus) | `sonnet` |

**`inherit` vs `opus`:** GSD gebruikt altijd `inherit` intern — nooit de string `"opus"`. Dit erft de door de gebruiker geconfigureerde Claude-versie. Zie ../01-architectuur/gsd-tools-anatomie.md voor het `resolveModelInternal()` mechanisme.

---

#### /gsd:health

**Wanneer:** Als GSD-commando's onverwacht falen, of als je vermoedt dat de `.planning/` structuur beschadigd is.
**Waarom:** Detecteert en repareert automatisch structuurproblemen zonder handmatig ingrijpen.
**Wat het doet:** Controleert of alle verplichte bestanden en directories aanwezig zijn; met `--repair` worden problemen automatisch gefixd.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:health
/gsd:health --repair
```

##### Deep dive

Gebruikt `validate health` gsd-tools command:
```bash
node gsd-tools.cjs validate health
node gsd-tools.cjs validate health --repair
```

**Controles:**
- `.planning/` directory aanwezig
- `STATE.md`, `ROADMAP.md`, `PROJECT.md`, `config.json` aanwezig
- YAML frontmatter van STATE.md is valide
- Fase-directories matchen ROADMAP.md nummering
- Consistentie tussen `state advance-plan` tellers en SUMMARY.md count op disk

**`--repair` acties:**
- Ontbrekende bestanden aanmaken met minimale structuur
- STATE.md frontmatter herstellen
- Fase-directory namen normaliseren

---

### Aanvullende Commando's

De volgende commando's zijn beschikbaar maar minder frequent gebruikt:

---

#### /gsd:help

**Wanneer:** Als je een snelle overzicht wilt van alle commando's direct in Claude Code.
**Waarom:** Laadt de GSD-HANDLEIDING.md inline — geen browser of externe documentatie nodig.
**Wat het doet:** Toont de GSD-HANDLEIDING.md met alle commando-beschrijvingen en use cases.
**Voorbeeld:**
```
/gsd:help
```

---

#### /gsd:update

**Wanneer:** Om GSD zelf bij te werken naar een nieuwere versie.
**Waarom:** Houdt het GSD-framework actueel met de laatste workflows en gsd-tools.
**Wat het doet:** Controleert voor updates in de GSD-installatie (`~/.claude/get-shit-done/`).
**Voorbeeld:**
```
/gsd:update
```

---

#### /gsd:cleanup

**Wanneer:** Als tijdelijke bestanden, afgebroken sessies of overbodige debug-logs opruiming nodig hebben.
**Waarom:** Houdt de `.planning/` directory overzichtelijk.
**Wat het doet:** Verwijdert tijdelijke bestanden, verouderde cache-bestanden, en opruimen van afgebroken agent-sessies.
**Voorbeeld:**
```
/gsd:cleanup
```

---

#### /gsd:transition

**Wanneer:** Bij het migreren van een bestaand GSD-project naar een nieuwere GSD-versie.
**Waarom:** Verwerkt breaking changes in de .planning/ structuur zonder handmatige migratie.
**Wat het doet:** Voert migratiescripts uit die de .planning/ structuur aanpassen aan de nieuwe versie.
**Voorbeeld:**
```
/gsd:transition
```

---

#### /gsd:discovery-phase

**Wanneer:** Voor een gestructureerde discovery-fase bij grote of complexe projecten.
**Waarom:** Dieper dan `research-phase`: voert ook stakeholder-interviews, requirements-extractie, en architectuuroefeningen uit.
**Wat het doet:** Spawnt meerdere gespecialiseerde research-agents voor een grondige analyse voor de planning begint.
**Voorbeeld:**
```
/gsd:discovery-phase 1
```

---

#### /gsd:verify-phase

**Wanneer:** Als je een specifieke fase wilt verifiëren na uitvoering (alternatief voor verify-work).
**Waarom:** Fase-brede verificatie via VERIFICATION.md criteria (technisch) versus UAT (user-facing).
**Wat het doet:** Voert de verificatiecriteria uit die in VERIFICATION.md zijn vastgelegd.
**Voorbeeld:**
```
/gsd:verify-phase 2
```

---

#### /gsd:check-todos / /gsd:add-todo

**Wanneer:** Om openstaande technische schuld, ideeën, of deferred items te beheren.
**Waarom:** Houdt losse eindjes bij die niet in de fase-planning passen maar ook niet vergeten mogen worden.
**Wat het doet:** `add-todo` voegt een todo toe aan `.planning/todos/pending/`. `check-todos` toont alle openstaande todos.
**Voorbeeld:**
```
/gsd:check-todos
/gsd:add-todo "Upgrade TypeScript naar v5.4 na fase 3"
```

---

### Cross-referenties

Voor het begrijpen van de interne mechanismen achter deze commando's:

- **Init compound commands in detail:** ../01-architectuur/command-flow.md — stap 3 beschrijft het init-mechanisme volledig
- **Hoe models worden gekozen:** ../01-architectuur/gsd-tools-anatomie.md — `resolveModelInternal()` en MODEL_PROFILES
- **@file: protocol bij grote JSON:** ../01-architectuur/command-flow.md — stap 3b beschrijft het fallback-mechanisme
- **STATE.md bijhouden:** De meeste commando's roepen na afloop `state advance-plan` en `roadmap update-plan-progress` aan — zie gsd-tools-anatomie voor de State CRUD commands



---

# Deel 3: Geavanceerde Patronen

---

## Model Selectie Optimalisatie


**PAT-01** | Optimalisatie | Gerelateerd: Model Selectie, Token Management

---

### Scenario: wanneer het standaardprofiel niet volstaat

Je draait een nieuw project op `balanced` — het standaardprofiel. De planning loopt goed: `gsd-planner` krijgt opus en levert scherpe task breakdowns. Maar dan begin je aan een architectuurfase met veel onzekerheid: microservices vs monolith, drie integratie-opties, onduidelijke requirements. De executor draait op sonnet en maakt keuzes die je later moet terugdraaien. De research-agents missen nuance in hun analyse.

Het omgekeerde komt ook voor. Je hebt een project met 15 fasen waarvan 12 bulk schrijfwerk zijn. Je draait alles op `quality` omdat fase 1 en 2 kritiek waren. Na fase 8 is je quota op en heb je 70% van het budget besteed aan opus-aanroepen voor agents die prima op sonnet of zelfs haiku hadden gedraaid.

De vraag is niet welk profiel het "beste" is — die vraag heeft geen antwoord. De vraag is: welk profiel past bij welke fase, en wanneer wijk je af met een gerichte override in plaats van een volledige profielswitch?

---

### De volledige MODEL_PROFILES matrix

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

#### Opvallende keuzes in de matrix

Drie agents wijken af van het verwachte patroon. Die afwijkingen zijn bewuste ontwerpbeslissingen:

**gsd-planner krijgt opus in balanced.** De planner is de enige agent die architectuurbeslissingen neemt: task breakdown, volgorde, afhankelijkheden, scope-afbakening. Een verkeerde planning kost meer dan een dure planner-aanroep. Daarom krijgt de planner zelfs in het standaardprofiel het zwaarste model.

**gsd-codebase-mapper krijgt haiku in balanced.** De codebase-mapper leest bestanden en structureert informatie. Dat is puur mechanisch werk: directory trees opbouwen, imports traceren, functie-signatures inventariseren. Daar is geen redeneerdiepte voor nodig. Haiku is snel, goedkoop, en levert dezelfde output als sonnet voor dit type taak.

**gsd-research-synthesizer krijgt nooit opus.** Zelfs in `quality` krijgt de synthesizer sonnet. De synthesizer combineert research-output tot een samenhangend document door expliciete instructies te volgen. Het maakt geen strategische keuzes en hoeft geen ambiguiteit op te lossen. Sonnet volstaat.

---

### Beslisregels per fasetype

De kern van model-selectie-optimalisatie is niet de matrix zelf (die staat vast in de code), maar het kiezen van het juiste profiel per situatie. Hieronder de vier scenario's met concrete richtlijnen.

| Situatie | Profiel | Waarom | Key agents die het verschil maken |
|----------|---------|--------|-----------------------------------|
| Research/architectuurfase met veel onzekerheid | `quality` | Opus voor executor en researchers vangt ambiguiteit op die sonnet mist | gsd-executor (opus ipv sonnet), gsd-phase-researcher (opus ipv sonnet) |
| Standaard executie — duidelijke plannen, bekende patronen | `balanced` | Opus alleen waar het telt (planner), sonnet voor de rest is voldoende | gsd-planner (opus), rest sonnet — optimale prijs/kwaliteit |
| Bulk schrijf- of codeerwerk — veel fasen, repetitief | `budget` | Haiku voor research en verificatie, sonnet voor schrijfwerk | gsd-phase-researcher (haiku ipv sonnet), gsd-verifier (haiku ipv sonnet) |
| Een specifieke agent upgraden zonder profielswitch | `model_overrides` | Chirurgische aanpassing: alleen de agent die het nodig heeft | Afhankelijk van situatie — zie override mechanisme hieronder |

#### Concreet beslispad

Stel jezelf drie vragen:

1. **Is er architecturele onzekerheid in deze fase?** Meerdere mogelijke aanpakken, onduidelijke requirements, complexe afhankelijkheden? Ja → overweeg `quality`.

2. **Is dit fase 1-2 of fase 8-15?** Vroege fasen leggen het fundament. Latere fasen voeren uit wat al besloten is. Vroeg → `quality` of `balanced`. Laat → `balanced` of `budget`.

3. **Is er een specifieke agent die beter moet presteren?** Executor die een complexe refactoring doet terwijl de rest standaardwerk is? Gebruik een override, geen profielswitch.

---

### Override mechanisme

Het override mechanisme is volledig gedocumenteerd in Model Selectie. Hier focussen we op de vraag: wanneer gebruik je een override in plaats van een profielswitch?

#### Profielswitch vs override

Een **profielswitch** (`model_profile`) wijzigt het model voor alle 12 agents tegelijk. Dat is de juiste keuze als het karakter van de hele fase verandert: van exploratief naar executie, van kritiek naar bulk.

Een **override** (`model_overrides`) wijzigt het model voor een specifieke agent. Dat is de juiste keuze als een enkele agent zwaarder werk krijgt dan de rest. Voorbeelden:

- De executor moet een complexe refactoring uitvoeren terwijl de rest standaardwerk doet → override executor naar opus
- De debugger moet een diepliggend probleem oplossen terwijl de fase verder soepel loopt → override debugger naar opus
- De verifier moet een fase met kritieke business logic controleren → override verifier naar sonnet (als je op budget draait)

#### Hoe resolveModelInternal() dit afhandelt

De twee-traps lookup werkt als volgt: override heeft altijd voorrang op het profiel. Als `model_overrides` een waarde bevat voor de agent, wordt het profiel genegeerd. De volledige code staat in Model Selectie.

```javascript
// core.cjs — vereenvoudigd:
const override = config.model_overrides?.[agentType]; // ← Trap 1: override?
if (override) return override === 'opus' ? 'inherit' : override;

const profile = config.model_profile || 'balanced';    // ← Trap 2: profiel
const resolved = agentModels[profile];
return resolved === 'opus' ? 'inherit' : resolved;     // ← opus → 'inherit' voor org-compatibiliteit
```

Merk op: `opus` wordt altijd omgezet naar `inherit`. Dit zorgt ervoor dat de agent het opus-model gebruikt dat in de gebruikerssessie is geconfigureerd, niet een hardcoded versie die mogelijk geblokkeerd is door de organisatie. Zie Model Selectie — Het 'inherit' mysterie voor de volledige uitleg.

---

### Kopieerbare templates

#### Profielswitch voor architectuurfase

```json
// config.json: quality voor kritieke architectuurbesluiten
{
  "model_profile": "quality"
}
```

Gebruik dit aan het begin van een fase met veel onzekerheid. Schakel terug naar `balanced` zodra de architectuur staat.

#### Gerichte override: executor op opus, rest balanced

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

#### Override via CLI

```bash
## Eenmalige override instellen
/gsd:config-set model_overrides.gsd-executor opus

## Override verwijderen na de fase
/gsd:config-set model_overrides.gsd-executor ""
```

Vergeet niet de override te verwijderen na de fase. Anders draait de executor op opus voor alle volgende fasen.

---

### Strategische combinaties

De drie mechanismen (profiel, override, profielswitch per fase) kunnen gecombineerd worden voor maximale controle:

**Fase 1-2 (architectuur):** `quality` profiel. Alle agents op maximale kwaliteit.

**Fase 3-N (executie):** `balanced` profiel. Opus alleen voor de planner.

**Specifieke zware fase halverwege:** `balanced` profiel + executor override naar opus. Na de fase: override verwijderen.

**Bulk afrondingsfasen:** `budget` profiel. Haiku voor research en verificatie, sonnet voor schrijfwerk.

Dit patroon bespaart significant op opus-gebruik zonder dat je architectuurkwaliteit verliest in de fasen waar het telt. Zie Token Management voor de kwantificeerbare kostenberekening van deze strategie.

---

### De matrix lezen: profielfilosofie

De drie profielen zijn niet willekeurig samengesteld. Elk profiel weerspiegelt een bewuste afweging tussen redeneerdiepte en kosten.

**quality** maximaliseert redeneerdiepte. Zeven van de twaalf agents krijgen opus. De twee uitzonderingen (research-synthesizer en codebase-mapper op sonnet) zijn agents die geen strategische keuzes maken. Quality is ontworpen voor fasen waar fouten in de planning of executie kostbare herstelcycli veroorzaken.

**balanced** concentreert opus op het enige punt waar het meetbaar verschil maakt: de planner. Alle andere agents draaien op sonnet, behalve de codebase-mapper (haiku). Dit profiel gaat uit van de aanname dat executie-agents expliciete plannen volgen en daarvoor geen opus-niveau redeneerdiepte nodig hebben. Voor de meeste fasen klopt die aanname.

**budget** elimineert opus volledig en introduceert haiku voor alle agents waarvan het taakprofiel mechanisch is: researchers, synthesizer, mapper, checkers, auditor. De executieve kern (planner, executor, roadmapper, debugger) blijft op sonnet. Dit profiel is ontworpen voor hoog-volume werk waar de marginale kwaliteitsverbetering van sonnet boven haiku voor ondersteunende agents de meerkosten niet rechtvaardigt.

---

### Veelgemaakte fouten

**Alles op quality laten staan.** Quality is ontworpen voor fasen met onzekerheid. Voor standaard executie is het geldverspilling — de executor volgt een expliciet plan en presteert niet merkbaar beter op opus dan op sonnet.

**Budget voor een eerste fase.** Budget geeft de planner sonnet in plaats van opus. Als de planning niet klopt, kosten de herstelcycli meer dan het verschil in model-aanroepen.

**Override vergeten te verwijderen.** Een executor-override naar opus blijft staan tot je hem expliciet verwijdert. Na drie fasen heb je ongemerkt opus-kosten gemaakt waar sonnet volstond.

**Profielswitch midden in een fase.** Een profielswitch geldt voor de volgende agent-spawn. Als er al agents draaien, verandert er niets voor die sessie. Wissel profiel tussen fasen, niet tijdens.

---

### Zie ook

- Model Selectie — basisarchitectuur: matrix, resolveModelInternal(), inherit mechanisme, override via CLI
- Token Management — kwantificeerbare kostenberekening per profiel, haiku-geschiktheidstabel, optimalisatiestrategieen
- Model Profiel Optimaliseren — stap-voor-stap recept voor profielwisseling



---


## Token Management


**PAT-06** | Optimalisatie | Gerelateerd: Model Selectie Optimalisatie, Model Profiel Recept

---

### Scenario: quota op halverwege het project

Je project heeft 15 fasen. De eerste twee waren kritiek — architectuurbeslissingen, onzekere requirements — dus je draaide op `quality`. Fase 3 tot 7 waren standaard executie, maar je vergat het profiel terug te schakelen. Nu is het fase 8, je quota zit op 80%, en je hebt nog 7 fasen te gaan.

Terugkijkend: fase 3 tot 7 hadden prima op `balanced` gekund. De executor voerde expliciete plannen uit. De researchers verzamelden bekende informatie. De verifier controleerde tegen duidelijke criteria. Allemaal taken waar sonnet net zo goed presteert als opus, maar tegen een fractie van de kosten.

De les: niet elke fase verdient hetzelfde model-budget. Token management gaat over bewust kiezen waar je je dure tokens aan besteedt, en waar goedkopere modellen hetzelfde resultaat leveren. Niet "zo goedkoop mogelijk" maar "zo duur als nodig, zo goedkoop als verantwoord".

---

### Haiku-geschiktheidstabel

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

#### Kernonderscheid

De tabel komt neer op twee regels:

1. **Agents die beslissingen nemen** (planner, roadmapper, executor, debugger, verifier) moeten minimaal sonnet draaien. De planner heeft opus nodig.
2. **Agents die instructies volgen** (researchers, synthesizer, mapper, checkers, auditor) kunnen in budget-scenario's op haiku zonder merkbaar kwaliteitsverlies.

---

### Kwantificeerbare kostenrichtlijnen

#### Relatieve kostenverhouding

Op basis van de publieke Anthropic API-pricing (maart 2026) gelden deze benaderde verhoudingen:

| Model | Relatieve kost (input) | Relatieve kost (output) |
|-------|----------------------|------------------------|
| opus | **15x** | **15x** |
| sonnet | **5x** | **5x** |
| haiku | **1x** (basis) | **1x** (basis) |

Haiku is de basislijn. Sonnet kost ongeveer 5x zoveel per token. Opus kost ongeveer 15x zoveel. Deze verhoudingen zijn benaderingen — exacte prijzen veranderen, de orde van grootte niet.

#### Rekenvoorbeeld: 10-fase project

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

#### Vergelijking

| Profiel | Relatieve kosten | % van quality | Opus-aandeel |
|---------|-----------------|--------------|-------------|
| quality | 1200 | 100% | 70% |
| balanced | 560 | 47% | 10% |
| budget | 300 | 25% | 0% |

**Conclusie:** `balanced` kost minder dan de helft van `quality` en levert voor de meeste projecten vergelijkbaar resultaat. Het enige verschil zit in de executor en researchers — en die presteren op sonnet goed genoeg voor standaard executie. Quality is gereserveerd voor fasen waar de executor of researchers echte ambiguiteit moeten oplossen.

Budget bespaart nog eens de helft ten opzichte van balanced, maar ten koste van verificatiekwaliteit (verifier en checkers op haiku). Gebruik dit alleen voor fasen met laag risico en repetitief werk.

---

### Drie optimalisatiestrategieen

#### Strategie 1: Profielwisseling per fase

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

#### Strategie 2: Gerichte override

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

#### Strategie 3: Mixed — de goedkoopste goede configuratie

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

### Wanneer NIET besparen

Er zijn drie situaties waarin budget of haiku tot meetbaar kwaliteitsverlies leidt. In deze gevallen is de besparing niet de moeite waard.

#### Planning op haiku of sonnet (als opus beschikbaar is)

De planner op sonnet (budget profiel) levert merkbaar slechtere task breakdowns bij complexe projecten. Taken worden te grof opgedeeld, afhankelijkheden worden gemist, scope-afbakening is vager. Het resultaat: meer gap-closure cycli, meer herwerk, uiteindelijk hogere totale kosten.

**Vuistregel:** Als het project meer dan 5 fasen heeft of architecturele complexiteit bevat, draai de planner op opus.

#### Debugging op haiku

De debugger op haiku mist root causes. Haiku ziet het symptoom en stelt een oppervlakkige fix voor. De onderliggende oorzaak blijft bestaan en manifesteert zich later opnieuw. Sonnet is het minimum voor effectieve debugging.

**Vuistregel:** Debug-sessies altijd minimaal op sonnet. Bij hardnekkige bugs: override debugger naar opus.

#### Verificatie met goal-backward redeneren op haiku

De verifier op haiku controleert oppervlakkig: "staat de output er? ja." Goal-backward redeneren — terugwerken vanuit het oorspronkelijke doel om te beoordelen of de output dat doel werkelijk bereikt — vereist minimaal sonnet. Op haiku worden subtiele gaps gemist die later als storingen terugkomen.

**Vuistregel:** Verifier minimaal op sonnet voor fasen met complexe success criteria. Haiku alleen voor fasen met triviale verificatie (bestand bestaat, test slaagt).

---

### Kopieerbaar template: mixed strategie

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

### Praktische workflow

1. **Start het project op balanced.** Dit is de standaard en voor de meeste projecten de juiste keuze.
2. **Na fase 1-2:** beoordeel of de resterende fasen standaard executie zijn. Zo ja: blijf op balanced of schakel naar mixed strategie.
3. **Per fase:** vraag jezelf af of er een agent is die beter moet presteren. Zo ja: override. Zo nee: profiel volstaat.
4. **Na elke profielswitch of override:** verifieer met `/gsd:config-show` dat de configuratie klopt.
5. **Na een complexe fase:** verwijder overrides die niet meer nodig zijn.

---

### Zie ook

- Model Selectie Optimalisatie — volledige 12x3 matrix, beslisregels per fasetype, override vs profielswitch
- Model Selectie — basisarchitectuur: resolveModelInternal(), inherit mechanisme, twee-traps lookup
- Model Profiel Optimaliseren — stap-voor-stap recept voor profielwisseling via CLI



---


## Waves Systeem


`PAT-02 | Executie | Gerelateerd:` Auto-Advance Chains, Command Flow

---

### Scenario

Je fase heeft vijf plannen. Plan 1 en 2 zijn onafhankelijk — ze raken verschillende bestanden en hebben elkaars output niet nodig. Plan 3 en 4 bouwen voort op plan 1, en plan 5 bouwt voort op plan 3 en 4. Als je alles sequentieel draait, wacht plan 2 nodeloos op plan 1, en plan 5 wacht op plannen die al lang klaar hadden kunnen zijn.

Waves lossen dit op door plannen te groeperen in uitvoeringsgolven. Wave 1 bevat de onafhankelijke plannen die parallel kunnen draaien. Wave 2 bevat plannen die afhankelijk zijn van wave 1-resultaten. Wave 3 bevat plannen die afhankelijk zijn van wave 2. Binnen elke wave worden plannen parallel uitgevoerd (als parallelisatie aanstaat) of sequentieel (als dat uit staat). Tussen waves is er altijd een synchronisatiepunt: wave 2 start pas als alle plannen in wave 1 klaar zijn.

Het resultaat: je fase draait in drie golven in plaats van vijf stappen. De totale doorlooptijd wordt bepaald door de langste keten van afhankelijkheden, niet door het totaal aantal plannen.

---

### Hoe Wave Discovery Werkt

GSD ontdekt de wave-indeling via het `phase-plan-index` commando. Dit is het enige integratiepunt dat je hoeft te kennen — de interne implementatie in `phase.cjs` is niet relevant voor gebruik.

```bash
PLAN_INDEX=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" phase-plan-index "${PHASE_NUMBER}")
## ← Geeft JSON terug met alle plannen, gegroepeerd per wave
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

### Wave-Indeling Logica

De regels die bepalen in welke wave een plan terechtkomt:

1. **Wave 1** bevat alle plannen zonder `depends_on` — de onafhankelijke roots van je dependency-graaf.

2. **Wave N+1** bevat plannen die afhangen van resultaten uit wave N. Als plan 03-03 `depends_on: ["03-01"]` heeft en plan 03-01 in wave 1 zit, dan zit 03-03 in wave 2.

3. **Binnen een wave** worden plannen parallel uitgevoerd als `parallelization: true` in config.json staat (de default). Bij `parallelization: false` worden ze sequentieel uitgevoerd, in de volgorde van hun plan-nummer.

4. **Checkpoint-plannen** (`autonomous: false`) pauzeren de wave voor menselijke verificatie. De executor-agent stopt, presenteert de checkpoint aan de gebruiker, en wacht op een antwoord voordat de volgende wave start.

---

### Parallel vs Sequentieel: Wanneer-Keuze Criteria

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

### Concreet Voorbeeld: Goede vs Foute Wave-Indeling

#### FOUT: Alles in Wave 1

```yaml
## Plan 01: schema.prisma aanmaken           wave: 1, depends_on: []
## Plan 02: API endpoints schrijven          wave: 1, depends_on: []   # BUG!
## Plan 03: Frontend componenten bouwen      wave: 1, depends_on: []   # BUG!
```

**Gevolg:** Drie agents starten tegelijk. Plan 02 probeert API endpoints te schrijven die `schema.prisma` importeren — maar dat bestand wordt op hetzelfde moment nog geschreven door plan 01. Plan 02 faalt, of erger: het schrijft endpoints gebaseerd op een half-af schema. Plan 03 probeert frontend te bouwen die de API aanroept — maar de API bestaat nog niet. Cascadefalen.

#### GOED: Correcte Dependencies

```yaml
## Plan 01: schema.prisma                    wave: 1, depends_on: []
## Plan 02: API endpoints                    wave: 2, depends_on: ["01-01"]
## Plan 03: Frontend componenten             wave: 3, depends_on: ["01-02"]
```

**Gevolg:** Plan 01 draait eerst. Als het klaar is, start plan 02 met een volledig schema. Als plan 02 klaar is, start plan 03 met een werkende API. Elke stap bouwt op een stabiele basis.

#### NOG BETER: Parallelle Onafhankelijke Werk + Dependencies

```yaml
## Plan 01: schema.prisma                    wave: 1, depends_on: []
## Plan 02: Shared UI componenten            wave: 1, depends_on: []
## Plan 03: API endpoints                    wave: 2, depends_on: ["01-01"]
## Plan 04: Frontend pagina's                wave: 3, depends_on: ["01-02", "01-03"]
```

**Gevolg:** Plan 01 (schema) en plan 02 (UI componenten) draaien parallel in wave 1 — ze raken verschillende bestanden. Plan 03 (API) wacht op het schema. Plan 04 (frontend) wacht op zowel de API als de UI componenten. Maximale parallellisatie met correcte afhankelijkheden.

---

### PLAN.md Frontmatter Referentie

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

### Kopieerbaar Template: Een Fase met 3 Waves

Kopieer dit als startpunt voor je eigen fase-indeling en pas de bestanden en afhankelijkheden aan:

```yaml
## Plan 01 frontmatter — Wave 1 (onafhankelijk)
---
wave: 1
depends_on: []
autonomous: true
files_modified:
  - src/models/user.ts
  - src/models/product.ts
---

## Plan 02 frontmatter — Wave 1 (onafhankelijk, parallel met plan 01)
---
wave: 1
depends_on: []
autonomous: true
files_modified:
  - src/utils/validation.ts
  - src/utils/formatting.ts
---

## Plan 03 frontmatter — Wave 2 (afhankelijk van beide wave 1 plannen)
---
wave: 2
depends_on: ["01-01", "01-02"]
autonomous: true
files_modified:
  - src/app/dashboard.tsx
  - src/app/api/routes.ts
---

## Plan 04 frontmatter — Wave 2, checkpoint (menselijke verificatie)
---
wave: 2
depends_on: ["01-01"]
autonomous: false
files_modified:
  - deployment/staging.yml
---

## Plan 05 frontmatter — Wave 3 (afhankelijk van wave 2)
---
wave: 3
depends_on: ["01-03", "01-04"]
autonomous: true
files_modified:
  - src/app/integration-tests.ts
---
```

---

### Config: Parallelisatie Aan/Uit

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

### Execute-Phase: Wave Executie in de Praktijk

Zo rapporteert execute-phase de wave-uitvoering:

```
### Execution Plan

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

### Zie Ook

- Auto-Advance Chains — hoe waves automatisch doorschakelen naar de volgende fase
- Command Flow — waar wave execution past in de GSD command flow
- Config Systeem — `parallelization` en andere relevante config keys
- Hooks Systeem — `_auto_chain_active` vlag die wave-ketens stuurt



---


## Auto-Advance Chains


`PAT-07 | Executie | Gerelateerd:` Waves Systeem, Config Systeem

---

### Scenario

Je hebt een fase met drie plannen die je unattended wilt laten draaien. Normaal moet je na het plannen handmatig `execute-phase` starten, en na executie handmatig verificatie triggeren. Auto-advance schakelt deze stappen automatisch: plan-phase maakt plannen, lanceert execute-phase, die de waves uitvoert, verifieert, en rapporteert het resultaat. Eén commando, volledige fase.

Dit is vooral waardevol voor fases waar je vertrouwen hebt in de plannen en geen menselijke tussenkomst verwacht — bulk documentatie, mechanische refactoring, of fases die je eerder succesvol hebt doorlopen.

---

### De Drie Lagen

Auto-advance wordt getriggerd door drie onafhankelijke vlaggen. Als EEN van de drie `true` is, start de keten. Exact uit `plan-phase.md` stap 14 en `execute-phase.md`:

```bash
## Laag 1: Ephemere vlag (actieve keten)
AUTO_CHAIN=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" \
  config-get workflow._auto_chain_active 2>/dev/null || echo "false")
## ← Wordt gezet door een lopende auto-keten
## ← Wordt gewist bij handmatige start (zie vlaglogica hieronder)

## Laag 2: Persistente voorkeur (altijd auto)
AUTO_CFG=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" \
  config-get workflow.auto_advance 2>/dev/null || echo "false")
## ← Gebruikersinstelling in config.json
## ← Blijft staan totdat de gebruiker het uitschakelt

## Laag 3: Commando-vlag (dit commando)
## Aanwezig als --auto in $ARGUMENTS
## ← Eenmalig, geldt alleen voor deze aanroep
```

De trigger-logica: als `--auto` aanwezig is, OF `AUTO_CHAIN` is `"true"`, OF `AUTO_CFG` is `"true"` — dan lanceert plan-phase automatisch execute-phase na het plannen.

---

### Vlaglogica bij Handmatige Start

Een subtiel maar cruciaal detail: bij handmatige start (zonder `--auto`) wordt de ephemere vlag gewist. Dit voorkomt dat een eerder afgebroken auto-keten de volgende handmatige sessie onbedoeld in auto-mode zet.

```bash
## Sync chain flag met intent — wis ephemere vlag bij handmatige start
if [[ ! "$ARGUMENTS" =~ --auto ]]; then
  node "./.claude/get-shit-done/bin/gsd-tools.cjs" \
    config-set workflow._auto_chain_active false 2>/dev/null
fi
## ← Dit raakt NIET workflow.auto_advance (de persistente voorkeur)
## ← Alleen workflow._auto_chain_active (de ephemere keten-vlag)
```

Dit is een veiligheidsmechanisme. Scenario: je start een auto-keten, breekt die af met Ctrl+C, en begint later handmatig aan een andere taak. Zonder deze logica zou de oude `_auto_chain_active: true` nog in config.json staan en zou je handmatige sessie onverwacht gaan auto-advancen.

---

### Waarom Skill, Niet Task?

Wanneer plan-phase execute-phase lanceert in auto-mode, gebruikt het de **Skill-tool**, niet de Task-tool:

```
Skill(skill="gsd:execute-phase", args="${PHASE} --auto --no-transition")
```

De reden is architectureel: nested Task-sessies veroorzaken runtime-freezes door te diepe agent-nesting. Een Task spawnt een subagent die zelf weer Tasks kan spawnen — bij auto-advance zou dat plan-phase -> Task(execute-phase) -> Task(executor) -> Task(verifier) worden, vier lagen diep. Dat bevriest.

Skill houdt de keten plat. De execute-phase draait op hetzelfde niveau als plan-phase in plaats van een niveau dieper. De `--no-transition` vlag vertelt execute-phase om na verificatie terug te rapporteren in plaats van zelf een nieuwe keten te starten.

---

### Stopconditie

Auto-advance stopt bij:

- **`GAPS FOUND`** na verificatie — er zijn tekortkomingen die menselijke beoordeling vereisen
- **`checkpoint:human-action`** — een plan vereist een handmatige actie die niet geautomatiseerd kan worden (deploy, handmatige test, externe goedkeuring)
- **Milestone-grens bereikt** — het einde van de huidige milestone
- **Handmatige interventie** (Ctrl+C) — de gebruiker breekt de keten af

Bij gaps stopt de keten en presenteert de volgende stap: `/gsd:plan-phase {X} --gaps` voor gap-closure. Bij een human-action checkpoint pauzeert de keten en wacht op gebruikersinput.

---

### Kopieerbaar Template

Permanente auto-advance instelling:

```json
// config.json: altijd auto-advance
{
  "workflow": {
    "auto_advance": true
  }
}
```

Of eenmalig voor een specifieke fase:

```
/gsd:plan-phase 3 --auto
```

De eenmalige variant is veiliger voor fases waar je niet 100% zeker bent van de plannen. De permanente variant is handig voor projecten waar je het volledige GSD-orkest unattended wilt laten draaien.

---

### Zie Ook

- Waves Systeem — het executiemechanisme dat auto-advance orkestreert
- Config Systeem — `workflow.auto_advance` en `workflow._auto_chain_active` config keys
- Hooks Systeem — `_auto_chain_active` als event propagation vlag



---


## CLAUDE.md als Stuurinstrument


`PAT-03 | Kwaliteitscontrole | Gerelateerd:` Wetenschappelijk Onderzoek

---

### Scenario

Je wilt dat GSD-agents bepaald gedrag vertonen. Geen onzekere claims publiceren. Altijd TypeScript strict mode. Specifieke coding conventions volgen. Elke referentie verifieerbaar. Het probleem: je kunt niet bij elke agent over de schouder meekijken. Er draaien er soms vijf tegelijk.

CLAUDE.md is het mechanisme dat dit oplost. Het is een bestand in je projectroot dat door elke GSD executor-agent wordt gelezen voordat hij begint met werken. Regels die je daar neerzet, gelden automatisch voor elke agent in elke fase. Geen configuratie nodig, geen extra commando's — zolang het bestand bestaat, wordt het gelezen.

---

### Hoe CLAUDE.md doorwerkt

CLAUDE.md is geen conventie of best practice — het is een ingebouwd onderdeel van de GSD-executieketen. De execute-phase workflow specificeert expliciet dat elke executor-agent CLAUDE.md leest als onderdeel van zijn context. Uit de broncode van `execute-phase.md` (regel 132):

```
- ./CLAUDE.md (Project instructions, if exists — follow project-specific
  guidelines and coding conventions)
```

Dit staat in de `<files_to_read>` sectie die elke executor-agent bij start ontvangt. Het betekent:

- Elke agent die een plan uitvoert, leest CLAUDE.md
- De regels worden onderdeel van de agentcontext, net als het plan zelf
- Als CLAUDE.md niet bestaat, gaat de agent gewoon verder — het is optioneel maar krachtig

Het verschil met mondelinge instructies: CLAUDE.md werkt op schaal. Of er nu een agent draait of vijf parallel, allemaal lezen ze dezelfde regels.

---

### Patroon: regels als imperatieven

CLAUDE.md regels zijn instructies aan de agent, niet aan de gebruiker. Dit is een cruciaal onderscheid. Formuleer ze als directe opdrachten — de agent leest ze als instructies die hij moet opvolgen.

Effectief:

```markdown
STOP als een claim zonder verifieerbare bron verschijnt.
Markeer alle onzekere claims met [ONZEKER: bronverificatie vereist].
Gebruik ALTIJD TypeScript strict mode.
Test ELKE API-endpoint met minimaal een happy path en een error case.
```

Niet effectief:

```markdown
Het is een goed idee om bronnen te verifieren.
Overweeg TypeScript strict mode te gebruiken.
Je zou tests kunnen schrijven voor API-endpoints.
```

De eerste set is ondubbelzinnig: de agent weet exact wat hij moet doen en wanneer hij moet stoppen. De tweede set is vrijblijvend — de agent kan het negeren zonder een regel te overtreden.

---

### Drie praktische voorbeelden

#### 1. Wetenschappelijke kwaliteitsgate (bewezen in NSW-06)

Dit patroon is uitgebreid gedocumenteerd en bewezen in het wetenschappelijk onderzoek scenario. De drie harde gates dwingen data-integriteit, referentie-verificatie en conclusie-validatie af.

```markdown
### Wetenschappelijk werk
STOP als een claim geen verifieerbare bron heeft.
VERIFIEER elke referentie op bestaan en correcte attributie.
MARKEER onzekere claims met [ONZEKER].
GEBRUIK NOOIT trainingsdata als primaire bron voor wetenschappelijke feiten.
```

Dit is het sterkste voorbeeld van CLAUDE.md als stuurinstrument: de gates zijn automatisch actief voor elke agent die aan het paper werkt, zonder dat je er zelf aan hoeft te denken.

#### 2. Codeerkwaliteit

```markdown
### Code conventies
Gebruik ALTIJD explicit return types in TypeScript.
Geen `any` types — gebruik `unknown` als type onbekend is.
Elk nieuw bestand moet een bijbehorend testbestand krijgen.
Schrijf GEEN TODO comments in productie-code — maak een issue of fix het nu.
```

#### 3. Documentatiekwaliteit

```markdown
### Documentatie
Schrijf in Nederlands tenzij anders aangegeven.
Elk code-voorbeeld moet werkend zijn — geen pseudo-code.
Cross-link naar gerelateerde pagina's met relatieve paden.
Gebruik NOOIT absolute paden in cross-links.
```

---

### REVIEW.md: gebruikersconventie, niet GSD-native

Een veelvoorkomend misverstand: REVIEW.md wordt niet automatisch geladen door GSD. Het staat niet in de `files_to_read` van execute-phase. Het is geen onderdeel van de executieketen.

Dat maakt REVIEW.md niet nutteloos — het maakt het een ander soort instrument. REVIEW.md is een gebruikersconventie die je kunt activeren door er vanuit CLAUDE.md naar te verwijzen:

```markdown
## CLAUDE.md
Lees REVIEW.md voor projectspecifieke review-criteria voordat je code reviewt.
```

Door deze regel in CLAUDE.md op te nemen, wordt REVIEW.md effectief een extensie van CLAUDE.md. De agent leest CLAUDE.md (automatisch), ziet de instructie om REVIEW.md te lezen, en laadt het alsnog. Het verschil: CLAUDE.md is gegarandeerd geladen, REVIEW.md alleen als je het expliciet instrueert.

Wanneer gebruik je welk bestand?

| Bestand | Geladen door | Gebruik voor |
|---------|-------------|-------------|
| CLAUDE.md | GSD automatisch (execute-phase) | Harde regels die altijd gelden |
| REVIEW.md | Alleen via CLAUDE.md verwijzing | Aanvullende criteria voor specifieke taken |

De vuistregel: als een regel altijd moet gelden, zet het in CLAUDE.md. Als een regel alleen relevant is voor reviews of specifieke taken, zet het in REVIEW.md en verwijs ernaar.

---

### Kopieerbaar CLAUDE.md starter template

Een werkend startpunt voor je eigen project. Pas de secties aan naar je domein.

```markdown
## Project Regels

### Kwaliteit
STOP als een test faalt — fix eerst, schrijf dan verder.
Geen TODO comments in productie-code — maak een issue of fix het nu.
VERIFIEER dat elk nieuw bestand een bijbehorend testbestand heeft.

### Stijl
[Jouw projectspecifieke conventies hier]

### Review
Lees REVIEW.md voor aanvullende review-criteria.
```

---

### Zie ook

- Wetenschappelijk Onderzoek — NSW-06 gates als bewezen voorbeeld van CLAUDE.md als kwaliteitsgate
- Vastgelopen Fase Recovery — wanneer agents ondanks CLAUDE.md regels toch gaps produceren (PAT-05)



---


## Vastgelopen Fase Recovery


`PAT-05 | Troubleshooting | Gerelateerd:` Recept: Vastgelopen Fase`, `Debug Scenario

---

### Beslisboom

Gebruik deze boom om in minder dan 30 seconden de juiste recovery-strategie te vinden. Lees van boven naar beneden — de eerste match is jouw situatie.

```
Fase werkt niet — wat is de situatie?

+-- execute-phase mislukt TIJDENS uitvoering
|   +-- SUMMARY.md ontbreekt, geen error in console
|   |   -> Agent gecrasht of timeout
|   |   -> Herstart execute-phase (hervat automatisch bij incomplete plannen)
|   |   -> Ga naar: Scenario 4
|   |
|   +-- Error: "classifyHandoffIfNeeded is not defined"
|       -> Claude Code runtime bug — NIET jouw fout
|       -> Spot-check: SUMMARY.md bestaat + commits aanwezig?
|       -> Ja: behandel als succes
|       -> Nee: behandel als echte failure, herstart plan
|       -> Ga naar: Scenario 1
|
+-- execute-phase KLAAR maar verify-work vindt gaps
|   +-- 1-2 gaps, duidelijke oorzaak
|   |   -> Gap-closure cyclus (standaard stroom)
|   |   -> Ga naar: Scenario 2
|   |
|   +-- 3+ gaps OF structureel probleem
|       -> /gsd:debug voor hypothese-analyse
|       -> Ga naar: Scenario 3
|
+-- Gap-closure cyclus HERHAALT zich (3+ pogingen, zelfde gap)
|   +-- Stop de cyclus — herhalen is niet zinvol
|   +-- Lees .planning/debug/ voor sessie-logs
|   +-- Fundamenteel andere aanpak vereist
|   +-- Ga naar: Scenario 3 (escalatie)
|
+-- Alle debug-agents komen INCONCLUSIVE terug
    +-- Systemisch probleem (architectuur, dependencies, tooling)
    +-- /gsd:health -> handmatige inspectie
    +-- Overweeg: klopt de requirement zelf wel?
```

---

### Scenario

Je hebt `execute-phase` gedraaid. De agents hebben hun werk gedaan — of dat dachten ze. Maar het resultaat klopt niet. Misschien crashte een agent halverwege. Misschien is de output er wel, maar vindt `verify-work` gaten. Misschien loop je al drie pogingen lang tegen dezelfde gap aan.

Dit patroon geeft je het denkkader om te beslissen wat je nu doet. Het recept geeft de procedurele stappen (de checklist). Het debug scenario geeft een volledige walkthrough met verwachte outputs. Deze pagina geeft de analytische laag: waarom kies je welke aanpak, en wanneer escaleer je.

De kern is simpel: niet elke failure is hetzelfde. Een Claude Code runtime bug vereist een andere reactie dan een structureel architectuurprobleem. De beslisboom hierboven helpt je dat onderscheid te maken.

---

### Scenario 1: classifyHandoffIfNeeded false failure

#### Wat je ziet

De execute-phase rapporteert een failure. In de console verschijnt een error die `classifyHandoffIfNeeded is not defined` bevat. Het voelt alsof er iets fundamenteel mis is gegaan.

#### Diagnose

Dit is een bekende Claude Code runtime bug. De fout treedt op in de completion handler nadat alle tool calls al zijn afgerond. Het betekent dat de agent zijn werk waarschijnlijk wel degelijk heeft gedaan — de error zit in het rapportage-mechanisme, niet in de uitvoering.

De execute-phase workflow documenteert dit expliciet als een known bug en geeft de spot-check procedure:

```
If an agent reports "failed" with error containing
"classifyHandoffIfNeeded is not defined", this is a
Claude Code runtime bug — not a GSD or agent issue.
```

#### Actie

Voer twee spot-checks uit om te bepalen of de output correct is:

```bash
## Check 1: Bestaat de SUMMARY.md?
ls .planning/phases/XX-*/*-SUMMARY.md

## Check 2: Zijn er commits van dit plan?
git log --oneline -5
```

Vervang `XX` door je fasenummer. Als SUMMARY.md bestaat en er commits zijn die bij het plan horen, behandel het dan als succes. De error is cosmetisch — de output is intact.

#### Wanneer het WEL een probleem is

Als SUMMARY.md ontbreekt of er geen commits zijn: de agent is echt gecrasht, en de classifyHandoffIfNeeded error was toevallig de laatste melding. In dat geval: herstart execute-phase. Het hervat automatisch bij het incomplete plan.

---

### Scenario 2: Gap-closure cyclus (standaard stroom)

#### Wat je ziet

De execute-phase is succesvol afgerond. Alle plannen hebben een SUMMARY.md. Maar wanneer je `verify-work` draait, vindt de verifier een of twee gaps: requirements die niet volledig zijn geimplementeerd.

#### Waarom dit normaal is

Gaps na de eerste execute-ronde zijn geen teken van falen — het is hoe het systeem werkt. De verifier kijkt met frisse ogen naar de output en toetst elke requirement. Soms mist een agent een edge case, soms interpreteert hij een requirement net iets anders dan bedoeld. De gap-closure cyclus is het ingebouwde zelfcorrectiemechanisme.

#### De volledige commandoreeks

```
## Stap 1: Identificeer — wat is er kapot?
/gsd:verify-work N
```

De verifier produceert een rapport met per requirement een PASS of FAIL. De FAILs zijn je gaps.

```
## Stap 2: Diagnosticeer — waarom is het kapot?
/gsd:diagnose-issues
```

GSD spawnt parallelle debug-agents die elk onafhankelijk de root cause analyseren. Het resultaat verschijnt in `.planning/debug/` als diagnose-rapport.

```
## Stap 3: Plan de fix
/gsd:plan-phase N --gaps
```

Op basis van de diagnose maakt GSD gerichte fix-plannen. Deze plannen zijn specifiek voor de gevonden gaps — ze herbouwen niet de hele fase.

```
## Stap 4: Voer de fix uit
/gsd:execute-phase N --gaps-only
```

Alleen de fix-plannen worden uitgevoerd. Plannen die al een SUMMARY.md hebben, worden overgeslagen.

```
## Stap 5: Hercontroleer
/gsd:verify-work N
```

Als alle gaps PASS zijn: klaar. Als er nog gaps zijn: herhaal de cyclus. Maar let op de escalatiedrempel (zie scenario 3).

#### Verwachte doorlooptijd

Een standaard gap-closure cyclus (stap 1-5) kost doorgaans 5-10 minuten bij 1-2 gaps. Bij grotere projecten kan dit oplopen naar 15-20 minuten door de diagnose-fase.

---

### Scenario 3: Hardnekkige gap na 3 pogingen

#### Wat je ziet

Je hebt de gap-closure cyclus al twee of drie keer doorlopen voor hetzelfde probleem. Elke keer komt hetzelfde gap terug, soms met kleine variaties. De fix-plannen worden uitgevoerd, maar de verifier blijft dezelfde requirement als FAIL markeren.

#### Herken het patroon

Dit is het moment om te stoppen met herhalen. Drie pogingen voor dezelfde gap is de escalatiedrempel — consistent met het faal-escalatieprincipe dat na drie pogingen een fundamenteel andere aanpak vereist. Herhalen van dezelfde strategie bij dezelfde fout is per definitie niet zinvol.

#### Waarom standaard debugging hier faalt

De gap-closure cyclus werkt op het niveau van individuele requirements: identificeer wat faalt, diagnosticeer waarom, fix het. Maar sommige problemen zitten dieper. Misschien is de requirement zelf ambigu. Misschien conflicteert hij met een andere requirement. Misschien is de gekozen architectuur niet geschikt voor wat je probeert te bereiken. De cyclus kan dat niet oplossen omdat hij binnen het bestaande kader opereert.

#### Escalatie naar debug

```
/gsd:debug "beschrijf het exacte probleem"
```

Geef een concrete probleembeschrijving mee. Niet "fase 3 werkt niet" maar "requirement PAT-05 faalt omdat de beslisboom-structuur niet wordt herkend door de verifier — drie pogingen met verschillende markdown-formats geprobeerd, allemaal FAIL."

Debug spawnt parallelle hypothese-agents die onafhankelijk van elkaar analyseren. Ze werken niet binnen het gap-closure kader maar bekijken het probleem vanuit verschillende invalshoeken: is de requirement haalbaar? Is de aanpak juist? Is er een dependency die niet expliciet is?

#### Lees het resultaat

```bash
## Debug sessie-logs staan hier
ls .planning/debug/
```

Elk hypothese-rapport bevat een analyse en een aanbeveling. Vergelijk de rapporten — waar zijn ze het eens? Dat is waarschijnlijk de werkelijke oorzaak.

#### Als ook debug inconclusive is

Als alle hypothese-agents geen duidelijke oorzaak vinden, heb je te maken met een systemisch probleem. Draai `/gsd:health` voor een algemene gezondheidscheck en inspecteer handmatig. Overweeg ook: klopt de requirement zelf? Soms is de juiste actie niet "fix de implementatie" maar "herformuleer de requirement."

---

### Scenario 4: Incomplete wave recovery

#### Wat je ziet

Een wave is half uitgevoerd. Sommige plannen hebben een SUMMARY.md, andere niet. Misschien is je sessie afgebroken, misschien is een agent gecrasht, misschien heb je per ongeluk de terminal gesloten.

#### Waarom dit geen probleem is

Execute-phase is ontworpen voor precies deze situatie. Bij het starten van een wave filtert het mechanisme plannen met `has_summary: true` automatisch uit. Plannen die al een SUMMARY.md hebben, worden overgeslagen. Plannen zonder SUMMARY.md worden opnieuw uitgevoerd.

Dit betekent dat je exact hetzelfde commando opnieuw kunt draaien:

```
/gsd:execute-phase N
```

Het systeem hervat waar het gebleven is. Geen speciale recovery-procedure nodig, geen handmatige state-manipulatie.

#### Wat je moet controleren

Voor de zekerheid: controleer dat de plannen die WEL een SUMMARY hebben, ook daadwerkelijk correct zijn afgerond:

```bash
## Welke plannen hebben een SUMMARY?
ls .planning/phases/N-*/*-SUMMARY.md

## Zijn er commits voor die plannen?
git log --oneline -10
```

Als een plan wel een SUMMARY heeft maar de commits ontbreken of de SUMMARY bevat `## Self-Check: FAILED`, dan is het plan niet correct afgerond ondanks de SUMMARY. In dat geval: verwijder de SUMMARY.md van dat plan zodat execute-phase het opnieuw oppakt.

```bash
## Forceer heruitvoering van een specifiek plan
rm .planning/phases/N-naam/NN-PP-SUMMARY.md
/gsd:execute-phase N
```

---

### Kopieerbaar escalatietemplate

De volledige escalatiereeks van identificatie tot debug, klaar om te plakken:

```
## Stap 1: Identificeer
/gsd:verify-work N

## Stap 2: Diagnosticeer
/gsd:diagnose-issues

## Stap 3: Fix
/gsd:plan-phase N --gaps
/gsd:execute-phase N --gaps-only

## Stap 4: Hercontroleer
/gsd:verify-work N

## Als dit 3x mislukt voor dezelfde gap:
/gsd:debug "beschrijf het exacte probleem"

## Als debug ook inconclusive:
/gsd:health
```

---

### Wanneer welke aanpak

| Situatie | Eerste actie | Escalatie |
|----------|-------------|-----------|
| classifyHandoffIfNeeded error | Spot-check SUMMARY + commits | Herstart execute-phase als output ontbreekt |
| 1-2 gaps na verify-work | Gap-closure cyclus | Na 3 pogingen: /gsd:debug |
| 3+ gaps of structureel | Direct /gsd:debug | Handmatige inspectie + requirement review |
| Incomplete wave | Herstart execute-phase | Verwijder corrupte SUMMARY's, herstart |
| Alles inconclusive | /gsd:health | Handmatig; herformuleer requirements |

---

### Zie ook

- Recept: Vastgelopen Fase — de procedurele checklist (REC-02)
- Debug Scenario Walkthrough — volledige walkthrough met verwachte outputs (SW-03)
- Wetenschappelijk Onderzoek — kwaliteitsgates als preventief patroon (NSW-06)



---


## MCP Server Combinaties


`PAT-04 | Integratie | Gerelateerd:` Config Systeem

---

### Scenario

Je wilt dat GSD's research-fase betere resultaten oplevert. De standaard discovery-flow werkt met wat Claude al weet uit trainingsdata, maar bij nieuwe libraries, recente API-wijzigingen of versie-specifieke documentatie schiet dat tekort. MCP servers verrijken de input die GSD-agents ontvangen met actuele, externe informatie.

GSD is een **MCP-consumer**, geen MCP-provider. Het framework biedt geen eigen MCP server aan de buitenwereld. Wat het wel doet: twee bestaande MCP-mechanismen benutten als input-verrijking voor research-agents.

---

### Context7: Library Documentatie

Context7 levert actuele documentatie van libraries en frameworks, direct opvraagbaar door GSD-agents.

**Waar het gebruikt wordt:**
- `gsd-phase-researcher` en `gsd-project-researcher` in discovery-flows
- `discuss-phase` bij library-keuzes en framework-vergelijkingen

**Tool calls die GSD-agents maken:**
1. `mcp__context7__resolve-library-id` — vertaalt een library-naam naar een Context7-compatible ID
2. `mcp__context7__query-docs` — haalt documentatie op voor dat ID

**Activatie:** Context7 MCP moet geconfigureerd zijn in je Claude Code settings. Dit is een Claude Code MCP-configuratie, niet een GSD-configuratie. Raadpleeg de Claude Code documentatie voor MCP server setup.

**Wanneer nuttig:**
- Nieuwe library die je nog niet eerder gebruikte
- Versie-specifieke API vragen (v4 vs v5 migratie)
- Framework documentatie die recent gewijzigd is
- Vergelijking tussen libraries op basis van actuele docs

**Wanneer overbodig:**
- Stabiele, goed-bekende libraries (React basics, Express routing)
- Projecten zonder externe dependencies

---

### Brave Search: Web Research

Brave Search geeft GSD-agents toegang tot actuele zoekresultaten. Het is een optionele verbetering, geen vereiste.

**Configuratie in GSD:**

```json
// .planning/config.json
{
  "brave_search": true
}
```

De default is `false`. GSD activeert Brave Search alleen als de config-key expliciet op `true` staat.

**API key instellen (eenmalig):**

```bash
mkdir -p ~/.gsd && echo "jouw-api-key" > ~/.gsd/brave_api_key
```

Alternatief: zet de `BRAVE_API_KEY` environment variable.

**Gebruik door agents:**

```bash
gsd-tools websearch "query" --limit 10 --freshness week
```

Research-agents gebruiken dit commando automatisch wanneer `brave_search: true` is geconfigureerd.

**Fallback:** Als `brave_search: false` (default), gebruiken agents de ingebouwde WebSearch tool van Claude Code. Die werkt zonder API key maar levert minder gerichte resultaten.

**Wanneer nuttig:**
- Recente informatie die niet in trainingsdata zit
- State-of-the-art vergelijkingen (welke tool is nu het beste voor X?)
- Actuele pricing, beschikbaarheid, of compatibility-informatie
- Technische blog posts en recente releases

---

### Kopieerbare Templates

#### Brave Search activeren

```json
// .planning/config.json — voeg brave_search toe
{
  "brave_search": true
}
```

```bash
## Brave API key instellen (eenmalig)
mkdir -p ~/.gsd && echo "jouw-api-key" > ~/.gsd/brave_api_key
```

#### Context7 controleren

Context7 heeft geen GSD-configuratie nodig. Controleer of het beschikbaar is in je Claude Code MCP setup. Als het geconfigureerd is, gebruiken research-agents het automatisch.

---

### Beperkingen

- **MCP servers zijn Claude Code configuratie**, niet GSD-configuratie. GSD kan geen MCP servers installeren of activeren — dat doe je in Claude Code's settings.
- **Context7 vereist een werkende MCP server setup.** Zonder Context7 MCP in je Claude Code config worden de tool calls genegeerd.
- **Brave Search vereist een API key.** Een gratis tier is beschikbaar via Brave's developer portal. Zonder key werkt de fallback (ingebouwde WebSearch).
- **GSD heeft geen eigen MCP server.** Het consumeert bestaande MCP servers maar biedt er geen aan.
- **Geen versie-garanties voor Context7.** De MCP-specificatie evolueert; raadpleeg Context7's eigen documentatie voor actuele setup-instructies.

---

### Zie ook

- Config Systeem — `brave_search` config key en defaults
- Model Selectie — welke agents research doen (en dus MCP benutten)



---


## Hooks Patronen


`PAT-08 | Automatisering | Gerelateerd:` Hooks Systeem, State Management

---

### De Eerlijke Uitgangspositie

GSD heeft **geen eigen event-driven hooks API**. Er is geen `hooks.register('phase:complete', fn)`. Geen `on_plan_complete` callback. Geen plugin systeem. Als je zoekt naar een `hooks.js` configuratiebestand of `before_execute` / `after_plan` registraties in de broncode — die bestaan niet.

Wat er WEL is: drie mechanismen die je kunt combineren voor praktische automatisering. Geen daarvan is een hooks API in de traditionele zin. Het zijn integratiepunten die je creatief kunt benutten. Dit patroon documenteert hoe.

Voor de technische achtergrond van elk mechanisme, zie Hooks Systeem. Hier focus je op de praktische patronen.

---

### De Drie Mechanismen

#### 1. Claude Code SessionStart Hook

GSD registreert precies een hook bij Claude Code: de update-checker (`gsd-check-update.js`). Dit is een **Claude Code platform-feature**, niet een GSD-specifiek hook-systeem. Het wordt uitgevoerd bij elke nieuwe Claude Code-sessie en controleert of er een nieuwere GSD-versie beschikbaar is.

Je kunt dit mechanisme niet uitbreiden vanuit GSD. Wel kun je via Claude Code's eigen SessionStart configuratie aanvullende scripts registreren die bij sessie-start draaien.

#### 2. `state json` als Read-Interface

GSD's STATE.md bevat machine-leesbare projectstatus in YAML-frontmatter. Via `gsd-tools state json` kun je die gestructureerd opvragen. Het is een poll-interface: jij vraagt, GSD antwoordt. Er is geen push-mechanisme.

#### 3. `workflow._auto_chain_active` als Event Propagation

Een ephemere vlag in `config.json` die aangeeft of er een automatische keten actief is. Workflows lezen deze vlag bij elke stap. Het is geen event-emitter maar een shared state vlag die je extern kunt monitoren.

---

### Drie Praktische Patronen

#### Patroon 1: Polling via `state json`

Monitor GSD-voortgang vanuit een extern script. Nuttig voor CI/CD integratie, voortgangsmonitoring en notificaties.

```bash
##!/bin/bash
## Monitor GSD voortgang vanuit een extern script
while true; do
  STATUS=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json \
    | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('status',''))")
  PHASE=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json \
    | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('current_phase',''))")
  echo "[$(date)] Status: $STATUS | Phase: $PHASE"
  if [ "$STATUS" = "complete" ]; then
    echo "Project klaar!"
    # Stuur notificatie, trigger deploy, etc.
    break
  fi
  sleep 30
done
```

**Wanneer gebruiken:** Je wilt een extern proces laten wachten tot GSD klaar is. Denk aan een deploy-pipeline die pas start na voltooiing, of een Slack-bot die voortgang rapporteert.

**Beperkingen:** Polling is niet real-time. Met een interval van 30 seconden mis je kortstondige statussen. Verlaag het interval niet onder 10 seconden — `state json` leest van disk en je wilt geen I/O-druk.

#### Patroon 2: Git Post-Commit Hook voor CI/CD

GSD schrijft commits met herkenbare prefixen (`docs(`, `feat(`, `fix(`). Een git post-commit hook kan die detecteren en externe acties triggeren.

```bash
##!/bin/bash
## .git/hooks/post-commit
MSG=$(git log -1 --pretty=%B)
if echo "$MSG" | grep -q "^docs("; then
  echo "GSD metadata commit gedetecteerd"
  # Trigger: webhook, Slack notificatie, CI pipeline
elif echo "$MSG" | grep -q "^feat("; then
  echo "GSD feature commit gedetecteerd"
  # Trigger: test suite, preview deploy
fi
```

**Wanneer gebruiken:** Automatische CI/CD bij GSD-commits. Slack-notificaties wanneer een fase vordert. Preview deploys bij feature-commits.

**Installatie:**
```bash
## Kopieer naar .git/hooks/ en maak executable
cp post-commit-script.sh .git/hooks/post-commit
chmod +x .git/hooks/post-commit
```

**Beperkingen:** Git hooks zijn lokaal — ze reizen niet mee met de repository tenzij je ze in een gedeelde directory plaatst en symlinkt. Gebruik `core.hooksPath` in `.gitconfig` als je ze wilt delen.

#### Patroon 3: Shell Alias Wrapper

Wrap een GSD-commando met pre- en post-acties via een shell functie.

```bash
## ~/.zshrc of ~/.bashrc
gsd-execute-and-notify() {
  # Draai execute-phase
  /gsd:execute-phase "$@"
  # Post-execute: stuur notificatie
  osascript -e 'display notification "Fase klaar" with title "GSD"' 2>/dev/null || true
}
```

**Wanneer gebruiken:** Persoonlijke automatisering. Desktop notificaties na lange fasen. Logging naar een eigen bestand. Timer starten/stoppen.

**Beperkingen:** Werkt alleen als je het commando via de alias aanroept. Als GSD zelf een fase start (auto-advance), wordt de alias niet gebruikt.

---

### Kopieerbaar Template: Git Post-Commit Hook

Het meest universeel bruikbare patroon. Kopieer naar `.git/hooks/post-commit` en pas aan:

```bash
##!/bin/bash
## Kopieer naar .git/hooks/post-commit en chmod +x
if git log -1 --pretty=%B | grep -q "^docs(\|^feat("; then
  echo "GSD commit — trigger je eigen actie hier"
  # Voorbeelden:
  # curl -X POST https://hooks.slack.com/services/xxx -d '{"text":"GSD commit"}'
  # gh workflow run deploy.yml
  # notify-send "GSD" "Nieuwe commit gedetecteerd"
fi
```

---

### Wat NIET Werkt

Voorkom teleurstelling — deze patronen bestaan niet in GSD:

| Wat je misschien verwacht | Realiteit |
|---------------------------|-----------|
| `hooks.register('phase:complete', fn)` | Bestaat niet — geen hook-registratie API |
| `on_plan_complete` callback | Bestaat niet — geen lifecycle callbacks |
| Plugin systeem voor extensies | Bestaat niet — GSD is niet plugin-extensible |
| Event emitter met subscribers | Bestaat niet — geen pub/sub mechanisme |
| `hooks.js` configuratiebestand | Bestaat niet — geen hooks config |

Als je event-driven automatisering nodig hebt, combineer `state json` polling met git hooks. Dat dekt de meeste use cases: polling voor status-monitoring, git hooks voor commit-gebaseerde triggers.

---

### Zie ook

- Hooks Systeem — technische achtergrond van de drie mechanismen
- State Management — `state json` als data source voor polling
- Auto-Advance Chains — `_auto_chain_active` vlag in context
- Config Systeem — `workflow._auto_chain_active` en `workflow.auto_advance`



---

# Deel 4: Software Toepassingen

---

## Greenfield Project Walkthrough


> Volledige walkthrough van een nieuw softwareproject: van eerste commando tot milestone-afsluiting.
> Dit is het ankerscenario van het naslagwerk — alle andere software-walkthroughs verwijzen hierheen.
>
> Zie recepten/eerste-project.md voor de beknopte versie (checklist-formaat).

---

### Scenario

Je wilt een webapp bouwen. Je hebt nog geen code. Je hebt GSD actief in Claude Code en een lege (of net aangemaakte) projectdirectory. Dit is het startpunt voor elk nieuw softwareproject.

---

### Wat je nodig hebt

- GSD is geinstalleerd en actief in Claude Code (`~/.claude/get-shit-done/` bestaat)
- Een lege of nieuwe projectdirectory als werkdirectory
- Git beschikbaar op de machine (GSD initialiseert het repo automatisch als het nog niet bestaat)

Heb je al bestaande code? Dan is dit niet de juiste walkthrough — zie brownfield-walkthrough.md.

---

### Stap 1: Project initialiseren

Typ in Claude Code:

```
/gsd:new-project
```

GSD voert eerst een aantal controles uit (brownfield-detectie, bestaand `.planning/`), daarna start de vragenronde.

**Verwachte output — vragenronde start:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► QUESTIONING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

What do you want to build?
```

GSD stelt je vragen over het project: wat je wilt bouwen, voor wie, welke features er in v1 zitten versus v2, welke technische randvoorwaarden er zijn. Volg de conversatie en beantwoord de vragen zo concreet mogelijk. GSD volgt de threads die je opent.

Na de vragen kies je instellingen: werkmode (YOLO of interactief), hoe fijn de fasen worden opgedeeld, of planningsdocumenten naar git worden gecommit.

**Verwachte output — research start (als je research kiest):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► RESEARCHING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Researching [jouw domein] ecosystem...

◆ Spawning 4 researchers in parallel...
  → Stack research
  → Features research
  → Architecture research
  → Pitfalls research
```

Vier agents werken parallel: stack-onderzoek, feature-inventarisatie, architectuurpatronen, bekende valkuilen. Na afronding volgt een synthesizer die de bevindingen bundelt.

**Verwachte output — research afgerond:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► RESEARCH COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Key Findings

**Stack:** [aanbevolen stack voor jouw domein]
**Table Stakes:** [features die gebruikers verwachten]
**Watch Out For:** [bekende valkuilen]

Files: `.planning/research/`
```

Daarna volgt requirements-scoping per categorie, en uiteindelijk maakt de roadmapper de fase-indeling.

**Verwachte output — initialisatie voltooid:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Projectnaam]**

| Artifact       | Locatie                     |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Config         | `.planning/config.json`     |
| Research       | `.planning/research/`       |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**[N] phases** | **[X] requirements** | Ready to build ✓

───────────────────────────────────────────────────────────────

### ▶ Next Up

**Phase 1: [Naam]** — [doel van fase 1]

/gsd:discuss-phase 1 — gather context and clarify approach
```

**STATE.md snapshot na initialisatie:**

```yaml
## .planning/STATE.md (na new-project)

status: in_progress
milestone: v1.0
current_phase: 1
current_plan: 0

progress:
  total_phases: [N]
  completed_phases: 0
  percent: 0

last_session: [datum]
stopped_at: Phase 1 — ready to plan
```

GSD heeft nu aangemaakt: `PROJECT.md`, `config.json`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`. Dit is de planningsfundamenten voor het hele project.

Zie ../02-commandos/commando-referentie.md#gsdnew-project voor alle opties van dit commando.

---

### Stap 2: Eerste fase plannen

Typ:

```
/gsd:plan-phase 1
```

GSD leest de roadmap, laadt fase-context, en laat een planner-agent (`gsd-planner`, standaard opus) PLAN.md bestanden schrijven. Bij complexe domeinen voert een researcher eerst extra onderzoek uit. Een plan-checker verifieert daarna of de plannen uitvoerbaar zijn.

**Optioneel: eigen richting meegeven**

Als je specifieke wensen hebt voor fase 1 — technologiekeuze, aanpak, constraints — geef die vooraf mee:

```
/gsd:discuss-phase 1
```

Dit slaat jouw wensen op als "locked decisions" die de planner verplicht moet volgen. Daarna `plan-phase 1` voor het uitvoerbare plan.

**Verwachte output — plannen aangemaakt:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PLANNING COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Phase 1: [Naam]**

| Plan | Wave | Naam                    | Tasks |
|------|------|-------------------------|-------|
| 1-01 |  1   | [Eerste plan]           |   [N] |
| 1-02 |  1   | [Tweede plan]           |   [N] |
| 1-03 |  2   | [Derde plan]            |   [N] |

[X] plans | [Y] waves | Plan checker: ✓

### ▶ Next Up

/gsd:execute-phase 1
```

De plannen staan nu in `.planning/phases/01-[naam]/`. Elke plan bevat exacte taken, verificatiecriteria en done-conditions.

Zie ../02-commandos/commando-referentie.md#gsdplan-phase voor alle opties, inclusief `--prd` en `--gaps`.

---

### Stap 3: Eerste fase uitvoeren

Typ:

```
/gsd:execute-phase 1
```

GSD leest alle PLAN.md bestanden, groepeert ze per wave, en spawnt executor-agents (`gsd-executor`, standaard sonnet). Elke agent krijgt een frisse 200k-context en voert zijn plan volledig zelfstandig uit: code schrijven, bestanden aanmaken, commits maken.

**Verwachte output — executie start:**

```
### Execution Plan

**Phase 1: [Naam]** — [X] plans across [Y] waves

| Wave | Plans         | What it builds                    |
|------|---------------|-----------------------------------|
| 1    | 01-01, 01-02  | [wat wave 1 bouwt, 3-8 woorden]  |
| 2    | 01-03         | [wat wave 2 bouwt, 3-8 woorden]  |

---
### Wave 1

**01-01: [Plan naam]**
[2-3 zinnen over wat dit plan bouwt en waarom]

Spawning 2 agent(s)...
---
```

Agents werken parallel (als `parallelization: true` in config). Je ziet per wave een progressie-melding.

**Verwachte output — wave voltooid:**

```
---
### Wave 1 Complete

**01-01: [Plan naam]**
[Wat er gebouwd is — vanuit SUMMARY.md]
[Eventuele afwijkingen van het plan]

Wave 1 complete → enables Wave 2: [wat nu mogelijk is]
---
```

Na alle waves:

**Verwachte output — fase voltooid:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[X] plans executed | [Y] commits | [Z] files created/modified

### ▶ Next Up

/gsd:verify-work 1
```

**ROADMAP.md snapshot na execute-phase 1:**

```markdown
## Roadmap — [Projectnaam]

### Phase 1: [Naam] ✓

| Plan  | Status   | Summary                              |
|-------|----------|--------------------------------------|
| 01-01 | complete | [korte omschrijving wat er gedaan is] |
| 01-02 | complete | [korte omschrijving]                 |
| 01-03 | complete | [korte omschrijving]                 |

Progress: 3/3 plans complete

### Phase 2: [Naam] — pending

...
```

Elke executor schrijft een SUMMARY.md en werkt STATE.md en ROADMAP.md bij. De orchestrator verifieert dit na elke wave door te controleren of de bestanden bestaan en commits aanwezig zijn.

Zie ../01-architectuur/command-flow.md voor de volledige zeven-stappen technische flow van dit commando.
Zie ../02-commandos/commando-referentie.md#gsdexecute-phase voor alle opties.

---

### Stap 4: Verifieer het werk

Typ:

```
/gsd:verify-work 1
```

Een verificatieagent loopt feature voor feature door alle requirements van fase 1, test of ze werken, en documenteert het resultaat.

**Verwachte output — verificatie gestart:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFYING PHASE 1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Testing [X] requirements...
```

**Verwachte output — alles groen:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFICATION COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Status | Notes         |
|-------------|--------|---------------|
| [REQ-01]    | ✓      | —             |
| [REQ-02]    | ✓      | —             |
| [REQ-03]    | ✓      | —             |

All [X] requirements verified ✓

### ▶ Next Up

/gsd:progress
```

**Als er gaps gevonden worden:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► GAPS FOUND
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Status | Probleem              |
|-------------|--------|-----------------------|
| [REQ-02]    | ✗      | [wat er niet werkt]   |
| [REQ-04]    | ⚠      | [gedeeltelijk gedekt] |

2 gaps gevonden. Automatisch: diagnose → plan → fix → verify

◆ Spawning diagnose-agents...
```

GSD start automatisch de gap-herstelcyclus: diagnose → herplanning van alleen de gaps (`plan-phase 1 --gaps`) → uitvoering van alleen de gap-plans (`execute-phase 1 --gaps-only`) → opnieuw verify. Je hoeft hier niets voor te doen. Zie debug-scenario.md voor een dieper uitgewerkte beschrijving van deze cyclus.

Zie ../02-commandos/commando-referentie.md#gsdverify-work voor alle opties.

---

### Stap 5: Herhaal voor volgende fasen

Na een succesvolle verify, typ:

```
/gsd:progress
```

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT PROGRESS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Projectnaam]** — v1.0

Progress: ████░░░░░░░░ 25% ([1]/[4] phases complete)

| Phase | Naam        | Status   |
|-------|-------------|----------|
|   1   | [Naam]      | complete |
|   2   | [Naam]      | pending  |
|   3   | [Naam]      | pending  |
|   4   | [Naam]      | pending  |

### ▶ Suggested Next Step

/gsd:plan-phase 2  — [doel van fase 2]
```

GSD berekent de voortgang op basis van de bestanden op disk (PLAN.md vs SUMMARY.md tellingen per fase) en geeft een concrete suggestie voor de volgende stap.

Herhaal stappen 2-4 voor elke fase:

```
/gsd:plan-phase 2
/gsd:execute-phase 2
/gsd:verify-work 2

/gsd:plan-phase 3
/gsd:execute-phase 3
/gsd:verify-work 3

...
```

Je kunt elke sessie beginnen met `/gsd:progress` om te zien waar je staat, en afsluiten met `/gsd:pause-work` om de context op te slaan voor de volgende sessie.

---

### Stap 6: Milestone afsluiten

Als alle fasen klaar zijn, controleer eerst of alles daadwerkelijk gedekt is:

```
/gsd:audit-milestone
```

**Verwachte output — audit gestart:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► AUDITING MILESTONE v1.0
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Cross-checking [X] requirements against executed phases...
```

**Verwachte output — audit groen:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► AUDIT COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Gedekt | Fase | Verificatie |
|-------------|--------|------|-------------|
| [REQ-01]    |   ✓    |  1   |     ✓       |
| [REQ-02]    |   ✓    |  2   |     ✓       |
| ...         |  ...   | ...  |    ...      |

All [X] requirements covered and verified ✓

### ▶ Next Up

/gsd:complete-milestone
```

Als de audit gaps vindt, lost GSD ze op via `/gsd:plan-milestone-gaps` voordat je afsluit.

Sluit daarna de milestone af:

```
/gsd:complete-milestone
```

**Verwachte output — milestone afgesloten:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Projectnaam] v1.0**

| Actie                     | Resultaat                       |
|---------------------------|---------------------------------|
| Planning gearchiveerd     | `.planning/archive/v1.0/`       |
| Git tag aangemaakt        | `v1.0`                          |
| Retrospective geschreven  | `MILESTONES.md`                 |
| STATE.md gereset          | Klaar voor v2.0                 |

[X] requirements delivered | [Y] phases | [Z] commits
```

**STATE.md snapshot na complete-milestone:**

```yaml
## .planning/STATE.md (na complete-milestone)

status: complete
milestone: v1.0
current_phase: null
current_plan: null

progress:
  total_phases: [N]
  completed_phases: [N]
  percent: 100

last_session: [datum]
stopped_at: Milestone v1.0 complete
```

Zie ../02-commandos/commando-referentie.md#gsdaudit-milestone en ../02-commandos/commando-referentie.md#gsdcomplete-milestone voor alle details.

---

### Variaties en randgevallen

#### Brownfield gedetecteerd bij new-project

Als GSD bestaande code detecteert in de directory, vraagt het:

```
Codebase detected. Would you like to map the codebase first?

  ◉ Map codebase first — Run /gsd:map-codebase to understand existing architecture (Recommended)
  ○ Skip mapping — Proceed with project initialization
```

Kies "Map codebase first" als je de bestaande code wilt meenemen in de planning. Na het mappen hervat je met `/gsd:new-project`. Zie brownfield-walkthrough.md.

#### plan-phase geeft geen plannen terug

Als `plan-phase` mislukt of lege plannen produceert:

1. Controleer of de fase in ROADMAP.md bestaat: `/gsd:progress`
2. Als de fase ontbreekt: voeg hem toe via `/gsd:add-phase`
3. Geef de planner meer richting: `/gsd:discuss-phase N` vooraf
4. Check de `.planning/` structuurintegriteit: `/gsd:health`

#### verify-work vindt persistente gaps

Als de gap-herstelcyclus (diagnose → plan --gaps → execute --gaps-only) na meerdere iteraties niet lukt:

1. Gebruik de debug-route: `/gsd:debug "beschrijving van het probleem"`
2. Of diagnose handmatig: `/gsd:diagnose-issues`

Zie debug-scenario.md voor de volledige debug-walkthrough.

#### Halverwege een fase ontdek je iets dat eerder moet

```
/gsd:insert-phase 2 "naam van de ontbrekende laag"
```

Dit voegt fase 2.1 in zonder de nummering van bestaande fasen te verstoren. Zie ../02-commandos/commando-referentie.md#gsdinsert-phase.

#### Sessie onderbroken midden in execute-phase

GSD's state staat op disk. Hervatten in een nieuwe chat:

```
/gsd:resume-work
```

Als er een onderbroken agent-sessie is, biedt GSD aan die te hervatten. Context gaat nooit verloren: alle voortgang staat in PLAN.md, SUMMARY.md en git.

---

### Zie ook

- ../01-architectuur/command-flow.md — Technische architectuur: de zeven stappen van commando tot output
- ../02-commandos/commando-referentie.md — Referentiedocumentatie per commando met deep dives
- ../recepten/eerste-project.md — Beknopte checklist-versie van deze walkthrough
- brownfield-walkthrough.md — Variant voor bestaande codebases
- debug-scenario.md — Diepgaande uitwerking van de gap-herstelcyclus


---
> **Recept** — Beknopte stap-voor-stap versie van bovenstaande walkthrough.

**Wanneer:** Bij een nieuw project in een lege of nieuwe directory.

---

### Stappen

1. `/gsd:new-project` — beantwoord de vragen, kies instellingen
2. `/gsd:plan-phase 1` — GSD maakt uitvoerbare plannen voor fase 1
3. `/gsd:execute-phase 1` — agents bouwen het plan uit, commit per taak
4. `/gsd:verify-work 1` — controleert elke requirement; gaps worden automatisch gefixd
5. Herhaal stappen 2-4 voor elke volgende fase
6. `/gsd:audit-milestone` — cross-check alle requirements tegen uitgevoerde fasen
7. `/gsd:complete-milestone` — archiveer, maak git-tag, schrijf retrospective

---

### Optionele stappen

- `/gsd:discuss-phase N` — vooraf richting meegeven (technologiekeuze, constraints)
- `/gsd:research-phase N` — diep domeinonderzoek bij onbekende technologie
- `/gsd:progress` — startpunt elke sessie; toont status en suggestie volgende stap
- `/gsd:pause-work` / `/gsd:resume-work` — context opslaan en hervatten

---

### Als het misgaat

`verify-work` toont gaps en start automatisch de herstelcyclus. Bij aanhoudende fouten: `/gsd:diagnose-issues` voor root-cause analyse, dan `/gsd:plan-phase N --gaps` en `/gsd:execute-phase N --gaps-only`.

---

### Zie ook

Greenfield walkthrough — volledige uitleg met verwachte outputs en STATE.md snapshots bij elke stap.



---


## Brownfield Walkthrough


> Walkthrough voor een bestaand project: van onbekende codebase tot nieuwe feature via GSD.
> Werkt met overgenomen code, legacy projecten, of eigen projecten die je opnieuw wilt structureren.
>
> Heb je nog geen code? Zie greenfield-walkthrough.md.
> Wil je snel de stappen zonder uitleg? Zie ../recepten/codebase-overnemen.md.

---

### Scenario

Je hebt een bestaand project — misschien eigen code van maanden geleden, misschien een codebase die je van iemand anders hebt overgenomen. Je wilt er features aan toevoegen, een refactoring doorvoeren, of systematisch doorontwikkelen. GSD is hiervoor ontworpen, maar de startpositie is anders dan bij een groen veld: je hebt al code die je moet begrijpen voordat je kunt plannen.

De brownfield-route voegt één stap toe aan het begin: `/gsd:map-codebase`. Die stap is cruciaal — zonder een codebase map plan je alsof je niets weet, en dan gaat de planning voorbij aan bestaande patronen en technische schuld.

---

### Wat je nodig hebt

- GSD actief in Claude Code (`~/.claude/get-shit-done/` bestaat)
- Een bestaande codebase als werkdirectory (git-repo aanwezig of aangemaakt)
- Niet: een leeg project — dat is de greenfield route

---

### Stap 1: Codebase mappen

Typ in Claude Code:

```
/gsd:map-codebase
```

GSD spawnt vier parallelle mapper-agents, elk met een eigen focus:

- **Tech**: taal, runtime, frameworks, dependencies
- **Architectuur**: patronen, lagen, dataflow, entry points
- **Kwaliteit**: code-stijl, naamgeving, test-aanpak
- **Zorgen**: technische schuld, kwetsbaarheden, fragiele gebieden

Elke agent schrijft documenten rechtstreeks naar disk. De orchestrator ontvangt alleen bevestigingen (geen inhoud), om context-rot te vermijden.

**Verwachte output — mapping start:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MAPPING CODEBASE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Spawning 4 mapper agents in parallel...
  → Tech focus (STACK.md, INTEGRATIONS.md)
  → Architecture focus (ARCHITECTURE.md, STRUCTURE.md)
  → Quality focus (CONVENTIONS.md, TESTING.md)
  → Concerns focus (CONCERNS.md)
```

Na afloop verschijnen zeven bestanden in `.planning/codebase/`:

```
.planning/codebase/
├── STACK.md          — talen, frameworks, dependencies
├── ARCHITECTURE.md   — systeem-ontwerp, patronen
├── STRUCTURE.md      — mappenstructuur, naamgeving
├── CONVENTIONS.md    — code-stijl, patronen
├── TESTING.md        — test-framework, dekking
├── INTEGRATIONS.md   — externe services, API's
└── CONCERNS.md       — technische schuld, kwetsbare gebieden
```

**Verwachte output — mapping voltooid:**

```
Codebase mapping complete.

Created .planning/codebase/:
- STACK.md (47 lines) - Technologies and dependencies
- ARCHITECTURE.md (63 lines) - System design and patterns
- STRUCTURE.md (38 lines) - Directory layout and organization
- CONVENTIONS.md (52 lines) - Code style and patterns
- TESTING.md (29 lines) - Test structure and practices
- INTEGRATIONS.md (31 lines) - External services and APIs
- CONCERNS.md (44 lines) - Technical debt and issues

---

### ▶ Next Up

Initialize project — use codebase context for planning

`/gsd:new-project`

<sub>`/clear` first → fresh context window</sub>
```

**Tip:** Start een nieuwe chat (`/clear`) voordat je naar stap 2 gaat. De mapper-agents hebben hun context gebruikt. Een frisse context geeft de planner meer ruimte.

Zie ../02-commandos/commando-referentie.md#gsdmap-codebase voor alle opties van dit commando.

---

### Stap 2: Project of milestone initialiseren

Afhankelijk van je situatie:

**Nieuw project op bestaande codebase** (eerste keer GSD op dit project):

```
/gsd:new-project
```

**Volgende milestone op een al lopend GSD-project** (bijv. v2.0 na een afgeronde v1.0):

```
/gsd:new-milestone
```

#### Brownfield-detectie

Bij `/gsd:new-project` controleert GSD automatisch of er al code aanwezig is. Als er een codebase map gevonden wordt in `.planning/codebase/`, verwerkt GSD die automatisch in de planning. Als de map ontbreekt maar er wel code aanwezig is, vraagt GSD:

**Verwachte output — codebase gedetecteerd, map ontbreekt:**

```
Codebase detected. Would you like to map the codebase first?

  ◉ Map codebase first — Run /gsd:map-codebase to understand
    existing architecture (Recommended)
  ○ Skip mapping — Proceed with project initialization
```

Kies "Map codebase first" (aanbevolen). Na het mappen hervat je met `/gsd:new-project` en is de codebase context beschikbaar.

#### Na initialisatie

De vragenronde en roadmap-aanmaak verlopen identiek aan een greenfield project. Het verschil zit in wat GSD meeneemt in de planning: de roadmapper leest `.planning/codebase/` en stelt de fase-indeling aan op de bestaande architectuur.

**Verwachte output — project geinitialiseerd (brownfield):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Projectnaam]**

| Artifact       | Locatie                     |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Config         | `.planning/config.json`     |
| Codebase map   | `.planning/codebase/`       |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**[N] phases** | **[X] requirements** | Ready to build ✓

───────────────────────────────────────────────────────────────

### ▶ Next Up

**Phase 1: [Naam]** — [doel van fase 1]

/gsd:discuss-phase 1 — gather context and clarify approach
```

Let op de `Codebase map` regel in de artefacten-tabel — die bevestigt dat GSD de mapping heeft meegenomen.

Zie ../02-commandos/commando-referentie.md#gsdnew-project en ../02-commandos/commando-referentie.md#gsdnew-milestone.

---

### Stap 3: Feature plannen en bouwen

Vanaf hier volgt de brownfield-route dezelfde stroom als een greenfield project:

```
/gsd:discuss-phase 1      ← optioneel: leg richting vast
/gsd:plan-phase 1         ← GSD maakt plan op basis van bestaande architectuur
/gsd:execute-phase 1      ← agents bouwen de feature
/gsd:verify-work 1        ← test integratie met bestaande code
```

**Wat anders is dan greenfield:**

De planner leest `.planning/codebase/` bij het schrijven van de plannen. Dit heeft concrete gevolgen:

- Tasks houden rekening met bestaande patronen uit CONVENTIONS.md
- Architectuurbeslissingen sluiten aan op ARCHITECTURE.md (geen incompatibele laag toevoegen)
- CONCERNS.md-items worden meegewogen: als er technische schuld is, kan de planner die meenemen als apart plan binnen de fase
- Bestandspaden in tasks verwijzen naar echte paden uit STRUCTURE.md

Je hoeft hier niets voor te doen — de codebase context is automatisch beschikbaar voor de planner.

De volledige flow (discuss → plan → execute → verify → herhaal → audit → complete) is identiek aan greenfield. Zie greenfield-walkthrough.md voor de gedetailleerde uitwerking van elke stap.

---

### Greenfield vs Brownfield — verschil op een rij

| Aspect | Greenfield | Brownfield |
|--------|-----------|-----------|
| **Startcommando** | `/gsd:new-project` | `/gsd:map-codebase` → `/gsd:new-project` |
| **Planning context** | Alleen requirements | Requirements + codebase map |
| **Fase-indeling** | Vrij gekozen | Aangepast op bestaande architectuur |
| **Tasks** | Bouwen vanaf nul | Toevoegen aan bestaande structuur |
| **Verify** | Nieuw gedrag testen | Nieuw gedrag + bestaande integratie testen |
| **`.planning/codebase/`** | Niet aanwezig | Aanwezig, door mapper agents geschreven |
| **Projectinitialisatie** | `/gsd:new-project` | `/gsd:new-project` of `/gsd:new-milestone` |

Het fundamentele verschil: bij brownfield weet GSD al hoe de codebase eruit ziet voordat er gepland wordt. Alle downstream stappen (planning, executie, verificatie) profiteren hiervan.

---

### Variaties en randgevallen

#### Codebase map bijwerken

Als de codebase significant veranderd is sinds de laatste mapping (bijv. na een grote refactoring), update de map:

```
/gsd:map-codebase
```

GSD detecteert de bestaande map en vraagt:

```
.planning/codebase/ already exists with these documents:
[...]

What's next?
1. Refresh - Delete existing and remap codebase
2. Update - Keep existing, only update specific documents
3. Skip - Use existing codebase map as-is
```

Kies "Refresh" voor een volledige heranalyse, of "Update" voor selectieve updates (bijv. alleen STACK.md na een dependency-upgrade).

#### Nieuwe milestone op brownfield project

Na een afgeronde milestone (`/gsd:complete-milestone`):

```
/gsd:map-codebase          ← optioneel: update na grote wijzigingen in v1
/gsd:new-milestone         ← start v2.0 met bestaande codebase context
/gsd:plan-phase 1
```

`/gsd:new-milestone` leest automatisch de bestaande codebase map als die aanwezig is.

#### Overgenomen codebase zonder tests of documentatie

Als TESTING.md aangeeft dat er geen tests zijn en CONCERNS.md tech debt vermeldt, overweeg dan:

```
/gsd:discuss-phase 1
```

En geef expliciet mee dat je eerst een foundation wilt leggen (tests, documentatie, basis-refactoring) voordat je features bouwt. De planner neemt dit als "locked decisions" mee.

---

### Zie ook

- greenfield-walkthrough.md — de volledige GSD lifecycle voor nieuwe projecten
- ../recepten/codebase-overnemen.md — beknopte checklist-versie van deze walkthrough
- ../02-commandos/commando-referentie.md#gsdmap-codebase — alle opties voor map-codebase
- ../02-commandos/commando-referentie.md#gsdnew-milestone — new-milestone voor vervolgmilestones
- debug-scenario.md — als de verify-stap gaps vindt in de bestaande integratie


---
> **Recept** — Beknopte stap-voor-stap versie van bovenstaande walkthrough.

**Wanneer:** Bij het overnemen van een bestaande codebase of het toevoegen van features aan een bestaand project.

---

### Stappen

1. `/gsd:map-codebase` — analyseer de bestaande code (spawnt 4 mapper agents, levert `.planning/codebase/`)
2. `/clear` — start een nieuwe chat voor frisse context
3. `/gsd:new-project` of `/gsd:new-milestone` — initialiseer project of start nieuwe milestone
   - GSD detecteert de codebase map automatisch en verwerkt die in de planning
4. `/gsd:discuss-phase 1` — (optioneel) leg richting vast voordat er gepland wordt
5. `/gsd:plan-phase 1` — GSD plant op basis van bestaande architectuur
6. `/gsd:execute-phase 1` — bouw de feature
7. `/gsd:verify-work 1` — test integratie met bestaande code
8. Herhaal stappen 4-7 voor volgende fasen
9. `/gsd:audit-milestone` — controleer of alle requirements gedekt zijn
10. `/gsd:complete-milestone` — sluit de milestone af

---

**Zie ook:** Brownfield walkthrough voor uitleg bij elke stap.



---


## Debug Scenario Walkthrough


> Van gefaalde verificatie tot opgeloste gaps — de volledige debug-cyclus uitgewerkt.
>
> Zie recepten/vastgelopen-fase.md voor de beknopte versie (checklist-formaat).

---

### Scenario

Je hebt fase 3 uitgevoerd. De agents zijn klaar, de commits zijn aangemaakt. Je voert `/gsd:verify-work 3` uit — en er verschijnen gaps. Features werken niet zoals ze zouden moeten werken. Dit is de realiteit van softwareontwikkeling: dingen gaan mis, en GSD heeft een systematische aanpak om ze op te lossen.

---

### De debug-stroom in één oogopslag

```
/gsd:verify-work 3          ← wat is er kapot?
        ↓ gaps gevonden
/gsd:diagnose-issues        ← parallelle debug-agents per gap
        ↓ oorzaken bekend
/gsd:plan-phase 3 --gaps    ← fix-plannen op basis van diagnose
        ↓ plannen klaar
/gsd:execute-phase 3 --gaps-only  ← alleen de fixes uitvoeren
        ↓ fixes uitgevoerd
/gsd:verify-work 3          ← opnieuw controleren
```

Dit is de gap-closure cyclus. Elk commando vloeit logisch voort uit het vorige: eerst begrijpen wat kapot is, dan waarom het kapot is, dan plannen hoe te fixen, dan fixen, dan verifiëren dat het gelukt is.

---

### Stap 1: Verify-work toont gaps

Start de verificatie:

```
/gsd:verify-work 3
```

Een verificatie-agent loopt alle requirements van fase 3 langs en test ze één voor één.

**Verwachte output — verificatie gestart:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFYING PHASE 3
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Testing [X] requirements...
```

**Verwachte output — gaps gevonden:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► GAPS FOUND
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Status | Probleem                              |
|-------------|--------|---------------------------------------|
| [REQ-07]    | ✗      | Reacties verschijnen pas na page reload |
| [REQ-09]    | ⚠      | Delete-knop stuurt geen auth header   |

2 gaps gevonden.
```

De verificatie-agent schrijft de gaps naar `UAT.md` in de fase-directory. Elk gap bevat: de verwachte behavior (truth), wat er werkelijk gebeurde (actual), en de severity (major, minor of blocker).

In sommige workflows start GSD automatisch de diagnose na verify-work. In andere gevallen typ je het volgende commando zelf.

Zie ../02-commandos/commando-referentie.md#gsdverify-work voor alle opties van verify-work.

---

### Stap 2: Diagnose-issues — parallelle debug-agents

Nu de gaps bekend zijn, is het tijd om de oorzaken te vinden. Verify-work zegt *wat* kapot is; diagnose-issues vindt *waarom*.

```
/gsd:diagnose-issues
```

GSD leest de gaps uit UAT.md en spawnt voor elke gap een aparte debug-agent. Ze werken parallel: alle gaps worden tegelijkertijd onderzocht.

**Verwachte output — diagnose start:**

```
### Diagnosing 2 Gaps

Spawning parallel debug agents to investigate root causes:

| Gap (Truth)                              | Severity |
|------------------------------------------|----------|
| Reacties verschijnen pas na page reload  | major    |
| Delete-knop stuurt geen auth header      | major    |

Each agent will:
1. Create DEBUG-{slug}.md with symptoms pre-filled
2. Investigate autonomously (read code, form hypotheses, test)
3. Return root cause

This runs in parallel - all gaps investigated simultaneously.
```

Elke debug-agent krijgt de symptoms al voorgevuld uit UAT.md — ze hoeven niet zelf te zoeken wat er mis gaat, alleen waarom. De agent leest de relevante code, formeert hypothesen, en test ze.

**Verwachte output — diagnose afgerond:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► DIAGNOSIS COMPLETE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Gap (Truth)                             | Root Cause                             | Files               |
|-----------------------------------------|----------------------------------------|---------------------|
| Reacties verschijnen pas na page reload | useEffect mist commentCount dependency | CommentList.tsx      |
| Delete-knop stuurt geen auth header     | API-aanroep zonder Authorization header | api/comments.ts     |

Debug sessions: .planning/debug/
```

GSD heeft nu UAT.md bijgewerkt met de root causes, de bestanden die betrokken zijn, en hints voor de fix. De debug-sessies staan opgeslagen in `.planning/debug/` voor naslag.

---

### Stap 3: Plan-phase --gaps — fix-plannen aanmaken

Met de root causes bekend kan de planner gerichte fix-plannen maken. De `--gaps` flag vertelt GSD: maak geen volledig nieuw plan voor de fase, maar maak alleen plannen voor de geïdentificeerde gaps.

```
/gsd:plan-phase 3 --gaps
```

De planner leest UAT.md (inclusief de diagnose-resultaten) en maakt voor elke gap een gericht fix-plan. Geen nieuwe features, geen herwerking — alleen wat nodig is om de gaps te dichten.

**Verwachte output — gap-plannen aangemaakt:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► GAP CLOSURE PLANS READY ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Phase 3: Gap Closure**

| Plan  | Gap                                     | Aanpak                          |
|-------|-----------------------------------------|---------------------------------|
| 03-04 | Reacties verschijnen pas na page reload | Fix useEffect dependency array  |
| 03-05 | Delete-knop zonder auth header          | Voeg Authorization header toe   |

2 gap closure plans | Plan checker: ✓

### ▶ Next Up

/gsd:execute-phase 3 --gaps-only
```

De gap-plannen zijn genummerd als vervolgplannen van de fase (03-04, 03-05) en bevatten exacte taken met de root cause als context.

---

### Stap 4: Execute-phase --gaps-only — alleen de fixes uitvoeren

Nu de fix-plannen klaar zijn, voer je ze uit. De `--gaps-only` flag zorgt dat GSD alleen de gap-closure plannen uitvoert en de al-voltooide plannen van de fase overslaat.

```
/gsd:execute-phase 3 --gaps-only
```

GSD spawnt executor-agents voor alleen de gap-plans. De rest van fase 3 blijft onaangeroerd.

**Verwachte output — gap-executie voltooid:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► GAP CLOSURE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

2 gap plans executed | 4 commits | 2 files modified

### ▶ Next Up

/gsd:verify-work 3
```

---

### Stap 5: Opnieuw verifiëren

Na de fixes verifieer je opnieuw. Dezelfde cyclus, maar nu verwacht je groene resultaten.

```
/gsd:verify-work 3
```

**Verwachte output — alles groen:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFICATION COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Requirement | Status | Notes |
|-------------|--------|-------|
| [REQ-07]    | ✓      | Reacties nu direct zichtbaar |
| [REQ-09]    | ✓      | Auth header aanwezig       |

All requirements verified ✓

### ▶ Next Up

/gsd:progress
```

---

### De /gsd:debug variant — directe debugging die /clear overleeft

Er is een alternatief voor de bovenstaande stroom: `/gsd:debug` is bedoeld voor situaties waar je een concrete bug hebt en direct wilt debuggen, buiten de UAT-flow om.

```
/gsd:debug "reacties verschijnen pas na page reload na submitten"
```

Het verschil met de diagnose-issues stroom:

| Aspect | `/gsd:diagnose-issues` | `/gsd:debug "beschrijving"` |
|--------|------------------------|------------------------------|
| Input | Gaps uit UAT.md | Jouw beschrijving in tekst |
| Gebruik | Na verify-work, gestructureerde flow | Directe debugging, ad hoc |
| Overleeft /clear | Nee — gebonden aan context | Ja — beschrijving in commando |
| Parallel | Per gap een agent | Meerdere hypothese-agents parallel |

`/gsd:debug` is met name handig als je midden in een debug-sessie zit en de context kwijt bent (na `/clear`), of als je een probleem hebt dat buiten de formele verify-work flow valt.

---

### Variaties en randgevallen

#### Diagnose-issues vindt geen oorzaak

Soms lukt het een debug-agent niet de root cause te vinden. Je ziet dan:

```
### INVESTIGATION INCONCLUSIVE

Gap: [beschrijving]
Status: needs manual review
Remaining possibilities:
  - [mogelijkheid 1]
  - [mogelijkheid 2]
```

GSD markeert de gap als "needs manual review" en gaat door met de andere gaps. De inconclusive gap belandt in het gap-closure plan met de annotatie dat je handmatig moet kijken. Je kunt dan `/gsd:debug "meer specifieke beschrijving"` gebruiken voor een diepere analyse.

#### Gaps blijven bestaan na --gaps-only

Als na execute-phase --gaps-only de verify-work nog steeds gaps vindt, zijn er twee opties:

1. **Herhaal de cyclus** — voer opnieuw `diagnose-issues` → `plan-phase --gaps` → `execute-phase --gaps-only` uit. GSD detecteert de nieuwe gaps en maakt nieuwe fix-plannen.

2. **Directe debug** — bij hardnekkige gaps is `/gsd:debug "exacte beschrijving"` effectiever. Dit spawnt meerdere parallel-hypothese-agents die dieper graven dan de UAT-gedreven diagnose.

**Escalatie na 3 pogingen:** Als de gap-closure cyclus drie keer mislukt voor hetzelfde probleem, is er waarschijnlijk iets fundamenteels mis. Dit is het moment voor handmatig onderzoek: lees de relevante code zelf, gebruik het `Debug sessions: .planning/debug/` archief als startpunt, en overweeg of de root cause architectureel is (een nieuw patroon, een ander framework, een andere aanpak).

#### Alle diagnose-agents mislukken

Als alle debug-agents terugkomen met inconclusive resultaten, is er mogelijk iets systemisch mis (rechtenprobleem, git-state, build-configuratie). GSD rapporteert dit en valt terug op `plan-phase --gaps` zonder root causes — minder precies, maar wel uitvoerbaar. Alternatief: `/gsd:health` voor een structuurcheck van het project.

---

### Zie ook

- greenfield-walkthrough.md — Stap 4 beschrijft de verify-work stap en hoe de gap-herstelcyclus automatisch start
- ../02-commandos/commando-referentie.md — Referentiedocumentatie voor `diagnose-issues`, `plan-phase`, `execute-phase`, `verify-work`
- ../recepten/vastgelopen-fase.md — Beknopte checklist-versie van deze walkthrough


---
> **Recept** — Beknopte stap-voor-stap versie van bovenstaande walkthrough.

**Wanneer:** Als een fase niet werkt na execute-phase, of als verify-work herhaaldelijk gaps vindt.

---

1. `/gsd:verify-work N` — identificeer precies welke requirements falen
2. `/gsd:diagnose-issues` — GSD spawnt parallelle debug-agents per gap om de root cause te vinden
3. `/gsd:plan-phase N --gaps` — maak gerichte fix-plannen op basis van de diagnose
4. `/gsd:execute-phase N --gaps-only` — voer alleen de fix-plannen uit
5. `/gsd:verify-work N` — controleer opnieuw

**Als nog steeds kapot:**
6. `/gsd:debug "beschrijf het probleem"` — diepere analyse met parallelle hypothese-agents

**Escalatie:** Na 3 mislukte pogingen voor hetzelfde gap: stop de cyclus, lees `.planning/debug/` voor de sessie-logs, onderzoek handmatig. Herhalen van dezelfde aanpak bij dezelfde fout is niet zinvol.

---

**Zie ook:** ../04-software/debug-scenario.md voor de uitgewerkte walkthrough met verwachte outputs bij elke stap.



---


## Quick Tasks Walkthrough


> Walkthrough voor kleine, ad-hoc taken: snelle fixes, utility functions, kleinere refactorings.
> Te klein voor een volledige fase, maar groot genoeg dat je wil dat het goed gaat.
>
> Zie ../02-commandos/commando-referentie.md#gsdquick voor de volledige commando-referentie.

---

### Scenario

Je bent midden in een project en wil snel iets kleins toevoegen: een date formatter utility, een bugfix in een specifieke functie, een linting-regel aanpassen. Te klein om er een hele fase voor te starten. Maar je wil wel dat het netjes gaat — atomische commit, STATE.md bijgewerkt, geen rommelige half-afgewerkte code.

Dat is `/gsd:quick`.

---

### Wanneer quick vs een volledige fase

De vuistregel: **minder dan 30 minuten werk = quick**. Meer dan dat = een fase.

Concreter:

| Quick | Fase |
|-------|------|
| Een utility function toevoegen | Een nieuw subsysteem bouwen |
| Een specifieke bug fixen | Een feature van begin tot eind |
| Naamgeving refactoren in één bestand | Architectuurwijziging die meerdere bestanden raakt |
| Een test toevoegen voor een bestaande functie | Test-infrastructuur opzetten |
| Config aanpassen | Integratie met een externe service |

Bij twijfel: als de taak meerdere samenhangende bestanden raakt en je het risico loopt dat je halverwege vastloopt, gebruik dan een fase. Quick tasks zijn voor taken die in één doorloop klaar zijn.

---

### De vier varianten

#### Variant A: `/gsd:quick "beschrijving"` — direct uitvoeren

De basisvariant. GSD maakt een plan, voert het uit, commit het resultaat. Geen vragen, geen discussie.

```
/gsd:quick "voeg formatDate utility toe aan utils/date.ts"
```

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► QUICK TASK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Creating quick task 001: voeg formatDate utility toe aan utils/date.ts
Directory: .planning/quick/001-voeg-formatdate-utility-toe

[Planner en executor werken...]

---

GSD > QUICK TASK COMPLETE

Quick Task 001: voeg formatDate utility toe aan utils/date.ts

Summary: .planning/quick/001-voeg-formatdate-utility-toe/001-SUMMARY.md
Commit: a3f8c12

---

Ready for next task: /gsd:quick
```

**Wanneer te gebruiken:** Je weet precies wat je wilt. De taak is helder afgebakend. Je wil geen vragen, alleen uitvoering.

---

#### Variant B: `/gsd:quick --discuss "beschrijving"` — met korte discussie

GSD identificeert 2-4 "grijze gebieden" in de taak — implementatiebeslissingen die de uitkomst beinvloeden — en stelt gerichte vragen voordat het plan gemaakt wordt. De antwoorden worden vastgelegd als "locked decisions" die de planner verplicht moet volgen.

```
/gsd:quick --discuss "voeg error handling toe aan de API client"
```

**Verwachte output — discussiefase:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► QUICK TASK (DISCUSS)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Discussion phase enabled — surfacing gray areas before planning

Surfacing gray areas for: voeg error handling toe aan de API client
```

GSD presenteert een meerkeuze-vraag met de gevonden grijze gebieden:

```
Which areas need clarification before planning?

  ◉ Retry-gedrag — hoe vaak en met welke backoff-strategie?
  ◉ Error types — custom Error classes of generieke Error?
  ◉ Logging — alleen console.error of ook naar een error-tracking service?
  ○ All clear — Skip discussion — I know what I want
```

Per geselecteerd gebied volgt een gerichte vervolgvraag met concrete keuzes. Na de discussie schrijft GSD een CONTEXT.md en gaat verder met plannen en uitvoeren.

**Wanneer te gebruiken:** Je wil richting meegeven over hoe de taak uitgevoerd wordt, of je bent niet zeker over de implementatie-aanpak. De discussie duurt 1-3 uitwisselingen en voorkomt dat de executor de verkeerde keuze maakt.

---

#### Variant C: `/gsd:quick --full "beschrijving"` — met plan-check en verificatie

GSD voegt twee kwaliteitsstappen toe: een plan-checker die het plan verifieert voordat het uitgevoerd wordt, en een verifier die na uitvoering controleert of het doel bereikt is.

```
/gsd:quick --full "refactor de authenticatie middleware naar een apart bestand"
```

**Verwachte output — plan-check:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► QUICK TASK (FULL MODE)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Plan checking + verification enabled

[Planner maakt plan...]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► CHECKING PLAN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Spawning plan checker...
### VERIFICATION PASSED
```

Na uitvoering volgt verificatie:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFYING RESULTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Spawning verifier...

---

GSD > QUICK TASK COMPLETE (FULL MODE)

Quick Task 002: refactor de authenticatie middleware naar een apart bestand

Summary: .planning/quick/002-refactor-auth-middleware/002-SUMMARY.md
Verification: .planning/quick/002-refactor-auth-middleware/002-VERIFICATION.md (Verified)
Commit: b7e2a45

---
```

De verificatiestatus (`Verified`, `Needs Review`, of `Gaps`) verschijnt in zowel de output als in STATE.md.

**Wanneer te gebruiken:** De kwaliteit van de uitkomst telt. Refactorings die bestaand gedrag moeten preserveren, wijzigingen in kritische paden, of taken waarbij je zeker wil zijn dat de uitvoering het doel raakt.

---

#### Variant D: `/gsd:quick --discuss --full "beschrijving"` — maximale controle

Combineert discussie, plan-check en verificatie. De meest uitgebreide quick-modus.

```
/gsd:quick --discuss --full "migreer de database-queries naar een repository pattern"
```

**Verwachte output — gecombineerde banner:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► QUICK TASK (DISCUSS + FULL)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Discussion + plan checking + verification enabled
```

Volgorde: discussie → CONTEXT.md → plan (honoreert locked decisions) → plan-check → uitvoering → verificatie.

**Wanneer te gebruiken:** De taak grenst aan "fase"-territory (maar is nog net klein genoeg voor quick), of je wil maximale controle over de uitkomst zonder de overhead van een volledige fase-cyclus.

---

### Concrete voorbeelden

**Eenvoudig — direct uitvoeren:**
```
/gsd:quick "voeg TypeScript strict mode toe aan tsconfig.json"
/gsd:quick "fix de broken import in src/components/Header.tsx"
/gsd:quick "voeg .env.example toe met alle vereiste environment variables"
```

**Met discussie — aanpak bepalen:**
```
/gsd:quick --discuss "voeg pagination toe aan de gebruikerslijst"
/gsd:quick --discuss "implementeer rate limiting op de publieke API endpoints"
```

**Met verificatie — kwaliteit garanderen:**
```
/gsd:quick --full "extraheer de email-validatie naar een gedeelde validator"
/gsd:quick --full "refactor de date utilities naar een eigen module"
```

**Gecombineerd — kleine maar kritische wijziging:**
```
/gsd:quick --discuss --full "wijzig de session timeout logica"
```

---

### Wat GSD bijhoudt

Elke quick task wordt geregistreerd in STATE.md onder een "Quick Tasks Completed" tabel:

```
#### Quick Tasks Completed

| # | Description | Date | Commit | Directory |
|---|-------------|------|--------|-----------|
| 001 | voeg formatDate utility toe | 2026-03-16 | a3f8c12 | [001-voeg-...](./quick/001-voeg-.../) |
| 002 | refactor auth middleware | 2026-03-16 | b7e2a45 | [002-refact...](./quick/002-refact.../) |
```

Bij `--full` modus bevat de tabel een extra Status kolom (`Verified`, `Needs Review`, of `Gaps`).

De bestanden staan in `.planning/quick/NNN-slug/` — plan, summary, en optioneel context en verification.

---

### Zie ook

- ../02-commandos/commando-referentie.md#gsdquick — volledige referentiedocumentatie voor /gsd:quick
- greenfield-walkthrough.md — wanneer de taak groot genoeg is voor een volledige fase



---


## TDD Patronen in GSD


> Test-Driven Development via GSD: wanneer TDD toepassen, hoe de RED-GREEN-REFACTOR cyclus werkt, en hoe validate-phase de Nyquist-compliance controleert.

---

### Wat is TDD in GSD

GSD ondersteunt Test-Driven Development via twee mechanismen:

**1. Dedicated TDD plans** (`type: tdd`) — Een volledig plan gewijd aan één feature. Het plan doorloopt de volledige RED → GREEN → REFACTOR cyclus en produceert 2-3 atomic commits. Dit is de standaard aanpak voor features waar TDD de meeste waarde levert.

**2. Task-level TDD** (`tdd="true"`) — In reguliere plans kunnen individuele taken als TDD-taak worden gemarkeerd. De executor voert dan de RED-GREEN-REFACTOR cyclus uit voor die specifieke taak, in dezelfde context als de omringende taken.

Het kernprincipe van TDD in GSD is hetzelfde als buiten GSD: gedrag beschrijven vóór implementeren dwingt tot beter interface-design en produceert code die van nature testbaar is.

---

### Wanneer TDD — de heuristic

Eén vraag bepaalt of TDD zinvol is:

> **Kun je `expect(fn(input)).toBe(output)` schrijven voor de implementatie bestaat?**
>
> → Ja: gebruik TDD
> → Nee: standaard plan, voeg tests toe na implementatie

**TDD kandidaten:**

- Business logic met gedefinieerde inputs en outputs
- API endpoints met request/response contracts
- Data transformaties, parsing, formattering
- Validatieregels en constraints
- Algoritmen met testbaar gedrag
- State machines en workflows
- Utility-functies met duidelijke specificaties

**Geen TDD:**

- UI layout, styling, visuele componenten
- Configuratie-aanpassingen
- Glue code die bestaande componenten verbindt
- Eenmalige scripts en migraties
- Simpele CRUD zonder business logic
- Exploratieve prototyping

De grens zit bij of het gedrag volledig specificeerbaar is vóór implementatie. Een `formatDate(date, locale)`-functie is dat: je weet precies wat je invoert en wat je terugkrijgt. Een login-scherm met responsief layout is dat niet.

---

### validate-phase — Nyquist-compliance na executie

`/gsd:validate-phase N` is het commando waarmee je controleert of een uitgevoerde fase voldoende test-coverage heeft. Het staat los van de TDD-cyclus zelf — het is een audit-instrument voor nadat de executie klaar is.

```
/gsd:validate-phase 3
```

**Wat validate-phase controleert:**

validate-phase leest alle PLAN.md en SUMMARY.md bestanden van de fase, bouwt een requirement-to-task map, en scant de codebase naar testbestanden. Per requirement classificeert het:

| Status | Criteria |
|--------|----------|
| COVERED | Test bestaat, targets het gedrag, runt groen |
| PARTIAL | Test bestaat, maar slaagt niet of is onvolledig |
| MISSING | Geen test gevonden |

**De Nyquist-regel** — dit is het criterium dat validate-phase afdwingt: elke requirement die via een geautomatiseerd verify-commando gedekt kan worden, moet ook via zo'n commando gedekt zijn. Requirements die fundamenteel niet automatisch te testen zijn (UI-layout, gebruikerservaring) worden als `manual-only` gemarkeerd.

**Verwachte output — gaps aanwezig:**

```
GSD > VALIDATE PHASE 3: [Naam]

Gap Analysis:

| Task    | Requirement | Status  | Suggestie                              |
|---------|-------------|---------|----------------------------------------|
| 03-01   | AUTH-04     | MISSING | tests/auth/token-refresh.test.ts       |
| 03-02   | DATA-02     | PARTIAL | src/utils/parser.test.ts (2 cases missen) |

Options:
1. Fix all gaps (spawns gsd-nyquist-auditor)
2. Skip — mark manual-only
3. Cancel
```

Als je "Fix all gaps" kiest, spawnt GSD een `gsd-nyquist-auditor` agent die de ontbrekende tests schrijft op basis van de PLAN.md behavior-beschrijvingen.

**Wanneer validate-phase gebruiken:**

- Na een fase met veel business logic om compliance te controleren
- Vóór `audit-milestone` als je zeker wilt zijn dat alles gedekt is
- Als tdd-plannen aanwezig waren maar je wil verifiëren dat de tests correct zijn

validate-phase vereist dat de fase al uitgevoerd is. Bij een fase die nog niet geëxecuteerd is geeft het: "Phase N not executed. Run /gsd:execute-phase N first."

Zie ../02-commandos/commando-referentie.md voor de volledige validate-phase documentatie.

---

### De RED-GREEN-REFACTOR cyclus in GSD

Een TDD plan heeft een vaste structuur. Het frontmatter markeert het als `type: tdd`. Het bevat een `<feature>` blok met een `<behavior>` sectie (wat het plan moet testen) en een `<implementation>` sectie (hoe te implementeren als tests slagen).

```yaml
---
phase: 03-auth
plan: 02
type: tdd
---
```

De executor voert de drie fasen sequentieel uit:

#### RED — schrijf de falende test

De executor leest de `<behavior>` sectie van het plan en vertaalt die naar een test. De test beschrijft het verwachte gedrag; de implementatie bestaat nog niet.

```
test(03-02): add failing test for email validation

- Tests valid email formats accepted
- Tests invalid formats rejected
- Tests empty input handling
```

De test **moet** falen. Als de test slaagt in de RED-fase, is er iets mis: de feature bestaat al, of de test test niet wat het zou moeten testen. De executor onderzoekt dit en corrigeert vóór verder te gaan.

#### GREEN — minimale implementatie

Nu schrijft de executor de minimale code om de test te laten slagen. Geen optimalisaties, geen extra features — alleen wat de test vraagt.

```
feat(03-02): implement email validation

- Regex pattern matches RFC 5322
- Returns boolean for validity
- Handles edge cases (empty, null)
```

De test **moet** slagen. Als hij dat niet doet, itereert de executor op de implementatie tot hij groen is. Doorgaan naar REFACTOR zonder groene test is niet toegestaan.

#### REFACTOR — opschonen

Als de test groen is, kijkt de executor of er opschoning mogelijk is zonder gedrag te wijzigen. Geen refactorcommit als er niets te verbeteren valt.

```
refactor(03-02): extract regex to constant (optioneel)

- Moved pattern to EMAIL_REGEX constant
- No behavior changes
- Tests still pass
```

Na elke refactoreeriteratie moeten de tests opnieuw slagen. Als dat niet het geval is, wordt de refactoring teruggedraaid.

#### Commit-patroon

Een TDD plan produceert 2 of 3 atomic commits:

```
test({fase}-{plan}):    add failing test for [feature]    ← RED
feat({fase}-{plan}):    implement [feature]               ← GREEN
refactor({fase}-{plan}): clean up [feature]               ← REFACTOR (optioneel)
```

Dit staat tegenover standaard plans die 1 commit per taak produceren. Het TDD-patroon maakt de git-history leesbaar als discipline-bewijs: je ziet precies wanneer de test werd geschreven, wanneer het groen werd, en wanneer het opgeschoond werd.

---

### Concreet voorbeeld — TDD plan voor een utility

Stel: fase 3 vereist een `formatPrice(amount, currency)` utility die bedragen formatteert voor weergave.

**Het TDD plan (03-03-PLAN.md, vereenvoudigd):**

```markdown
---
phase: 03-utilities
plan: 03
type: tdd
---

<feature>
  <name>formatPrice utility</name>
  <files>src/utils/format-price.ts, src/utils/format-price.test.ts</files>
  <behavior>
    formatPrice(1234.5, "EUR") → "€ 1.234,50"
    formatPrice(0, "USD")     → "$ 0,00"
    formatPrice(-50, "EUR")   → "€ -50,00"
    formatPrice(null, "EUR")  → throws TypeError
  </behavior>
  <implementation>
    Gebruik Intl.NumberFormat met de juiste locale-instellingen.
    Gooi TypeError bij null of undefined input.
  </implementation>
</feature>

<verification>
npm test -- src/utils/format-price.test.ts
</verification>
```

**RED fase** — de test wordt geschreven op basis van `<behavior>`:

```typescript
// src/utils/format-price.test.ts
describe('formatPrice', () => {
  it('formats EUR amounts with comma notation', () => {
    expect(formatPrice(1234.5, 'EUR')).toBe('€ 1.234,50')
  })

  it('formats zero correctly', () => {
    expect(formatPrice(0, 'USD')).toBe('$ 0,00')
  })

  it('formats negative amounts', () => {
    expect(formatPrice(-50, 'EUR')).toBe('€ -50,00')
  })

  it('throws TypeError for null input', () => {
    expect(() => formatPrice(null, 'EUR')).toThrow(TypeError)
  })
})
```

Test runt → mislukt (formatPrice bestaat niet) → commit `test(03-03): add failing test for formatPrice`.

**GREEN fase** — minimale implementatie:

```typescript
// src/utils/format-price.ts
export function formatPrice(amount: number | null, currency: string): string {
  if (amount === null || amount === undefined) {
    throw new TypeError('amount must be a number')
  }
  return new Intl.NumberFormat('nl-NL', {
    style: 'currency',
    currency,
  }).format(amount)
}
```

Test runt → slaagt → commit `feat(03-03): implement formatPrice utility`.

**REFACTOR fase** — de implementatie is al redelijk schoon. Eventueel: extracteer de locale-configuratie als constante. Tests blijven slagen → commit `refactor(03-03): extract locale config to constant` (of overgeslagen als onnodig).

---

### Test-kwaliteit — wat goede tests onderscheidt

Goede TDD-tests in GSD testen gedrag, niet implementatie:

| Goed | Slecht |
|------|--------|
| `expect(result).toBe('€ 1.234,50')` | `expect(Intl.NumberFormat).toHaveBeenCalledWith(...)` |
| Aparte test per edge case | Één test met 10 assertions |
| `'should reject null input'` | `'test1'` of `'handles error'` |
| Test public API | Mock interne state of private methods |

Tests die internals moken overleven refactoring niet — en dat ondermijnt het doel van TDD. Elke test moet slagen na een refactoring die het gedrag niet wijzigt.

---

### Zie ook

- ../02-commandos/commando-referentie.md — Referentiedocumentatie voor `validate-phase`
- greenfield-walkthrough.md — De volledige lifecycle waar TDD plans deel van uitmaken
- debug-scenario.md — Wat te doen als tests na implementatie falen



---

# Deel 5: Niet-Software Toepassingen

---

## Het Output-Agnostisch Principe


> GSD structureert elk creatief en analytisch proces. De output hoeft geen code te zijn.
> Dit is de inleidingspagina voor alle niet-software toepassingen.

---

### Kernidee

GSD organiseert werk in milestones, fasen, plannen en taken. Elk domein waarin structuur en kwaliteitscontrole waarde toevoegen, past in GSD — niet alleen softwareontwikkeling.

De naam "Get Shit Done" komt uit de softwarewereld, maar de architectuur is generiek. Een fase is een afgebakende werkeenheid. Een plan is een reeks taken. Een agent voert het plan uit. Een verifier controleert het resultaat. Niets van dit alles vereist dat de output code is.

Wat wel vereist is: dat je weet wat je maakt, voor wie, en wanneer het klaar is. GSD vertaalt dat naar REQUIREMENTS.md, ROADMAP.md, en PLAN.md — drie bestanden die voor een boek net zo goed werken als voor een webapp.

---

### De output-agnostische mapping tabel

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

### Hoe de GSD-levenscyclus werkt in elk domein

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

### CLAUDE.md als kwaliteitsgate per domein

Elk GSD-project heeft een CLAUDE.md — een instructiebestand dat door elke agent gelezen wordt. Dit is het moment waar domein-specifieke kwaliteitsregels automatisch worden afgedwongen.

Voor software bevat CLAUDE.md al regels als "geen hardcoded secrets", "alle endpoints hebben authenticatie", "gebruik TypeScript strict mode". Voor andere domeinen kun je equivalente gates definiëren.

Concreet voorbeeld: voor wetenschappelijk onderzoek kun je in CLAUDE.md schrijven "STOP als een conclusie niet onderbouwd wordt met data" of "VERIFIEER elke referentie voordat je hem opneemt". De agent leest dit voor elke taak en dwingt het af — zonder dat de gebruiker eraan hoeft te denken. Dit patroon wordt volledig uitgewerkt in wetenschappelijk-onderzoek.md.

---

### De grens van GSD's rol

GSD organiseert het proces; GSD schrijft niet je boek. Dit onderscheid is cruciaal.

Wat GSD doet: de structuur bewaken (zijn alle hoofdstukken gepland?), de voortgang bijhouden (fase 2 van 4 compleet), kwaliteitsgates afdwingen (is de inhoud geverifieerd?), en agents coördineren.

Wat de gebruiker doet: de inhoudelijke visie bepalen. Wat is de kernboodschap van het boek? Welke onderzoeksvraag staat centraal? Welke tone of voice? Dit is niet delegeerbaar aan GSD — dat is jouw domeinkennis.

Claude kan helpen bij het schrijven, maar de richting is altijd van de gebruiker. GSD zorgt dat die richting wordt vastgelegd in requirements, bewaakt in plannen, en geverifieerd in elke fase.

---

### Zie ook

**NSW-walkthroughs (elk scenario uitgewerkt):**
- boek-schrijven.md — het ankerscenario: non-fictieboek van outline naar manuscript
- contentstrategie.md — redactionele kalender en tone of voice via GSD fasen
- businessplan.md — businessplan en investeerdersdeck via GSD structuur
- juridische-documentatie.md — structuur en nauwkeurigheid in juridische rapportages
- wetenschappelijk-onderzoek.md — drie harde kwaliteitsgates als CLAUDE.md regels
- creatief-strategisch.md — elk creatief of strategisch domein waar structuur waarde toevoegt

**Technische architectuur:**
- ../01-architectuur/command-flow.md — hoe GSD-commando's werken van invoer tot output
- ../02-commandos/commando-referentie.md — alle commando's met parameters en voorbeelden



---


## Boek Schrijven via GSD


> Ankerscenario voor niet-software toepassingen.
> Toont de volledige GSD-levenscyclus toegepast op het schrijven van een non-fictieboek.

Zie output-agnostisch-principe.md voor de mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt die mapping concreet uit voor het schrijven van een boek.

---

### Scenario

Je wilt een non-fictieboek schrijven over een onderwerp dat je goed kent — stel: een praktische gids over metabole gezondheid voor mensen zonder medische achtergrond. Je hebt een idee en een paar pagina's losse aantekeningen, maar geen structuur, geen hoofdstukindeling, en geen idee hoe je van hier naar een afgerond manuscript komt.

GSD organiseert het schrijfproces. Het bepaalt niet de inhoud — dat doe jij — maar het zorgt dat de structuur klopt, dat elk hoofdstuk gepland is voordat je schrijft, dat je voortgang bijhoudt, en dat het eindresultaat voldoet aan wat je aan het begin hebt beloofd.

---

### De mapping: GSD-begrippen vertaald naar het boek

Voordat je begint, is het nuttig om te weten hoe GSD-begrippen zich vertalen naar een schrijfproject. De volledige mapping staat in output-agnostisch-principe.md. De boek-specifieke kolom:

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

### Stap 1: Project initialiseren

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

### Stap 2: Eerste fase plannen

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

### Stap 3: Eerste fase uitvoeren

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

### Stap 4: Het werk verifiëren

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

### Stap 5: Herhaal voor elke fase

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

### Stap 6: Milestone afsluiten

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

### Variaties en randgevallen

#### Je hebt al een gedetailleerde outline

Gebruik `--prd` bij `new-project` en geef je outline-bestand mee. GSD leidt requirements en roadmap direct af uit de outline. Hoe gedetailleerder de outline, hoe gerichter de plannen die worden aangemaakt.

```
/gsd:new-project --prd outline.md
```

#### Een hoofdstuk lukt niet naar wens

Na `verify-work` rapporteert GSD specifieke gaps. Je kunt:

1. De gaps zelf repareren en opnieuw verifiëren
2. `plan-phase N --gaps` laten draaien om alleen de gaps opnieuw te plannen
3. `execute-phase N --gaps-only` draaien om alleen de gerapporteerde problemen te fixen

#### Je wilt de structuur tussendoor aanpassen

Een extra hoofdstuk toevoegen na fase 1? Gebruik `discuss-phase` om de nieuwe richting vast te leggen, dan `plan-phase` opnieuw. GSD houdt de requirements en roadmap consistent.

#### Je werkt aan een co-auteurschap

GSD is project-lokaal — één project per directory. Voor co-auteurschap kan elke auteur op zijn eigen branch werken en via git samenvoegen. GSD houdt voortgang bij per branch.

---

### Wat GSD doet en wat jij doet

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

### Zie ook

- output-agnostisch-principe.md — de volledige mapping tabel en het principe uitgelegd
- ../recepten/boek-schrijven.md — de beknopte procedure voor als je het principe al kent
- ../01-architectuur/command-flow.md — hoe GSD commando's intern werken
- ../02-commandos/commando-referentie.md — alle commando's met parameters en voorbeelden


---
> **Recept** — Beknopte stap-voor-stap versie van bovenstaande walkthrough.

**Wanneer:** Bij het schrijven van een non-fictieboek via GSD milestones.

**Voorbereiding:** Heb je al een outline of notities? Gebruik `--prd outline.md` bij stap 1.

---

### Stappen

1. `/gsd:new-project` — beschrijf je boek, doelgroep, kernboodschap, en wat manuscript v1 is
2. `/gsd:discuss-phase 1` — leg uit wat het eerste hoofdstukcluster moet bevatten (toon, structuur, constraints)
3. `/gsd:plan-phase 1` — GSD maakt schrijfplan per sectie/hoofdstuk
4. `/gsd:execute-phase 1` — agents schrijven de secties op basis van het plan
5. `/gsd:verify-work 1` — review: inhoud correct? toon consistent? aansluiting op outline?
6. Herhaal stappen 2-5 voor elk volgend hoofdstukcluster
7. `/gsd:audit-milestone` — zijn alle hoofdstukken geschreven en requirements gedekt?
8. `/gsd:complete-milestone` — manuscript v1 afsluiten

---

### Mapping geheugensteun

| GSD begrip | Boek equivalent |
|------------|-----------------|
| Fase | Hoofdstukcluster |
| Test/verify | Peer review |
| Deploy | Publicatie |

---

### Zie ook

boek-schrijven.md — volledige walkthrough voor uitleg bij elke stap, STATE.md snapshots, en variaties (--prd, gaps, co-auteurschap).



---


## Wetenschappelijk Onderzoek via GSD


> Het krachtigste niet-software patroon: automatische kwaliteitscontrole via CLAUDE.md.
> Drie harde gates dwingen data-integriteit, referentie-verificatie en conclusie-validatie af — zonder dat je er zelf aan hoeft te denken.

Zie output-agnostisch-principe.md voor de mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt dat principe concreet uit voor wetenschappelijk onderzoek, met een mechanisme dat nergens anders in de GSD-documentatie staat: CLAUDE.md als automatische kwaliteitsgate.

---

### Scenario

Je wilt een wetenschappelijk paper schrijven. De levenscyclus is bekend: hypothese formuleren, literatuur doorzoeken, data verzamelen, analyseren, conclusies trekken, schrijven, indienen. Het probleem is niet de structuur — dat weet je al. Het probleem is kwaliteitscontrole op schaal.

Wanneer meerdere agents samen aan een paper werken, sluipt er van alles in: niet-bestaande referenties, conclusies die verder gaan dan de data toelaat, kwantitatieve claims zonder vermelding van n. In software los je dit op met tests en linting. In wetenschap heb je iets anders nodig: regels die elke agent leest voordat hij iets doet.

Dat is precies wat CLAUDE.md is.

---

### De domein-mapping

| GSD concept | Wetenschappelijk paper |
|-------------|----------------------|
| Fase | Onderzoeksfase (literatuur, data, analyse, schrijven) |
| Plan | Subsectie (methode, resultaten, discussie, inleiding) |
| Commit | Data snapshot of draft-versie |
| Test | Data-integriteitscheck + referentie-verificatie |
| Deploy | Indiening bij journal of preprint server |
| Milestone | Paper v1 compleet (klaar voor indiening) |

---

### De drie harde gates

Dit is het kernstuk van dit scenario — en het meest unieke deel van het hele naslagwerk.

De drie gates zijn instructies aan Claude. Niet aan jou. Ze staan in CLAUDE.md en worden gelezen door elke agent die GSD spawnt: de researcher, de executor, de verifier. Je hoeft er niet aan te denken; de gates zijn automatisch actief zodra ze in CLAUDE.md staan.

---

#### Gate 1 — Data Integriteit

**Waarom deze gate bestaat:** Conclusies zijn alleen zo goed als de data die ze onderbouwt. Als ruwe data niet beschikbaar is als bestand, bestaat het niet. Als resultaten niet reproduceerbaar zijn, zijn ze niet verifieerbaar. Gate 1 dwingt af dat agents stoppen en opheldering vragen voordat ze conclusies trekken.

**Copy-paste dit blok naar je CLAUDE.md:**

```markdown
### Wetenschappelijke Data Integriteit

Voordat je conclusies trekt uit data:
- STOP als ruwe data niet beschikbaar is als bestand (JSON/CSV/tsv) — vraag het op
- STOP als resultaten niet reproduceerbaar zijn — documenteer hoe ze gegenereerd zijn
- VERMELD altijd n en de bijbehorende beperkingen bij kwantitatieve claims
```

**Hoe het werkt:** Elke executor-agent leest CLAUDE.md als onderdeel van zijn context (via `files_to_read` in de execute-phase workflow). Als een agent een conclusie wil schrijven op basis van data die niet als bestand beschikbaar is, raakt hij de STOP-instructie. De agent stopt, rapporteert wat ontbreekt, en vraagt het op — in plaats van door te gaan met onzekere data.

---

#### Gate 2 — Referentie Verificatie

**Waarom deze gate bestaat:** Ghost references zijn een structureel probleem wanneer agents uit trainingsdata putten. Claude weet veel — maar trainingsdata is geen geverifieerde bibliografische bron. Gate 2 verbiedt het gebruik van trainingsdata als primaire bron voor wetenschappelijke claims en verplicht live verificatie via WebSearch.

**Copy-paste dit blok naar je CLAUDE.md:**

```markdown
### Referentie Verificatie

Bij elke wetenschappelijke claim met een bron:
- VERIFIEER elke referentie bestaat via WebSearch of Context7 voordat je hem opneemt
- MARKEER niet-geverifieerde claims met [ONBEVESTIGD] en noteer waarom
- GEBRUIK NOOIT trainingsdata als primaire bron voor wetenschappelijke feiten — verifieer altijd
- Ghost references zijn verboden: bibliografie bevat ALLEEN bronnen die in de tekst voorkomen
```

**Hoe het werkt:** Telkens als een agent een referentie wil opnemen, triggert de VERIFIEER-instructie. De agent doet een WebSearch op de titel of DOI, controleert of de bron bestaat en correct geattribueerd is, en neemt hem alleen op als hij geverifieerd is. Claims die niet geverifieerd kunnen worden, krijgen het label [ONBEVESTIGD] — zodat de lezer weet welke claims extra review nodig hebben.

---

#### Gate 3 — Conclusie Validatie

**Waarom deze gate bestaat:** Correlatie is geen causaliteit. Dit is het meest voorkomende kwaliteitsprobleem in wetenschappelijke communicatie, ook bij agents. Gate 3 dwingt af dat elke conclusie expliciet onderbouwd wordt door data, en dat het onderscheid correlatie/causaliteit benoemd wordt in de tekst.

**Copy-paste dit blok naar je CLAUDE.md:**

```markdown
### Conclusie Validatie

Voordat je conclusies formuleert:
- Toets elke conclusie: welke data onderbouwt dit precies?
- Onderscheid correlatie en causaliteit expliciet in de tekst
- Documenteer beperkingen van het onderzoek voor elke kwantitatieve claim
- Een onafhankelijke agent reviewt de conclusies — nooit self-review
```

**Hoe het werkt:** De "toets elke conclusie" instructie dwingt een agent om terug te verwijzen naar de data voordat hij een conclusie formuleert. De "nooit self-review" instructie zorgt dat de conclusie-sectie door een andere agent gereviewd wordt dan de schrijver — consistent met het vier-ogen principe in de GSD-architectuur.

---

### Waarom CLAUDE.md automatisch werkt

Dit mechanisme is de reden waarom dit scenario zo krachtig is — en waarom het anders werkt dan andere kwaliteitscontroles.

Elke keer dat GSD een agent spawnt via `execute-phase`, laadt de workflow een `files_to_read` lijst. CLAUDE.md staat altijd in deze lijst. Het is geen optionele context — het is verplichte instructielading. Dit betekent dat elke agent, bij elke taak, bij elke fase, de drie gates leest voordat hij aan het werk gaat.

Vergelijk dit met een alternatieve aanpak: gates als aparte verificatie-stap aan het einde. Dat werkt als correctie achteraf. CLAUDE.md-gates werken als preventie vooraf. Een agent die Gate 2 leest voordat hij een referentie opneemt, gaat de referentie verifiëren. Een agent die Gate 2 leest nadat hij al geschreven heeft, moet alles achteraf controleren.

Het principe is gelijk aan wat je al kent van software: lint-regels die draaien tijdens het typen zijn effectiever dan lint-regels die draaien bij de commit. De gate zit in de kritieke weg, niet aan het einde.

Voor meer over CLAUDE.md als stuurinstrument in GSD-agents: zie ../01-architectuur/hooks.md. Voor het principe achter domein-specifieke kwaliteitsregels in CLAUDE.md: zie output-agnostisch-principe.md.

---

### Volledige walkthrough: van hypothese tot paper

#### Stap 0: Kopieer de drie gates naar je CLAUDE.md

Voordat je GSD opstart, zet je de drie CLAUDE.md blokken in het CLAUDE.md-bestand in je projectdirectory. Als dat bestand niet bestaat, maak je het aan. Dit is de enige handmatige stap — daarna werken de gates automatisch.

```
## CLAUDE.md in je projectdirectory

### Wetenschappelijke Data Integriteit
[Gate 1 blok]

### Referentie Verificatie
[Gate 2 blok]

### Conclusie Validatie
[Gate 3 blok]
```

---

#### Stap 1: Project initialiseren

```
/gsd:new-project
```

GSD stelt je vragen over het onderzoek:

- **Wat is de onderzoeksvraag?** Formuleer je hypothese zo specifiek mogelijk.
- **Wat is de methode?** Literatuurstudie, experimenteel, observationeel, meta-analyse?
- **Wat is de verwachte output?** Paper, rapport, preprint, intern document?
- **Wanneer is het klaar?** Definieer paper v1: alle secties geschreven en intern geverifieerd.

GSD verwerkt de input en maakt REQUIREMENTS.md, ROADMAP.md en PROJECT.md aan. De requirements beschrijven wat het paper moet bevatten, niet software-features.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[Jouw onderzoekstitel]**

| Artifact       | Location                    |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**4 fasen** | **[N] requirements** | Ready to plan ✓
```

**Wat REQUIREMENTS.md er nu uitziet:**

Voor een paper zijn requirements geen software-features, maar inhoudelijke eisen:

```
REQ-01: Inleiding beschrijft de onderzoeksvraag en context
REQ-02: Literatuursectie dekt de relevante bestaande studies (min. 15 geverifieerde bronnen)
REQ-03: Methode-sectie is reproduceerbaar gedocumenteerd
REQ-04: Resultaten-sectie bevat ruwe data als bijlage (JSON/CSV)
REQ-05: Discussie onderscheidt expliciet correlatie van causaliteit
REQ-06: Conclusie is onderbouwd door data uit REQ-04
REQ-07: Bibliografie bevat alleen bronnen die in de tekst voorkomen
```

**Wat ROADMAP.md er nu uitziet:**

```
Fase 1: Literatuurstudie — bestaande kennis en theoretisch kader
Fase 2: Data en methode — verzameling, verwerking, documentatie
Fase 3: Analyse en resultaten — interpretatie, tabellen, figuren
Fase 4: Schrijven en afronding — paper schrijven, review, indiening
```

---

#### Stap 2: Literatuurstudie (Fase 1)

```
/gsd:discuss-phase 1
```

Leg je zoekcriteria en afbakening vast: welke databases, welke jaren, welke termen. GSD slaat dit op als locked decisions die de research-agent moet volgen.

```
/gsd:research-phase 1
```

GSD spawnt parallelle research-agents die literatuur verzamelen. **Gate 2 is al actief**: elke agent leest de Referentie Verificatie gate en verifieert elke gevonden bron via WebSearch voordat hij hem opneemt. Bronnen die niet geverifieerd kunnen worden, worden gemarkeerd als [ONBEVESTIGD].

```
/gsd:plan-phase 1
/gsd:execute-phase 1
```

De executor-agents schrijven de literatuursectie. Gate 2 zorgt dat de bibliografie alleen geverifieerde bronnen bevat.

```
/gsd:verify-work 1
```

De verifier controleert of alle requirements gedekt zijn. Gate 3 (Conclusie Validatie) is actief: als de literatuursectie al conclusies bevat, dwingt de gate af dat die conclusies onderbouwd zijn door de geciteerde bronnen.

---

#### Stap 3: Data en methode (Fase 2)

```
/gsd:discuss-phase 2
```

Leg de dataverzamelingsmethode vast: hoe wordt data gegenereerd, welk formaat, hoe wordt reproducibilitiet geborgd?

```
/gsd:plan-phase 2
/gsd:execute-phase 2
```

Gate 1 (Data Integriteit) is actief. Als een executor-agent data wil verwerken die niet als bestand beschikbaar is, stopt hij en vraagt hij om het bestand. Data-snapshots worden opgeslagen als JSON/CSV-bijlagen.

**Tussenstand — STATE.md na execute-phase 2:**

```
status: in_progress
stopped_at: Phase 2 complete — ready for verify
progress:
  total_phases: 4
  completed_phases: 2
  percent: 50
```

---

#### Stap 4: Analyse en resultaten (Fase 3)

```
/gsd:plan-phase 3
/gsd:execute-phase 3
```

Gate 1 zorgt dat kwantitatieve claims altijd n vermelden. Gate 3 dwingt af dat resultaten-secties correlatie en causaliteit expliciet benoemen. Als een agent schrijft "X veroorzaakt Y" op basis van observationele data, triggert de gate een correctie naar "X correleert met Y (r=..., n=...)".

---

#### Stap 5: Schrijven en afronding (Fase 4)

```
/gsd:discuss-phase 4
```

Leg de schrijfinstructies vast: tijdschrift, richtlijnen, doelgroep, toon.

```
/gsd:plan-phase 4
/gsd:execute-phase 4
```

De schrijf-agents produceren de volledige paper. Alle drie gates zijn actief:

- Gate 1: Data-claims zijn herleidbaar naar bijlagen
- Gate 2: Elke referentie in de tekst staat ook in de bibliografie, en omgekeerd
- Gate 3: De conclusie is onderbouwd, beperkingen zijn gedocumenteerd, een andere agent heeft gereviewd

```
/gsd:verify-work 4
```

De verifier controleert alle requirements. Bij gaps: `plan-phase 4 --gaps` → `execute-phase 4 --gaps-only`.

---

#### Stap 6: Milestone afsluiten

```
/gsd:audit-milestone
```

GSD controleert of alle requirements gedekt zijn: alle secties aanwezig, bibliografie compleet, data als bijlagen opgeslagen, conclusies onderbouwd.

```
/gsd:complete-milestone
```

Paper v1 is formeel afgesloten. GSD tagt het punt in git en schrijft een milestone-samenvatting.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Paper v1 — [Jouw onderzoekstitel]

[N]/[N] requirements gedekt
4/4 fasen compleet
Git tag: paper-v1
```

---

### Variaties

#### Systematische review

Bij een systematische review is de fasering anders: PRISMA-protocol als Fase 1, inclusie/exclusiecriteria als Fase 2, data-extractie als Fase 3, synthese en meta-analyse als Fase 4. De drie gates zijn identiek van toepassing — Gate 1 is extra kritisch omdat data-extractie reproduceerbaar gedocumenteerd moet zijn.

#### Experimenteel onderzoek

Bij experimenteel onderzoek voeg je een aparte data-fase toe voor de ruwe experimentdata. Gate 1 dwingt af dat alle metingen als CSV/JSON worden opgeslagen met een beschrijving van de meetmethode. Dit maakt het experiment reproduceerbaar zonder dat de lezer de agent hoeft te vertrouwen — het is in de bestanden.

#### Gebruik met bestaande data

Als je al een dataset hebt, gebruik dan `--prd` bij `new-project` met een beschrijving van de dataset en hypothese:

```
/gsd:new-project --prd research-brief.md
```

GSD slaat de interactieve vragenronde over en leidt de requirements en roadmap direct af uit je brief.

---

### Zie ook

- output-agnostisch-principe.md — het principe achter domein-specifieke mapping en CLAUDE.md als kwaliteitsgate
- ../recepten/wetenschappelijk-paper.md — de beknopte procedure voor als je de walkthrough al kent
- ../01-architectuur/hooks.md — CLAUDE.md als stuurinstrument en het SessionStart mechanisme
- ../02-commandos/commando-referentie.md — alle commando's met parameters en voorbeelden


---
> **Recept** — Beknopte stap-voor-stap versie van bovenstaande walkthrough.

**Wanneer:** Bij het schrijven van een wetenschappelijk paper via GSD, met automatische kwaliteitscontrole.

---

### Voorbereiding: kopieer de drie CLAUDE.md gates

Dit is stap 0 en de enige handmatige stap. Kopieer de drie gates naar het `CLAUDE.md`-bestand in je projectdirectory:

- **Gate 1 — Wetenschappelijke Data Integriteit** (STOP als data ontbreekt als bestand)
- **Gate 2 — Referentie Verificatie** (VERIFIEER elke bron via WebSearch, ghost references verboden)
- **Gate 3 — Conclusie Validatie** (onderbouwing verplicht, correlatie ≠ causaliteit, onafhankelijke review)

Volledige gate-teksten inclusief uitleg: wetenschappelijk-onderzoek.md

---

### Stappen

1. Kopieer de drie CLAUDE.md gates naar je `CLAUDE.md` (zie voorbereiding)
2. `/gsd:new-project` — beschrijf hypothese, methode, verwachte output (paper v1)
3. `/gsd:discuss-phase 1` — leg zoekcriteria vast voor de literatuurstudie
4. `/gsd:research-phase 1` — literatuuronderzoek (Gate 2 actief: elke bron wordt geverifieerd)
5. `/gsd:plan-phase 1` + `/gsd:execute-phase 1` — schrijf literatuursectie
6. `/gsd:verify-work 1` — verificatie
7. Herhaal stappen 5-6 voor fase 2 (data/methode), fase 3 (analyse/resultaten), fase 4 (schrijven)
8. `/gsd:audit-milestone` — controle alle requirements gedekt
9. `/gsd:complete-milestone` — paper v1 afgerond en getagd

---

### De drie gates in één oogopslag

| Gate | Wat het afdwingt |
|------|-----------------|
| Gate 1 — Data Integriteit | Ruwe data als bestand (JSON/CSV), reproduceerbaar, n vermeld |
| Gate 2 — Referentie Verificatie | Elke referentie geverifieerd via WebSearch, ghost references verboden |
| Gate 3 — Conclusie Validatie | Conclusie onderbouwd door data, correlatie ≠ causaliteit, onafhankelijke review |

---

### Zie ook

- ../05-niet-software/wetenschappelijk-onderzoek.md — volledige walkthrough met uitleg bij elke gate en elk commando
- ../02-commandos/commando-referentie.md — alle commando's met parameters



---


## Contentstrategie via GSD


> Walkthrough: van eerste idee naar een lopende redactionele kalender met tone of voice en distributieplan.
> GSD organiseert het strategische proces — Claude schrijft de content op jouw instructies.

Zie output-agnostisch-principe.md voor de volledige mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt die mapping concreet uit voor een contentstrategie.

---

### Scenario

Je wilt een samenhangende contentstrategie opzetten voor een merk, praktijk, of organisatie. Je hebt ideeën over wat je wilt communiceren, maar geen structuur: geen pijlers, geen planning, geen tone of voice document, en geen systeem om te zorgen dat er elke week iets gepubliceerd wordt.

GSD organiseert dit traject. Het bewaakt de structuur (wat zijn de contentpijlers? welke deliverables zijn er per kwartaal?), houdt de voortgang bij (welke content is geschreven, gereviewd, gepubliceerd?), en forceert kwaliteitsgates (is de tone of voice consistent? is elk stuk gereviewd?). De inhoud — wat je schrijft, voor wie, en waarom — bepaal jij.

---

### De mapping: GSD-begrippen vertaald naar contentstrategie

De volledige output-agnostische mapping staat in output-agnostisch-principe.md. De contentstrategie-specifieke kolom:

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

### Stap 1: Project initialiseren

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

### Stap 2: Strategie vastleggen via discuss-phase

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

### Stap 3: Fase plannen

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

### Stap 4: Fase uitvoeren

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

### Stap 5: Editorial review via verify-work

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

### Stap 6: Contentproductie per pijler (fasen 2-3)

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

### Stap 7: Consolidatie en milestone afsluiten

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

### Variaties en randgevallen

#### Bestaande content migreren (brownfield-achtig)

Je hebt al gepubliceerde content maar geen structuur. Dit is vergelijkbaar met een brownfield-codebase: er bestaat werk, maar het is niet georganiseerd.

Aanpak:

1. Maak een inventarisatiedocument van bestaande content (titels, kanalen, publicatiedatum, pijler)
2. Geef dit mee bij `new-project --prd inventarisatie.md`
3. GSD analyseert de inventarisatie en leidt af welke pijlers al gedekt zijn, welke gaps er zijn
4. De roadmap begint niet bij nul: fase 1 kan zijn "bestaande content herstructureren en upgraden"

**Tip:** Gebruik `discuss-phase 1` om expliciet te beschrijven dat dit een migratietraject is, niet een greenfield. Dit voorkomt dat de planner taken aanmaakt die dubbel werk creëren.

#### Seizoensgebonden contentkalender

Wil je Q3-content plannen met een zomerbreak? Gebruik `add-phase` om een niet-productieve fase toe te voegen:

```
/gsd:add-phase "Q3 Zomer (light content — 1 nieuwsbrief/maand)"
```

Beschrijf de constraints in `discuss-phase`: minder volume, seizoensgebonden onderwerpen, andere kanaalverdeling.

#### Content die niet werkt

Na `verify-work` rapporteert de verifier dat een artikel niet aan de requirements voldoet (tone of voice inconsistent, claim niet onderbouwd). Je hebt drie opties:

1. Direct repareren via `plan-phase N --gaps` + `execute-phase N --gaps-only`
2. Het stuk zelf rewriten en opnieuw verifiëren via `verify-work N`
3. Het requirement aanpassen als je besluit de koers te wijzigen — gebruik dan `discuss-phase` om de gewijzigde richting vast te leggen

#### Meerdere merken of projecten

GSD is project-lokaal: één directory per project. Wil je contentstrategie voeren voor twee organisaties? Twee aparte directories, twee aparte GSD-projecten. Elke heeft zijn eigen REQUIREMENTS.md, ROADMAP.md, en tone of voice.

---

### Wat GSD doet en wat jij doet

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

### Zie ook

- output-agnostisch-principe.md — de volledige mapping tabel en het principe uitgelegd
- boek-schrijven.md — het ankerscenario voor langform schrijfprojecten via GSD
- ../recepten/boek-schrijven.md — beknopte procedure voor als je het principe al kent
- ../01-architectuur/command-flow.md — hoe GSD commando's intern werken
- ../02-commandos/commando-referentie.md — alle commando's met parameters en voorbeelden



---


## Businessplan via GSD


> Walkthrough: van businessidee naar een gedocumenteerd businessplan of investeerdersdeck met marktanalyse, financiële projecties, en strategie.
> GSD organiseert het proces en bewaakt data-onderbouwing — jij bepaalt de visie en de aannames.

Zie output-agnostisch-principe.md voor de volledige mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt die mapping concreet uit voor het schrijven van een businessplan.

---

### Scenario

Je wilt een businessplan schrijven voor een nieuwe onderneming, een nieuwe vestiging, of een investeerdersdeck voor funding. Je weet wat je wilt bouwen, maar de gestructureerde uitwerking ontbreekt: geen marktanalyse, geen financiële projecties, geen helder narratief voor externe partijen.

GSD organiseert dit traject. Het structureert de secties, bewaakt de data-onderbouwing (geen claim zonder bewijs), houdt de voortgang bij, en forceert verificatie voor je het document deelt. De inhoud — het businessmodel, de aannames, de strategie — bepaal jij op basis van jouw domeinkennis.

---

### De mapping: GSD-begrippen vertaald naar businessplan

De volledige output-agnostische mapping staat in output-agnostisch-principe.md. De businessplan-specifieke kolom:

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

### Stap 1: Project initialiseren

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

### Stap 2: Aannames en financiële kaders vastleggen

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

### Stap 3: Onderzoek en planning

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

### Stap 4: Fase uitvoeren en data-onderbouwing bewaken

```
/gsd:execute-phase 2
```

GSD spawnt executor-agents die de plannen uitvoeren. Voor de marktanalysefase betekent dit:

- Agent schrijft de TAM/SAM/SOM-sectie op basis van research en locked decisions
- Agent schrijft de concurrentieanalyse op basis van aangeleverde of opgezochte informatie
- Elke sectie wordt als "commit" (draft-versie) bewaard

**De data-onderbouwing is hier kritisch.** Gebruik CLAUDE.md om dit automatisch af te dwingen:

```markdown
### Businessplan Kwaliteitsregels

#### Data-integriteit
Voordat je een claim schrijft over marktgrootte, concurrenten, of financiën:
- STOP als de claim niet onderbouwd kan worden met een verifieerbare bron — noteer [BRON NODIG]
- VERMELD altijd de aanname die achter een projectie zit
- GEBRUIK NOOIT vage formuleringen zoals "de markt groeit snel" zonder getal en bron

#### Aannameconsistentie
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

### Stap 5: Data-onderbouwing verifiëren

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

### Stap 6: Financiële projecties (fase 4)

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

### Stap 7: Investeerdersdeck (variatie op milestone v1)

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

### Stap 8: Milestone afsluiten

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

### Variaties en randgevallen

#### Iteratie op basis van investeerdersfeedback

Na een eerste pitch ontvang je feedback: "De marktgrootte overtuigt niet" of "De personeelskosten zijn te laag ingeschat". Start een nieuwe milestone:

```
/gsd:new-milestone
```

De vorige versie is gearchiveerd maar blijft beschikbaar als referentie. Beschrijf in `discuss-phase 1` welke onderdelen herzien worden op basis van de feedback, zodat de planner alleen de relevante secties herplant.

#### Businessplan voor meerdere scenario's

Wil je een pessimistisch/realistisch/optimistisch scenario expliciet doorrekenen? Voeg een aparte fase toe:

```
/gsd:add-phase "Scenario-analyse"
```

Beschrijf in `discuss-phase` de drie scenario's met hun specifieke aannames. De agents schrijven drie varianten van de financiële projecties; de verifier controleert of de scenario's intern consistent zijn.

#### Bestaand businessplan updaten

Je hebt een businessplan uit 2023 dat geüpdatet moet worden met nieuwe marktdata en herziene aannames. Dit is een brownfield-situatie. Aanpak:

1. Maak een inventarisatie van wat al werkt en wat verouderd is
2. Start met `new-project --prd bestaand-businessplan.md`
3. GSD analyseert het document en maakt requirements aan voor de te updaten secties
4. Fase 1 wordt "Inventarisatie & Update-agenda" in plaats van schrijven van scratch

---

### CLAUDE.md tip: data-integriteit gates

De krachtigste feature voor businessplannen is CLAUDE.md als kwaliteitsgate. Dezelfde aanpak die voor wetenschappelijk onderzoek gebruikt wordt (zie wetenschappelijk-onderzoek.md voor het volledige template), is toepasbaar op businessplannen.

Concrete regels die je kunt toevoegen:

```markdown
### Businessplan Kwaliteitsregels

#### Claim-verificatie
Bij elke claim over markt, concurrenten, of externe data:
- STOP als de claim niet onderbouwd is — markeer met [BRON NODIG]
- VERIFIEER of de bron beschikbaar en actueel is (niet ouder dan 3 jaar)
- GEBRUIK NOOIT training-geheugen als primaire bron voor marktcijfers

#### Financiële consistentie
Bij elke projectie of berekening:
- DOCUMENTEER de aanname die achter elk getal zit
- CONTROLEER of de aanname consistent is met de locked decisions
- MARKEER aannameveranderingen expliciet als [AANNAME GEWIJZIGD: reden]

#### Conclusie-validatie
Voordat je een conclusie formuleert over de business opportunity:
- Welke data onderbouwt deze conclusie precies?
- Is dit een feit of een aanname? Benoem het expliciet.
```

---

### Wat GSD doet en wat jij doet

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

### Zie ook

- output-agnostisch-principe.md — de volledige mapping tabel en het principe uitgelegd
- wetenschappelijk-onderzoek.md — volledige uitwerking van CLAUDE.md data-integriteit gates
- juridische-documentatie.md — soortgelijke aanpak voor documentatie die nauwkeurigheid vereist
- ../01-architectuur/command-flow.md — hoe GSD commando's intern werken
- ../02-commandos/commando-referentie.md — alle commando's met parameters en voorbeelden



---


## Juridische Documentatie via GSD


> Walkthrough: van opdracht naar juridische documenten die kloppen — contracten, beleidsstukken, compliance-rapportages.
> GSD organiseert de structuur en dwingt bronverificatie af — de juridische beoordeling is altijd van een bevoegd persoon.

Zie output-agnostisch-principe.md voor de volledige mapping tabel die GSD-begrippen vertaalt naar elk domein. Dit scenario werkt die mapping concreet uit voor juridische documentatie.

---

### Scenario

Je wilt een of meerdere juridische documenten produceren: een verwerkersovereenkomst voor AVG-compliance, een set huisregels en patiëntinformatieformulieren voor een medische praktijk, of een compliance-rapportage voor een toezichthouder. Je weet wat er in de documenten moet staan — of je hebt een advocaat die je de kaders geeft — maar de structureerde uitwerking, de interne consistentie, en de bronverificatie kosten tijd.

GSD organiseert dit traject. Het structureert de documenten per sectie, forceert bronverificatie als harde gate, bewaakt de consistentie over documenten heen (gebruik dezelfde definitie van "persoonsgegevens" in elk document), en houdt voortgang bij. De juridische beoordeling en eindverantwoordelijkheid liggen altijd bij een bevoegd persoon — GSD is geen juridisch advies.

---

### De mapping: GSD-begrippen vertaald naar juridische documentatie

De volledige output-agnostische mapping staat in output-agnostisch-principe.md. De juridische-documentatie-specifieke kolom:

| GSD concept | Juridische documentatie |
|-------------|------------------------|
| Fase | Document type (contract, rapport, beleidsnotitie, formulier) |
| Plan | Sectie (definities, bepalingen, analyse, bijlagen) |
| Commit | Draft van de sectie |
| Test | Juridische review: nauwkeurigheid, volledigheid, bronverificatie, interne consistentie |
| Deploy | Indienen, publiceren, of ondertekenen |
| Milestone | Documentenpakket v1 — alle documenten klaar voor ondertekening of indiening |

De "test" in juridische documentatie is geen functionele test maar een precisiecheck: klopt elke verwijzing naar wetgeving? Is de definitie-sectie consistent over alle documenten? Zijn afkortingen consequent geïntroduceerd?

---

### Stap 1: Project initialiseren

```
/gsd:new-project
```

GSD stelt je vragen over het project. Voor juridische documentatie beantwoord je:

- **Welk juridisch domein?** AVG-compliance voor een medische praktijk met patiëntgegevens.
- **Welke documenten zijn er nodig?** Verwerkersovereenkomst, privacyverklaring, patiënttoestemmingsformulier, datalekprotocol.
- **Welke jurisdictie?** Nederland, met verwijzingen naar AVG (EU-verordening) en WGBO (nationale wet).
- **Welk precisieniveau?** Alle verwijzingen naar wetsartikelen moeten correct zijn en geverifieerd. Geen claims over juridische geldigheid zonder juridische toetsing.
- **Wat is milestone v1?** Vier documenten klaar voor interne review door een juridisch adviseur.

**Als je een bestaand template of kaderbrief hebt:**

```
/gsd:new-project --prd kaderbrief.md
```

GSD leidt de documentstructuur en requirements direct af uit het document.

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PROJECT INITIALIZED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**AVG-Compliance Documentenpakket — [Praktijknaam]**

| Artifact       | Location                    |
|----------------|-----------------------------|
| Project        | `.planning/PROJECT.md`      |
| Requirements   | `.planning/REQUIREMENTS.md` |
| Roadmap        | `.planning/ROADMAP.md`      |

**4 fasen** | **18 requirements** | Ready to plan ✓
```

**Wat REQUIREMENTS.md er nu uitziet:**

```
REQ-01: Verwerkersovereenkomst dekt alle vereiste elementen conform AVG Art. 28
REQ-02: Privacyverklaring is geschreven in begrijpelijke taal conform AVG Art. 12-14
REQ-03: Alle verwijzingen naar wetsartikelen zijn correct en geverifieerd
REQ-04: Definities zijn consistent over alle vier documenten
REQ-05: Patiënttoestemmingsformulier voldoet aan WGBO Art. 450-452 eisen voor geïnformeerde toestemming
REQ-06: Datalekprotocol beschrijft de meldprocedure conform AVG Art. 33-34 (72-uur termijn)
...
```

**Wat ROADMAP.md er nu uitziet:**

```
Fase 1: Verwerkersovereenkomst (VOK)
Fase 2: Privacyverklaring
Fase 3: Patiënttoestemmingsformulier + Datalekprotocol
Fase 4: Consistentiecheck & Finale Review
```

---

### Stap 2: Nauwkeurigheidsregels instellen via CLAUDE.md

Voordat je `execute-phase` draait, stel je de kwaliteitsgates in. Dit is de meest kritische stap voor juridische documentatie: CLAUDE.md als harde kwaliteitsgate.

Voeg dit toe aan `.planning/CLAUDE.md`:

```markdown
### Juridische Documentatie Kwaliteitsregels

#### Bronverificatie (harde gate)
Bij elke verwijzing naar wetgeving, jurisprudentie, of richtlijnen:
- VERIFIEER dat het wetsartikel bestaat en de correcte inhoud heeft
- NOTEER het volledige artikel-nummer: niet "AVG Art. 28" maar "Verordening (EU) 2016/679, Art. 28"
- MARKEER niet-geverifieerde verwijzingen met [VERIFICATIE VEREIST]
- GEBRUIK NOOIT geheugen als primaire bron voor wetteksten — verifieer altijd de actuele versie

#### Definitie-consistentie
Bij het gebruik van juridische begrippen:
- CONTROLEER of dezelfde term in andere documenten van dit project identiek wordt gedefinieerd
- MARKEER inconsistenties als [DEFINITIE-CONFLICT: document X gebruikt andere formulering]
- GEBRUIK de definitielijst in REQUIREMENTS.md als authoritative source

#### Precisielimieten
Bij onzekerheid over juridische geldigheid of interpretatie:
- SCHRIJF geen stellige juridische conclusies zonder disclaimer
- MARKEER interpretatie-kwesties als [JURIDISCHE TOETSING VEREIST]
- GSD genereert drafts voor juridische review — geen definitief juridisch advies
```

Deze regels zijn instructies aan Claude (de agent), niet aan jou. Elke agent die spawnt tijdens `execute-phase` leest CLAUDE.md automatisch — de gates zijn actief zonder dat je er verder aan hoeft te denken.

---

### Stap 3: Juridisch domein vastleggen via discuss-phase

```
/gsd:discuss-phase 1
```

Leg de juridische kaders vast als locked decisions:

- **Toepasselijk recht:** Welke wet(ten) zijn van toepassing? Welke artikelen zijn relevant?
- **Terminologie-keuzes:** Gebruik je "verwerkingsverantwoordelijke" (nl) of "controller" (en)? Consequent door alle documenten.
- **Scope-afbakening:** Welke verwerkingen zijn in scope? Welke zijn expliciet niet in scope?
- **Bronnen:** Welke bronnen zijn authoritative? (AP-richtlijnen, EDPB guidelines, NEN-normen?)

**Voorbeeld van locked decisions voor een medische praktijk:**

```
TERMINOLOGIE: Nederlandse AVG-terminologie (verwerkingsverantwoordelijke, niet "controller")
SCOPE: Alle verwerkingen van patiëntgegevens inclusief beeldmateriaal en lab-uitslagen
BRONNEN: AVG (2016/679), WGBO, AP-richtlijnen 2023, EDPB guidelines (meest recent)
PRECISIENIVEAU: Alle verwijzingen worden gemarkeerd [VERIFICATIE VEREIST] tenzij geverifieerd
```

---

### Stap 4: Onderzoek voor complexe bepalingen

```
/gsd:research-phase 1
```

Voor complexe juridische gebieden — wie zijn de relevante autoriteiten? wat zijn recente uitspraken? wat zeggen handhavingsbeslissingen? — is een research-fase waardevol. GSD spawnt research-agents die:

- Relevante AVG-artikelen ophalen en samenvatten
- Recente AP-handhavingsbeslissingen in de medische sector inventariseren
- EDPB-richtlijnen voor specifieke verwerkingen (bijv. biometrische gegevens, health data) in kaart brengen

**Resultaat:** RESEARCH.md voor fase 1 met een gestructureerd overzicht van relevante wetgeving, richtlijnen, en recente handhavingsprecedenten.

---

### Stap 5: Fase plannen

```
/gsd:plan-phase 1
```

De planner maakt PLAN.md bestanden aan voor de verwerkersovereenkomst. Taken zijn per sectie:

- "Schrijf definities-sectie VOK: verwerkingsverantwoordelijke, verwerker, persoonsgegevens, verwerking — conform AVG Art. 4"
- "Schrijf verplichtingen-sectie VOK: verwerker-verplichtingen conform AVG Art. 28 lid 3 (a)-(h)"
- "Schrijf sub-verwerker-bepaling: vereisten voor inschakeling sub-verwerkers conform AVG Art. 28 lid 2"
- "Schrijf beëindiging-sectie: wat gebeurt er met gegevens na afloop van overeenkomst?"

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PHASE 1 PLANNED ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Fase 1: Verwerkersovereenkomst
5 plannen aangemaakt | 14 taken | Klaar voor executie
```

---

### Stap 6: Fase uitvoeren

```
/gsd:execute-phase 1
```

GSD spawnt executor-agents die de secties schrijven op basis van de locked decisions, de research, en de CLAUDE.md kwaliteitsregels.

**Wat er automatisch gebeurt door de CLAUDE.md gates:**

- Elke verwijzing naar een wetsartikel wordt gemarkeerd met `[VERIFICATIE VEREIST]` als de agent niet zeker is van de exacte tekst
- Als een begrip anders wordt gedefinieerd dan in eerdere documenten, verschijnt `[DEFINITIE-CONFLICT]`
- Interpretaties worden voorzien van `[JURIDISCHE TOETSING VEREIST]`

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

### Stap 7: Juridische review via verify-work

```
/gsd:verify-work 1
```

De verifier controleert de verwerkersovereenkomst aan de hand van de requirements. Voor juridische documentatie controleert de verifier:

- **Volledigheid conform wetgeving:** Zijn alle verplichte elementen van AVG Art. 28 aanwezig?
- **Bronverificatie-markers:** Zijn er `[VERIFICATIE VEREIST]`-markers? Die moeten worden opgepakt door de menselijke reviewer.
- **Definitie-consistentie:** Is "persoonsgegevens" consistent gedefinieerd door het hele document?
- **Precisie:** Zijn er vage formuleringen die in juridische tekst ontoelaatbaar zijn? ("zo spoedig mogelijk" zonder termijn, "adequaat beveiligd" zonder specificatie)

**Voorbeeld van een gap-rapport:**

```
GAP gevonden in REQ-01:
Verwerkersovereenkomst mist de beveiligingsmaatregelen-sectie conform AVG Art. 28 lid 3 (c).
→ Voeg toe: sectie met technische en organisatorische beveiligingsmaatregelen.

AANDACHT: 3 verwijzingen zijn gemarkeerd [VERIFICATIE VEREIST].
→ Menselijke review vereist voor deze passages voordat het document definitief is.
```

---

### Stap 8: Consistentiecheck over alle documenten (fase 4)

```
/gsd:discuss-phase 4
```

De laatste fase is een cross-document consistentiecheck. Beschrijf in `discuss-phase`:

- Welke definities moeten identiek zijn in alle vier documenten?
- Zijn er verwijzingen tussen documenten? (bijv. "zie ook de privacyverklaring")
- Welke bepalingen moeten consistent zijn? (dezelfde retentietermijnen overal)

```
/gsd:plan-phase 4
/gsd:execute-phase 4
```

Taken voor fase 4:

- "Controleer alle definities over de vier documenten — maak een definitie-overzicht en vlag inconsistenties"
- "Controleer retentietermijnen: zijn dezelfde termijnen gehanteerd in VOK, privacyverklaring, en datalekprotocol?"
- "Controleer interne verwijzingen: zijn alle verwijzingen naar andere documenten correct?"

```
/gsd:verify-work 4
```

De verifier doet de finale cross-document check. Als alle requirements groen zijn:

```
/gsd:audit-milestone
/gsd:complete-milestone
```

**Verwachte output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► MILESTONE COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AVG Documentenpakket v1 — [Praktijknaam]

18/18 requirements gedekt
4/4 fasen compleet
Git tag: avg-documentenpakket-v1
Openstaande [VERIFICATIE VEREIST] markers: 0
```

---

### Variaties en randgevallen

#### Bestaande juridische documenten updaten

Je hebt documenten uit 2020 die moeten worden bijgewerkt vanwege wetswijzigingen of nieuwe handhavingsprecedenten. Dit is een brownfield-situatie.

Aanpak:

1. Maak een inventarisatie van de te updaten secties
2. Start met `new-project --prd bestaande-documenten-inventarisatie.md`
3. GSD maakt requirements aan voor de te updaten onderdelen
4. Fase 1 wordt "Inventarisatie van verouderde passages" — de agent markeert alles dat aan de hand van de research-fase verouderd is

#### Tijdgevoelige compliance-deadlines

Wil je bepaalde documenten prioriteren boven andere? Gebruik `insert-phase`:

```
/gsd:insert-phase 1 "Urgent: Datalekprotocol (deadline AP-inspectie)"
```

De datalekprotocol-fase komt dan als fase 1.1 vóór de verwerkersovereenkomst. GSD herplant de roadmap zonder bestaande nummering te verstoren.

#### Documenten in meerdere talen

Een internationaal bedrijf heeft documenten nodig in het Nederlands en Engels. GSD behandelt dit als twee fasen: de Nederlandse versie als fase 1, de Engelse vertaling en lokalisatie als fase 2.

Beschrijf in `discuss-phase 2` dat dit een vertaling is, niet een vertolking: "Alle juridische bepalingen moeten inhoudelijk equivalent zijn aan fase 1, niet opnieuw geïnterpreteerd."

#### Compliance voor specifieke sectoren

Medische sector (WGBO, IGJ-toezicht), financiële sector (Wft, DNB/AFM), of onderwijs (AVG + specifieke KB's)? Elke sector heeft eigen bronnen.

De CLAUDE.md bronverificatie-gate is aanpasbaar:

```markdown
#### Sector-specifieke bronnen (medisch)
AUTHORITATIVE BRONNEN: AVG (2016/679), WGBO, Wet BIG, IGJ-handhavingskader 2024, KNMG-richtlijnen
VEROUDERD: Oudere IGJ-circulaires vóór 2023 — markeer als [CONTROLEER ACTUALITEIT]
```

---

### CLAUDE.md tips: bronverificatie als harde gate

Het meest kritische verschil tussen juridische documentatie en andere documenten is het risico van een foutieve wetsverwijzing: als je schrijft "conform Art. 28 lid 4" terwijl de relevante bepaling in lid 3 staat, is het document incorrect. CLAUDE.md als gate dwingt dit af.

Het volledige template voor wetenschappelijk onderzoek in wetenschappelijk-onderzoek.md bevat vergelijkbare gates die ook voor juridische documentatie toepasbaar zijn. De kern:

1. **Verifieer altijd, gebruik nooit geheugen als primaire bron voor wetteksten** — wetsartikelen worden regelmatig gewijzigd; alleen de actuele gepubliceerde tekst is authoritative.
2. **Markeer onzekerheid expliciet** — `[VERIFICATIE VEREIST]` is nuttig, niet zwak. Het geeft de menselijke reviewer een checklist.
3. **Definitie-consistentie is niet optioneel** — als "persoonsgegevens" in document 1 en document 2 anders wordt omschreven, is een van beide fout of is er een ambiguïteit die in rechtszaal problemen geeft.

---

### Wat GSD doet en wat jij doet

**GSD organiseert:**
- De documentstructuur: secties, bepalingen, bijlagen in logische volgorde
- De bronverificatie-gates: onzekere verwijzingen worden gemarkeerd, niet stilletjes overgeslagen
- De definitie-consistentie: één definitie overal, gecontroleerd door de verifier
- De voortgang: welk percentage van de documenten is geschreven, gereviewd, klaar

**Jij en de juridisch adviseur bepalen:**
- De inhoudelijke juridische keuzes: welke bepalingen, welke scope, welke beschermingsomvang
- De finale toetsing: de `[VERIFICATIE VEREIST]`-markers worden door een bevoegd persoon afgehandeld
- De ondertekening en indiening: GSD maakt de documenten gereed, jij bepaalt wanneer en hoe ze in werking treden

GSD is een structuurlaag en een precisie-gate. Het zorgt dat de documenten intern consistent zijn, dat alle vereiste elementen aanwezig zijn, en dat bronverificatie niet wordt overgeslagen. De juridische beoordeling — wat de bepalingen betekenen en of ze adequaat zijn — is altijd van een bevoegd persoon.

---

### Zie ook

- output-agnostisch-principe.md — de volledige mapping tabel en het principe uitgelegd
- wetenschappelijk-onderzoek.md — volledige uitwerking van CLAUDE.md gates inclusief copy-paste template
- businessplan.md — vergelijkbare aanpak voor data-integriteit in businessplannen
- ../01-architectuur/command-flow.md — hoe GSD commando's intern werken
- ../02-commandos/commando-referentie.md — alle commando's met parameters en voorbeelden



---


## GSD voor elk creatief of strategisch domein


> Elke situatie waar structuur en kwaliteitscontrole waarde toevoegen, past in GSD.
> Dit is de sluitende pagina van de niet-software sectie — het principe in zijn meest generieke vorm.

---

### Het principe

De voorgaande walkthroughs zijn voorbeelden. Elk afzonderlijk voorbeeld toont dezelfde onderliggende waarheid: GSD is een structuurlaag, geen domein-specifiek gereedschap. Het organiseert werk door het op te knippen in afgebakende eenheden (fasen, plannen, taken), de voortgang bij te houden, en kwaliteitsgates af te dwingen. Niets van dit alles vereist dat de output code is.

Wat wel vereist is: dat je weet wat je maakt, voor wie, en wanneer het klaar is. Die drie elementen zijn in elk creatief of strategisch domein aanwezig. De rest is mapping.

De volledige mapping — van GSD-begrippen naar elk domein — staat in output-agnostisch-principe.md. Lees die pagina als je nog niet bekend bent met het principe. Deze pagina veronderstelt dat je het begrijpt en vraagt: hoe pas je het toe op jouw domein?

---

### Hoe je GSD toepast op een nieuw domein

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
### Cursus Kwaliteitsregels

#### Pedagogische consistentie
Bij elke module:
- Controleer of de leerdoelen aan het begin expliciet worden vermeld
- Controleer of de afsluiting terugkoppelt naar die leerdoelen
- Markeer modules zonder concrete oefening als [OEFENING NODIG]

#### Doelgroepgerichtheid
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

### Voorbeelden: GSD in andere domeinen

Elk voorbeeld toont de kern van de mapping. Klik op de bijbehorende walkthrough voor de volledige uitwerking.

**Boek schrijven**
Fase = hoofdstukcluster, test = peer review, deploy = indiening bij uitgever. Het ankerscenario — zie boek-schrijven.md.

**Contentstrategie**
Fase = contentpijler, test = editorial review, deploy = publicatie op kanaal. Zie contentstrategie.md.

**Businessplan**
Fase = sectie (markt, financiën, strategie), test = data-onderbouwingscheck, deploy = presentatie aan investeerders. Zie businessplan.md.

**Juridische documentatie**
Fase = document type, test = bronverificatie + juridische review, deploy = ondertekening of indiening. Zie juridische-documentatie.md.

**Wetenschappelijk onderzoek**
Fase = onderzoeksfase, test = data-integriteitscheck + peer review, deploy = indiening/preprint. De meest uitgewerkte kwaliteitsgate-implementatie — zie wetenschappelijk-onderzoek.md.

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

### Wanneer GSD minder geschikt is

GSD voegt het meest waarde toe als:

1. Het project bestaat uit meerdere afgebakende deliverables (niet één doorlopend stuk)
2. Er een verificatiestap is die zinvol is (de output moet aan criteria voldoen)
3. De voortgang bewaking nuttig is (je wilt weten wat klaar is en wat nog moet)
4. Er meerdere taken zijn die parallel of in volgorde uitgevoerd worden

GSD is minder geschikt voor:

- Volledig open-ended exploratie zonder deliverables (een dagboek bijhouden, vrij experimenteren)
- Enkelvoudige taken die in één keer klaar zijn (een brief schrijven, een vraag beantwoorden)
- Werk dat geen verificatiecriterium heeft (pure creativiteit zonder kwaliteitsstandaard)

Voor die gevallen gebruik je `quick` — zie ../02-commandos/commando-referentie.md voor de `quick`-opdracht die kleine taken ondersteunt zonder fase-overhead.

---

### De constante achter alle scenario's

Elk NSW-scenario in dit naslagwerk laat hetzelfde zien: GSD organiseert het proces, de gebruiker bepaalt de inhoud. De structuurlaag — fasen, plannen, verificatie, CLAUDE.md gates — is domein-onafhankelijk. De invulling is altijd van de persoon die het project start.

Dit is de kern van het output-agnostisch principe: GSD is een werkwijze, geen gereedschap voor een specifiek domein. Zodra je de mapping hebt gemaakt, werkt de rest vanzelf.

---

### Zie ook

**Alle NSW-walkthroughs:**
- output-agnostisch-principe.md — het principe en de volledige mapping tabel
- boek-schrijven.md — ankerscenario voor longform schrijfprojecten
- contentstrategie.md — redactionele kalender en tone of voice via GSD
- businessplan.md — businessplan en investeerdersdeck via GSD
- juridische-documentatie.md — juridische documenten met bronverificatie
- wetenschappelijk-onderzoek.md — drie harde kwaliteitsgates als CLAUDE.md regels

**Technische achtergrond:**
- ../01-architectuur/command-flow.md — hoe GSD-commando's intern werken
- ../02-commandos/commando-referentie.md — alle commando's met parameters en voorbeelden



---

# Appendix A: Overige Recepten

---

## Mid-Project Scope Change


**Wanneer:** Als je mid-project ontdekt dat er werk mist of de scope moet veranderen.

---

### Stappen

1. `/gsd:progress` — bekijk de huidige stand: welke fasen zijn klaar, welke lopen nog

2. Kies het juiste pad op basis van wat je nodig hebt:

   **Pad A — Nieuwe fase invoegen (blokkerend werk):**
   ```
   /gsd:insert-phase N "beschrijving van de nieuwe fase"
   ```
   Voegt fase `N.1` in direct na fase `N`, zonder bestaande fasenummers te wijzigen. Gebruik dit als het nieuwe werk blokkerend is voor een bestaande fase.

   **Pad B — Bestaande fase aanpassen (scope wijzigt):**
   ```
   /gsd:discuss-phase N
   ```
   Leg de gewijzigde scope uit. GSD slaat dit op als nieuwe locked decisions die de planner moet volgen bij herplanning.

3. `/gsd:plan-phase N` — herplan de fase op basis van de nieuwe scope of de ingevoegde fase

4. `/gsd:execute-phase N` — voer de fase uit

---

### Voorbeeld: insert-phase

```
/gsd:insert-phase 3 "API abstractielaag"
```

Fase 3.1 wordt toegevoegd na fase 3. Fasen 4, 5, 6 houden hun nummers.

---

### Zie ook

- ../02-commandos/commando-referentie.md — `insert-phase` en `discuss-phase` met alle parameters en edge cases
- ../02-commandos/commando-referentie.md — `add-phase` als het nieuwe werk achteraan de roadmap past (niet blokkerend)



---


## Model Profiel Optimaliseren


**Wanneer:** Als je de balans tussen kwaliteit, snelheid en kosten wilt aanpassen voor jouw project.

---

### De drie profielen

| Profiel | Wanneer | Kosten |
|---------|---------|--------|
| `quality` | Maximale kwaliteit: opus voor planning, executie en research | Hoogst |
| `balanced` | Standaard: opus voor planning, sonnet voor executie en research | Gemiddeld |
| `budget` | Maximale snelheid: sonnet voor alles, haiku voor research | Laagst |

**Model-keuzes per profiel (uit broncode):**

| Agent | quality | balanced | budget |
|-------|---------|----------|--------|
| gsd-planner | opus | opus | sonnet |
| gsd-executor | opus | sonnet | sonnet |
| gsd-roadmapper | opus | sonnet | sonnet |
| gsd-phase-researcher | opus | sonnet | haiku |
| gsd-verifier | sonnet | sonnet | haiku |

---

### Stappen

1. Wissel profiel met één commando:
   ```
   /gsd:set-profile quality
   /gsd:set-profile balanced
   /gsd:set-profile budget
   ```

2. Of pas alle instellingen interactief aan:
   ```
   /gsd:settings
   ```

3. Controleer de wijziging: `.planning/config.json` → veld `model_profile`

---

### Tip

Begin met `balanced`. Schakel naar `quality` voor fasen met complexe architectuurbeslissingen of kritieke planning. Schakel naar `budget` voor fasen met bulk schrijfwerk of repetitieve taken.

---

### Zie ook

- ../01-architectuur/gsd-tools-anatomie.md — `resolveModelInternal()` en MODEL_PROFILES uitgelegd
- ../02-commandos/commando-referentie.md — `set-profile` en `settings` met alle parameters



---

# Appendix B: PDF Genereren

Dit naslagwerk is geschreven als een enkel Markdown-bestand dat direct converteerbaar is naar PDF. Drie opties:

## Optie 1: pandoc (command line)

```bash
pandoc GSD-Naslagwerk-v1.0.md -o GSD-Naslagwerk-v1.0.pdf --toc --toc-depth=3 -V geometry:margin=2.5cm
```

Vereist: [pandoc](https://pandoc.org/installing.html) en een LaTeX-distributie (bijv. TeX Live of MiKTeX).

## Optie 2: VS Code extensie

1. Installeer de extensie **Markdown PDF** (yzane.markdown-pdf)
2. Open `GSD-Naslagwerk-v1.0.md` in VS Code
3. `Ctrl+Shift+P` → "Markdown PDF: Export (pdf)"

## Optie 3: Online tool

Upload het bestand naar [markdowntopdf.com](https://markdowntopdf.com) of [dillinger.io](https://dillinger.io) en exporteer als PDF.



---

# Changelog

## Versie 1.0 — 2026-03-16

**GSD versie:** 1.22.4
**Verificatiestatus:** Alle content broncode-geverifieerd tegen GSD v1.22.4

### Wat bevat deze versie

- Volledige architectuurdocumentatie (10 secties) — command flow, state management, config, model selectie, context rot, @file: protocol, phase numbering, git integratie, hooks
- Commando-referentie voor alle 33 user-facing GSD commando's in 9 categorieen
- 8 geavanceerde patronen — model optimalisatie, waves, auto-advance, CLAUDE.md sturing, recovery, token management, MCP, hooks
- 5 software walkthroughs — greenfield, brownfield, debug, TDD, quick tasks
- 7 niet-software scenario's — boek schrijven, wetenschappelijk onderzoek, contentstrategie, businessplan, juridisch, creatief-strategisch, output-agnostisch principe
- 7 recepten — stap-voor-stap procedures voor de meest voorkomende GSD-workflows

### Toekomstige richting (v2)

- Interactieve voorbeelden of playground concepten
- Community bijdrage richtlijnen
- GSD plugin/skill development handleiding
- Performance benchmarks (tokens/kosten per workflow)
- Wiki als static site (MkDocs/mdBook)
- Automatische PDF build pipeline
- Engelse vertaling van wiki-bestanden
