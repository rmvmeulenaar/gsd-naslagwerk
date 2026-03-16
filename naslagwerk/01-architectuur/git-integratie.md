# Git Integratie

## Scenario

Je executor agent heeft plan 01 afgerond. Nu moet het werk gecommit worden. Maar wacht — staat `.planning/` in `.gitignore`? En is `commit_docs` wel op `true` gezet? GSD's commit-wrapper controleert beide voorwaarden voordat er ook maar één bestand gestaged wordt.

---

## De Commit Wrapper: `cmdCommit()`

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

## De `--no-index` Truc: `isGitIgnored()`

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

## Drie Branch Strategieën

GSD ondersteunt drie manieren om branches te beheren. De strategie wordt ingesteld via `branching_strategy` in `config.json`:

| Strategie | Waarde | Branch aangemaakt | Naam template |
|-----------|--------|-------------------|---------------|
| Geen (standaard) | `none` | Nooit — werk gaat op huidige branch | n.v.t. |
| Per fase | `phase` | Bij start van elke fase | `phase_branch_template` |
| Per milestone | `milestone` | Bij start van elke milestone | `milestone_branch_template` |

### `none` (standaard)

Geen branch management. GSD commit direct op de actieve branch. Geschikt voor projecten die hun eigen branching-strategie hanteren buiten GSD.

### `phase`

```json
{
  "branching_strategy": "phase",
  "phase_branch_template": "gsd/{phase}-{slug}"
}
```

Elke fase krijgt een eigen branch. Template-variabelen: `{phase}` (fase-nummer zoals `01`), `{slug}` (slugified fase-naam). Voorbeeld: `gsd/01-fundament`.

### `milestone`

```json
{
  "branching_strategy": "milestone",
  "milestone_branch_template": "milestone/{milestone}-{slug}"
}
```

Alle fasen binnen een milestone werken op dezelfde branch. Template-variabelen: `{milestone}` (versienummer), `{slug}` (slugified milestone-naam). Voorbeeld: `milestone/1.0-mvp`.

---

## Branch Naam Pre-Computation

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

## Zie ook

- [config-systeem.md](config-systeem.md) — `commit_docs` en `branching_strategy` configuratiesleutels
- [command-flow.md](command-flow.md) — Waar de commit-stap in de uitvoeringsflow zit
