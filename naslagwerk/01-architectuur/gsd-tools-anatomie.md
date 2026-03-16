# ARCH-02: gsd-tools.cjs Anatomie

> De centrale CLI van het GSD-framework. Elke GSD-workflow delegeert infrastructurele
> taken aan gsd-tools.cjs via shell-calls. Agents lezen nimmer config of state zelf —
> ze vragen het via gsd-tools.

---

## Scenario: hoe weet GSD welke code er moet draaien?

Je typt `/gsd:plan-phase 2`. De orchestrator-instructies in `plan-phase.md` bevatten:

```bash
node "./.claude/get-shit-done/bin/gsd-tools.cjs" init plan-phase 2
```

Maar hoe weet gsd-tools wat `init plan-phase` betekent? Het antwoord is de CLI-router in de `main()` functie: een `switch/case` structuur die het eerste argument afhandelt en delegeert naar de juiste library-module.

---

## De CLI-router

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

### Twee kritieke flags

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

## De elf library-modules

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

## Alle commando-categorieen

gsd-tools.cjs biedt ~55 atomaire commands en 12 compound init commands. Totaal: 67 operaties.

### State CRUD (13 commands)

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

### Phase queries en lifecycle (8 commands)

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

### Roadmap operaties (3 commands)

| Command | Wat |
|---------|-----|
| `roadmap get-phase <phase>` | Extraheer fase-sectie uit ROADMAP.md |
| `roadmap analyze` | Volledige roadmap parse met disk-status |
| `roadmap update-plan-progress <N>` | Update voortgangstabel-rij vanuit PLAN vs SUMMARY tellingen op disk |

### Requirements en milestone (2 commands)

| Command | Wat |
|---------|-----|
| `requirements mark-complete <ids>` | Markeer requirement-IDs als compleet in REQUIREMENTS.md |
| `milestone complete <version>` | Archiveer milestone, maak MILESTONES.md aan |

### Verificatie suite (8 commands)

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

### Config (3 commands)

| Command | Wat |
|---------|-----|
| `config-ensure-section` | Initialiseer .planning/config.json |
| `config-set <key> <value>` | Stel config-waarde in (dot-notation: `workflow.research`) |
| `config-get <key>` | Haal config-waarde op |

### Scaffolding en templates (7 commands)

| Command | Wat |
|---------|-----|
| `scaffold context --phase <N>` | Maak CONTEXT.md template aan |
| `scaffold uat --phase <N>` | Maak UAT.md template aan |
| `scaffold verification --phase <N>` | Maak VERIFICATION.md template aan |
| `scaffold phase-dir --phase <N> --name <naam>` | Maak fase-directory aan |
| `template fill summary --phase N` | Maak vooringevulde SUMMARY.md |
| `template fill plan --phase N` | Maak vooringevulde PLAN.md |
| `template fill verification --phase N` | Maak vooringevulde VERIFICATION.md |

### Frontmatter CRUD (4 commands)

| Command | Wat |
|---------|-----|
| `frontmatter get <file> [--field k]` | Extraheer frontmatter als JSON |
| `frontmatter set <file> --field k --value v` | Update frontmatter-veld |
| `frontmatter merge <file> --data '{json}'` | Merge JSON in frontmatter |
| `frontmatter validate <file> --schema plan\|summary` | Valideer verplichte velden |

### Utility commands (9 commands)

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

### Compound init commands (12 commands)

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

## Voorbeeld: hoe een command handler werkt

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

**Waarom `inherit` en niet `opus`?** Claude Code's `"opus"` string verwijst naar een specifieke versie. Met `'inherit'` erft de agent de gebruikers geconfigureerde opus-versie — vermijdt versieconflicten en stille fallbacks naar Sonnet. Zie ook [model-selectie.md](../02-subsystemen/model-selectie.md).

---

## Design keuzes

### CommonJS (.cjs) voor maximale compatibiliteit

Alle library-modules gebruiken `.cjs` extensie en `require()` in plaats van ES Modules `import`. GSD installeert als een skill in `~/.claude/get-shit-done/` — er is geen `package.json` build-pipeline. `.cjs` werkt in elke Node.js versie zonder configuratie.

### `--raw` voor bash-variabelen

Bash-scripts kunnen JSON niet direct in een variabele assignen zonder parsing. Met `--raw` geeft gsd-tools een ruwe string:

```bash
MODEL=$(node gsd-tools.cjs resolve-model gsd-executor --raw)
# $MODEL bevat letterlijk: sonnet
```

Zonder `--raw` geeft `resolve-model` een string terug (JSON-encoded), maar compound `init` commands geven altijd een JSON object — hier is `--raw` niet bruikbaar.

### `--cwd` voor subagents

Claude Code's Task() subagents starten met de working directory van de host-machine, niet van het project. Met `--cwd=/absoluut/pad/naar/project` kan elke gsd-tools call de juiste `.planning/` directory vinden, ongeacht waar de agent gestart is.

---

## Zie ook

- [command-flow.md](command-flow.md) — hoe gsd-tools past in de bredere command flow (stap 3)
- [../02-subsystemen/state-management.md](../02-subsystemen/state-management.md) — `state.cjs`: de STATE.md engine
- [../02-subsystemen/model-selectie.md](../02-subsystemen/model-selectie.md) — `core.cjs`: MODEL_PROFILES en resolveModelInternal()
- [../02-subsystemen/config-systeem.md](../02-subsystemen/config-systeem.md) — `config.cjs` en `core.cjs` loadConfig()
- [../02-subsystemen/at-file-protocol.md](../02-subsystemen/at-file-protocol.md) — `core.cjs` output() en het @file: protocol
- [../02-subsystemen/git-integratie.md](../02-subsystemen/git-integratie.md) — `commands.cjs` cmdCommit() en isGitIgnored()
- [../02-subsystemen/phase-numbering.md](../02-subsystemen/phase-numbering.md) — `core.cjs` comparePhaseNum() en normalizePhaseName()
