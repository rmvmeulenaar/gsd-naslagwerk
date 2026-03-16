# GSD Commando's — Volledige Referentie

> Per commando: een **referentiekaart** (scanbaar, max 15 regels) en een **deep dive** (interne
> werking, init JSON velden, agent spawning, code snippets). Commando's zijn gegroepeerd per
> categorie, in dezelfde volgorde als [overzicht-en-categorieen.md](overzicht-en-categorieen.md).
>
> Zie [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) voor de overkoepelende
> zeven-stappen flow van commando-invoer tot output.

### Commando-varianten

Elk kerncommando heeft drie varianten die een review-laag toevoegen:

| Suffix | Wat het doet | Intern |
|--------|-------------|--------|
| `-team` | Spawnt een Agent Team (TeamCreate) dat meerdere specialisten parallel laat samenwerken via SendMessage. Resultaat: geconsolideerde REVIEW.md na 3-laags aggregatie. | Teammates discussiëren onderling, schrijven findings-bestanden, verifier filtert false positives, aggregator produceert verdict (PASS/ISSUES/BLOCKED). |
| `-review-teamagents` | Spawnt onafhankelijke review-agents (Task tool) die elk apart het werk beoordelen zonder onderlinge communicatie. | Isolatie is bewust — voorkomt groupthink. Divergente bevindingen worden pas in de aggregatiestap zichtbaar. |
| `-review-codexcli` | Stuurt het werk naar Codex CLI (OpenAI) als onafhankelijke verificatielaag buiten het Anthropic-ecosysteem. | Draait `codex exec` in read-only sandbox met de wijzigingen als context. Cross-model verificatie. |

De basisversie (zonder suffix) voert het commando uit zonder review-laag.

---

## Categorie 1: Projectstart

---

### /gsd:new-project

**Wanneer:** Bij het starten van een nieuw project — greenfield (lege codebase) of brownfield (bestaande code).
**Waarom:** Zet de volledige .planning/ structuur op: PROJECT.md, REQUIREMENTS.md, ROADMAP.md met fasen.
**Wat het doet:** Spawnt research-agents die je project analyseren, een synthesizer die de bevindingen bundelt, en een roadmapper die de fase-indeling maakt.
**Varianten:** `-team`, `-review-teamagents`, `-review-codexcli`
**Voorbeeld:**
```
/gsd:new-project
/gsd:new-project --prd mijn-spec.md
```

#### Deep dive: init compound command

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

### /gsd:map-codebase

**Wanneer:** Vóór `new-project` als er al bestaande code is; of om een bestaand project te re-indexeren.
**Waarom:** Maakt een gestructureerd overzicht van de codebase: architectuur, dependencies, bestandsstructuur.
**Wat het doet:** Spawnt een `gsd-codebase-mapper` agent die de codebase analyseert en `.planning/codebase/*.md` bestanden schrijft.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:map-codebase
```

#### Deep dive: init compound command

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

### /gsd:new-milestone

**Wanneer:** Na het afsluiten van een milestone (via `complete-milestone`) om een nieuwe te starten (v2, v3...).
**Waarom:** Reset de roadmap voor de volgende milestone zonder de .planning/ structuur te verwijderen.
**Wat het doet:** Vraagt om nieuwe milestone-beschrijving, maakt een nieuwe ROADMAP.md sectie aan, werkt STATE.md bij.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:new-milestone
```

#### Deep dive: init compound command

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

## Categorie 2: Fase Voorbereiding

---

### /gsd:discuss-phase

