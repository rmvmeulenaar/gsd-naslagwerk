# ARCH-01: Volledige Command Flow

> Rode draad van het naslagwerk. Elk GSD-commando volgt dezelfde zeven stappen.
> Alle andere architectuurpagina's beschrijven een subsysteem van deze flow.

---

## Scenario: wat gebeurt er als je `/gsd:execute-phase 1` typt?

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

## Flow diagram: zeven stappen van commando tot output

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

## Stap 3 in detail: het init compound command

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

## De drie lagen van GSD

De command flow is georganiseerd in drie lagen die elk een eigen verantwoordelijkheid hebben:

| Laag | Wat | Voorbeeld |
|------|-----|-----------|
| **Commando** | `/gsd:X` in Claude Code | `/gsd:execute-phase 1` |
| **Workflow** | Markdown-bestand met instructies voor de orchestrator | `execute-phase.md` |
| **Agent** | Claude-instantie die een specifieke taak uitvoert | `gsd-executor`, `gsd-verifier` |

De workflow-laag bevat nooit code. Het zijn instructiebestanden (Markdown met XML-tags) die de orchestrator vertellen welke gsd-tools commands te draaien, welke agents te spawnen, en hoe de output te verwerken.

---

## De drie agent-types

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

## Stap 3b: hoe de orchestrator de init output consumeert

Wanneer de init-output groter is dan 50KB, schrijft `gsd-tools.cjs` naar een tijdelijk bestand en output alleen het pad met een `@file:` prefix. Elke workflow vangt dit op met hetzelfde patroon:

```bash
# execute-phase.md -- standaard init patroon in ALLE GSD workflows
INIT=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" init execute-phase "${PHASE_ARG}")
if [[ "$INIT" == @file:* ]]; then INIT=$(cat "${INIT#@file:}"); fi
# Nu bevat $INIT altijd de volledige JSON, ongeacht de grootte
```

Dit patroon staat letterlijk in elke GSD-workflow die een init compound command gebruikt. Het is de standaard manier om met grote JSON-payloads om te gaan. Zie [ARCH-07: @file: Protocol](../02-subsystemen/at-file-protocol.md) voor de implementatie in `core.cjs`.

---

## Waarom init compound commands bestaan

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

## Zie ook

- [gsd-tools-anatomie.md](gsd-tools-anatomie.md) — de CLI die alle init compound commands implementeert (stap 3)
- [../02-subsystemen/state-management.md](../02-subsystemen/state-management.md) — hoe STATE.md wordt bijgewerkt na stap 7
- [../02-subsystemen/model-selectie.md](../02-subsystemen/model-selectie.md) — hoe `resolveModelInternal()` het juiste model bepaalt per agent-type
- [../02-subsystemen/at-file-protocol.md](../02-subsystemen/at-file-protocol.md) — het `@file:` mechanisme voor grote init-outputs (stap 3b)
- [../02-subsystemen/context-rot.md](../02-subsystemen/context-rot.md) — waarom agents een frisse context krijgen en orchestrators lean blijven