**Wanneer:** Als je specifieke wensen, constraints of beslissingen hebt voor een fase.
**Waarom:** Legt jouw visie vast als "locked decisions" die de planner verplicht moet volgen.
**Wat het doet:** Interactieve sessie: GSD stelt vragen, jij geeft antwoorden, resultaat wordt opgeslagen in `*-CONTEXT.md` in de fase-directory.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:discuss-phase 3
/gsd:discuss-phase 2.1
```

#### Deep dive

Geen eigen init compound command. Gebruikt `init phase-op` voor context-loading.

**Workflow (discuss-phase.md):**
1. Laad fase-context via `init phase-op N`
2. Lees bestaande CONTEXT.md als die bestaat
3. Stel gerichte vragen aan gebruiker over: technologie-keuzes, constraints, scope, preferenties
4. Sla antwoorden op als "locked decisions" in `CONTEXT.md`

**Output:** `.planning/phases/NN-naam/NN-CONTEXT.md` met locked decisions sectie.

**Edge case:** Als `discuss-phase` gevolgd wordt door `research-phase`, leest de researcher de locked decisions en respecteert ze. De planner is verplicht de locked decisions te volgen.

---

### /gsd:research-phase

**Wanneer:** Bij technisch onbekend domein, nieuwe library/framework, of complexe architectuurbeslissingen.
**Waarom:** Verzamelt diepgaande technische kennis via parallelle onderzoeksagents zodat de planner goed geïnformeerd plant.
**Wat het doet:** Spawnt 4 parallelle `gsd-phase-researcher` agents die elk een ander aspect onderzoeken; resultaten worden gebundeld in `*-RESEARCH.md`.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:research-phase 2
/gsd:research-phase 3 --focus "authentication libraries"
```

#### Deep dive

Gebruikt `init phase-op` voor fase-context. `research_enabled` flag in config bepaalt of dit ook automatisch door `plan-phase` wordt aangeroepen.

**Agent spawning:** Typisch 4 parallelle `gsd-phase-researcher` agents:
- Agent 1: Technologie-landschap en library-vergelijking
- Agent 2: Best practices en patronen
- Agent 3: Edge cases en bekende valkuilen
- Agent 4: Integratie met bestaande stack

**Output:** `.planning/phases/NN-naam/NN-RESEARCH.md`

---

### /gsd:list-phase-assumptions

**Wanneer:** Als je wilt controleren of GSD je wensen correct heeft begrepen vóór het plannen.
**Waarom:** Transparantie: toont exact welke aannames de planner zal maken op basis van CONTEXT.md en RESEARCH.md.
**Wat het doet:** Leest fase-context en presenteert een lijst van aannames en beslissingen die de planner zou maken.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:list-phase-assumptions 2
```

#### Deep dive

Lichtgewicht commando zonder eigen init. Leest direct:
- `CONTEXT.md` (locked decisions van `discuss-phase`)
- `RESEARCH.md` (bevindingen van `research-phase`)
- ROADMAP.md fase-doelen

Presenteert: aannames over technologie, scope, volgorde, en vraagt bevestiging.

---

## Categorie 3: Fase Plannen en Uitvoeren

---

### /gsd:plan-phase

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

#### Deep dive: init compound command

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

### /gsd:validate-phase

**Wanneer:** Na `plan-phase`, vóór `execute-phase`: optionele test-architectuur validatie.
**Waarom:** Controleert of de test-aanpak in de plannen haalbaar en volledig is (wave 0 check).
**Wat het doet:** Analyseert PLAN.md bestanden op test-strategie, dekking van requirements, en realiseerbaarheid van de wave-structuur.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:validate-phase 2
```

#### Deep dive

Lichtgewicht validatie-commando. Leest de PLAN.md bestanden in de fase-directory en controleert:
- Wave-afhankelijkheden zijn consistent
- Test-taken dekken de functionele requirements
- Geen circulaire afhankelijkheden tussen waves

Output: validatie-rapport; bij problemen: gedetailleerde aanbevelingen voor herplanning.

---

### /gsd:execute-phase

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

#### Deep dive: init compound command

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

**Zie ook:** [command-flow.md](../01-architectuur/command-flow.md) voor de volledige zeven-stappen flow.

---

## Categorie 4: Testen en Debuggen

---

### /gsd:verify-work

**Wanneer:** Na `execute-phase`: voor feature-voor-feature UAT (User Acceptance Testing).
**Waarom:** Systematische verificatie of het gebouwde werk echt werkt zoals verwacht; documenteert gaps.
**Wat het doet:** Spawnt een verificatie-agent die elke requirement/feature doorloopt, test, en rapporteert. Bij gaps: automatisch `diagnose-issues` + `plan-phase --gaps` + `execute-phase --gaps-only`.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:verify-work 2
/gsd:verify-work 3 --interactive
```

#### Deep dive: init compound command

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

### /gsd:diagnose-issues

**Wanneer:** Als tests falen, bugs opduiken, of als je niet weet waarom iets niet werkt.
**Waarom:** Systematische root-cause analyse via parallelle agents die elk een ander hypothese onderzoeken.
**Wat het doet:** Spawnt parallelle `gsd-executor` agents die hypothesen testen; bundelt bevindingen in een diagnose-rapport.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:diagnose-issues
/gsd:diagnose-issues "API calls returnen 403 na deployment"
```

#### Deep dive

Geen eigen init compound command. Werkt zonder fase-context.

**Agent spawning:** Typisch 3-4 parallelle diagnose-agents:
- Agent 1: Reproduceert het probleem stap voor stap
- Agent 2: Analyseert logs en error messages
- Agent 3: Onderzoekt recente code-wijzigingen (git log/diff)
- Agent 4: Controleert configuratie en environment

Output: diagnose-rapport met root cause, bewijsmateriaal, en aanbevolen fixes.

---

### /gsd:add-tests

**Wanneer:** Na `execute-phase` als test coverage onvoldoende is, of specifieke edge cases ontbreken.
**Waarom:** Voegt gerichte tests toe zonder de hele fase te herplannen.
**Wat het doet:** Analyseert bestaande tests, identificeert gaps in coverage, schrijft gerichte test-cases.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:add-tests 2
/gsd:add-tests 3 "edge cases voor auth token expiry"
```

#### Deep dive

Lichtgewicht commando dat fase-context laadt via `init phase-op`.

Identificeert:
- Ongedekte requirements
- Missing edge cases
- Integratie-tests die ontbreken

Schrijft test-bestanden direct (geen aparte PLAN.md cyclus).

---

## Categorie 5: Snelle Taken

---

### /gsd:quick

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

#### Deep dive: init compound command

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

## Categorie 6: Roadmap Beheer

---

### /gsd:add-phase

**Wanneer:** Als je nieuw gepland werk wilt toevoegen aan het einde van de roadmap.
**Waarom:** Breidt de roadmap uit zonder bestaande fasen te verstoren.
**Wat het doet:** Voegt een nieuwe fase-sectie toe aan ROADMAP.md met automatische nummering; maakt fase-directory aan.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:add-phase "Performance optimalisatie"
/gsd:add-phase "Mobile responsiveness"
```

#### Deep dive

Gebruikt `phase add` gsd-tools command intern:
```bash
node gsd-tools.cjs phase add "Performance optimalisatie"
```

Automatische nummering: als laatste fase 4 is, wordt nieuwe fase 5. Hernummering van bestaande fasen vindt niet plaats.

---

### /gsd:insert-phase

**Wanneer:** Als je mid-project werk ontdekt dat blokkerend is en direct na een specifieke fase moet komen.
**Waarom:** Voegt een fase in zonder de rest van de roadmap te hernummeren — gebruikt decimale nummering (bijv. 3.1).
**Wat het doet:** Voegt fase `N.1` in na fase `N` in ROADMAP.md; bestaande fasen (N+1, N+2, ...) houden hun nummers.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:insert-phase 3 "API abstractielaag"
/gsd:insert-phase 2 "Security hardening"
```

#### Deep dive

Gebruikt `phase insert` gsd-tools command:
```bash
node gsd-tools.cjs phase insert 3 "API abstractielaag"
```

**Decimale nummering:** Fase 3.1 wordt ingevoegd. Als 3.1 al bestaat, wordt 3.2 gebruikt. Zie [../01-architectuur/phase-numbering.md](../01-architectuur/phase-numbering.md) voor het `comparePhaseNum()` algoritme.

**Tip:** Gebruik `insert-phase` (tussenvoegen) in plaats van `add-phase` (achteraan) als het werk blokkerend is voor een bestaande fase.

---

### /gsd:remove-phase

**Wanneer:** Als gepland werk toch niet nodig blijkt te zijn, en de fase nog niet gestart is.
**Waarom:** Ruimt de roadmap op; hernummert fasen zodat er geen gaten ontstaan.
**Wat het doet:** Verwijdert de fase uit ROADMAP.md en hernummert alle volgende fasen.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:remove-phase 4
/gsd:remove-phase 3.1
```

#### Deep dive

Gebruikt `phase remove` gsd-tools command:
```bash
node gsd-tools.cjs phase remove 4
# of: node gsd-tools.cjs phase remove 4 --force  (als fase-directory bestaat)
```

**Beveiliging:** Als de fase-directory al bestanden bevat, vereist het `--force` flag. Bedoeld als bescherming tegen per ongeluk verwijderen van werk in uitvoering.

---

### /gsd:plan-milestone-gaps

**Wanneer:** Na `audit-milestone` als er gaps gevonden zijn die nieuwe fasen vereisen.
**Waarom:** Converteert audit-bevindingen direct naar uitvoerbare fasen in de roadmap.
**Wat het doet:** Leest het audit-rapport, identificeert gaps, maakt nieuwe fase-entries aan in ROADMAP.md.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:plan-milestone-gaps
```

#### Deep dive

Leest het meest recente audit-rapport (gegenereerd door `audit-milestone`). Per gap:
1. Analyseert scope en impact
2. Maakt een nieuwe fase aan via `phase add` of `phase insert`
3. Schrijft een beknopte fase-omschrijving met doelen

Typische use case: `audit-milestone` → `plan-milestone-gaps` → `plan-phase N` → `execute-phase N` → opnieuw `audit-milestone`.

---

## Categorie 7: Milestone Afsluiting

---

### /gsd:audit-milestone

**Wanneer:** Als je denkt dat alle fasen klaar zijn en je wilt controleren of alles echt gedekt is.
**Waarom:** Cross-checkt alle requirements uit REQUIREMENTS.md tegen de uitgevoerde fasen; vindt gaps.
**Wat het doet:** Spawnt een audit-agent die systematisch alle requirements doorloopt, controleert of ze gebouwd en geverifieerd zijn, en een rapport schrijft met gaps.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:audit-milestone
```

#### Deep dive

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

### /gsd:complete-milestone

**Wanneer:** Nadat `audit-milestone` groen is en alle requirements gedekt zijn.
**Waarom:** Formeel afsluiten: archiveren, git-tag aanmaken, retrospective schrijven.
**Wat het doet:** Archiveert `.planning/` naar `.planning/archive/vN.M/`, maakt git-tag, schrijft MILESTONES.md, reset STATE.md voor nieuwe milestone.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:complete-milestone
```

#### Deep dive

Gebruikt `init milestone-op` voor context loading.

**Stappen:**
1. `milestone complete <version>` gsd-tools command
2. Verplaatst huidige fasen naar `.planning/archive/vN.M/`
3. Maakt git-tag `vN.M`
4. Schrijft retrospective in MILESTONES.md
5. Reset STATE.md voor nieuwe milestone

**Beveiliging:** Als `all_phases_complete` = false (fasen zonder SUMMARY.md), vraagt bevestiging vóór afsluiting.

---

## Categorie 8: Sessie Management

---

### /gsd:progress

**Wanneer:** Altijd; dit is je startpunt voor elke werksessie.
**Waarom:** Toont exact waar je staat: huidige fase, volgende stap, voortgangsbalk, openstaande items.
**Wat het doet:** Analyseert .planning/ structuur op disk, berekent voortgang, en geeft een concrete aanbeveling voor de volgende actie.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:progress
/gsd:progress --json
```

#### Deep dive: init compound command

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

### /gsd:resume-work

**Wanneer:** Na een pauze of na het starten van een nieuwe chat: om werk te hervatten met volledige context.
**Waarom:** Laadt alle relevante context (STATE.md, lopende fase, open items) om snel te kunnen doorgaan.
**Wat het doet:** Controleert of er een onderbroken agent is, laadt PROJECT.md + STATE.md + ROADMAP.md, suggereert concrete volgende stap.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:resume-work
```

#### Deep dive: init compound command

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

### /gsd:pause-work

**Wanneer:** Als je stopt met werken en context wilt bewaren voor de volgende sessie.
**Waarom:** Slaat de huidige werkstatus op zodat `resume-work` precies weet waar te hervatten.
**Wat het doet:** Schrijft een "Paused At" entry in STATE.md met een beschrijving van de huidige staat.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:pause-work
/gsd:pause-work "halverwege execute-phase 3, plan 2 nog te doen"
```

#### Deep dive

Geen eigen init compound command. Lichtgewicht write naar STATE.md:
```bash
node gsd-tools.cjs state record-session --stopped-at "beschrijving"
```

Optioneel: schrijft een `resume-context.md` bestand in de huidige fase-directory met details over open items.

---

### /gsd:debug

**Wanneer:** Voor hardnekkige bugs die je wilt onderzoeken over meerdere `/clear` heen.
**Waarom:** Een debug-sessie die overleeft na `/clear`: context wordt op disk bewaard, niet alleen in geheugen.
**Wat het doet:** Maakt een debug-sessie-bestand aan in `.planning/`, spawnt parallelle debug-agents, schrijft bevindingen persistent.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:debug "JWT tokens verlopen na 5 minuten ipv 24 uur"
/gsd:debug "intermittente race condition in de upload handler"
```

#### Deep dive

Maakt een debug-sessie bestand aan: `.planning/debug-{timestamp}.md`.

**Agent spawning:** Parallelle debug-agents (elk met frisse context):
- Agent 1: Reproductie van het probleem
- Agent 2: Code-analyse en hypothesen
- Agent 3: Environment en configuratie-check

De orchestrator aggregeert bevindingen en schrijft ze naar het debug-sessie-bestand. Na `/clear` kan de sessie hervat worden door het bestand te lezen.

---

## Categorie 9: Configuratie

---

### /gsd:settings

**Wanneer:** Bij eerste inrichting van een project, of als je voorkeuren wilt wijzigen.
**Waarom:** Alle GSD-instellingen interactief beheren via een menugestuurde interface.
**Wat het doet:** Toont alle configuratie-opties met huidige waarden; laat je ze interactief aanpassen; schrijft naar `.planning/config.json`.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:settings
```

#### Deep dive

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

### /gsd:set-profile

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

#### Deep dive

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

**`inherit` vs `opus`:** GSD gebruikt altijd `inherit` intern — nooit de string `"opus"`. Dit erft de door de gebruiker geconfigureerde Claude-versie. Zie [../01-architectuur/gsd-tools-anatomie.md](../01-architectuur/gsd-tools-anatomie.md) voor het `resolveModelInternal()` mechanisme.

---

### /gsd:health

**Wanneer:** Als GSD-commando's onverwacht falen, of als je vermoedt dat de `.planning/` structuur beschadigd is.
**Waarom:** Detecteert en repareert automatisch structuurproblemen zonder handmatig ingrijpen.
**Wat het doet:** Controleert of alle verplichte bestanden en directories aanwezig zijn; met `--repair` worden problemen automatisch gefixd.
**Varianten:** geen
**Voorbeeld:**
```
/gsd:health
/gsd:health --repair
```

#### Deep dive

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

## Aanvullende Commando's

De volgende commando's zijn beschikbaar maar minder frequent gebruikt:

---

### /gsd:help

**Wanneer:** Als je een snelle overzicht wilt van alle commando's direct in Claude Code.
**Waarom:** Laadt de GSD-HANDLEIDING.md inline — geen browser of externe documentatie nodig.
**Wat het doet:** Toont de GSD-HANDLEIDING.md met alle commando-beschrijvingen en use cases.
**Voorbeeld:**
```
/gsd:help
```

---

### /gsd:update

**Wanneer:** Om GSD zelf bij te werken naar een nieuwere versie.
**Waarom:** Houdt het GSD-framework actueel met de laatste workflows en gsd-tools.
**Wat het doet:** Controleert voor updates in de GSD-installatie (`~/.claude/get-shit-done/`).
**Voorbeeld:**
```
/gsd:update
```

---

### /gsd:cleanup

**Wanneer:** Als tijdelijke bestanden, afgebroken sessies of overbodige debug-logs opruiming nodig hebben.
**Waarom:** Houdt de `.planning/` directory overzichtelijk.
**Wat het doet:** Verwijdert tijdelijke bestanden, verouderde cache-bestanden, en opruimen van afgebroken agent-sessies.
**Voorbeeld:**
```
/gsd:cleanup
```

---

### /gsd:transition

**Wanneer:** Bij het migreren van een bestaand GSD-project naar een nieuwere GSD-versie.
**Waarom:** Verwerkt breaking changes in de .planning/ structuur zonder handmatige migratie.
**Wat het doet:** Voert migratiescripts uit die de .planning/ structuur aanpassen aan de nieuwe versie.
**Voorbeeld:**
```
/gsd:transition
```

---

### /gsd:discovery-phase

**Wanneer:** Voor een gestructureerde discovery-fase bij grote of complexe projecten.
**Waarom:** Dieper dan `research-phase`: voert ook stakeholder-interviews, requirements-extractie, en architectuuroefeningen uit.
**Wat het doet:** Spawnt meerdere gespecialiseerde research-agents voor een grondige analyse voor de planning begint.
**Voorbeeld:**
```
/gsd:discovery-phase 1
```

---

### /gsd:verify-phase

**Wanneer:** Als je een specifieke fase wilt verifiëren na uitvoering (alternatief voor verify-work).
**Waarom:** Fase-brede verificatie via VERIFICATION.md criteria (technisch) versus UAT (user-facing).
**Wat het doet:** Voert de verificatiecriteria uit die in VERIFICATION.md zijn vastgelegd.
**Voorbeeld:**
```
/gsd:verify-phase 2
```

---

### /gsd:check-todos / /gsd:add-todo

**Wanneer:** Om openstaande technische schuld, ideeën, of deferred items te beheren.
**Waarom:** Houdt losse eindjes bij die niet in de fase-planning passen maar ook niet vergeten mogen worden.
**Wat het doet:** `add-todo` voegt een todo toe aan `.planning/todos/pending/`. `check-todos` toont alle openstaande todos.
**Voorbeeld:**
```
/gsd:check-todos
/gsd:add-todo "Upgrade TypeScript naar v5.4 na fase 3"
```

---

## Cross-referenties

Voor het begrijpen van de interne mechanismen achter deze commando's:

- **Init compound commands in detail:** [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — stap 3 beschrijft het init-mechanisme volledig
- **Hoe models worden gekozen:** [../01-architectuur/gsd-tools-anatomie.md](../01-architectuur/gsd-tools-anatomie.md) — `resolveModelInternal()` en MODEL_PROFILES
- **@file: protocol bij grote JSON:** [../01-architectuur/command-flow.md](../01-architectuur/command-flow.md) — stap 3b beschrijft het fallback-mechanisme
- **STATE.md bijhouden:** De meeste commando's roepen na afloop `state advance-plan` en `roadmap update-plan-progress` aan — zie gsd-tools-anatomie voor de State CRUD commands
