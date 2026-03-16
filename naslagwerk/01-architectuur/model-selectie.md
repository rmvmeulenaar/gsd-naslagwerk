# Model Selectie — Welk model krijgt welke agent?

**ARCH-05** | Categorie: Runtime-gedrag | Gerelateerd: [Config Systeem](config-systeem.md), [Command Flow](command-flow.md)

---

## Scenario: van commando naar model

Je draait `/gsd:execute-phase 3` op het `balanced` profiel. Welk model krijgt de executor? En de verifier?

Wat er achter de schermen gebeurt:

1. De orchestrator leest `.planning/config.json` en vindt `"model_profile": "balanced"`
2. Er zijn geen `model_overrides` ingesteld voor `gsd-executor`
3. GSD zoekt `gsd-executor` op in de MODEL_PROFILES tabel → **sonnet**
4. De verifier (`gsd-verifier`) wordt ook opgezocht → **sonnet**
5. Beide agents worden gespawnd met hun respectievelijke modellen

Wil je de executor tijdelijk op opus zetten? Dan lees je de sectie [Override mechanisme](#override-mechanisme).

---

## De volledige MODEL_PROFILES matrix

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

## Code snippet: resolveModelInternal()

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

## Het 'inherit' mysterie — waarom niet gewoon 'opus'?

Je ziet in de code dat elke keer dat het resultaat `'opus'` zou zijn, er in plaats daarvan `'inherit'` wordt teruggegeven. Waarom?

**Reden:** Claude Code's `"opus"` string verwijst naar een specifieke modelversie. Organisaties (via Anthropic Console) kunnen oudere opus-versies blokkeren terwijl ze nieuwere toestaan. Als GSD letterlijk `"opus"` zou meegeven aan een Task-aanroep, zou die falen bij gebruikers van wie de organisatie die specifieke versie heeft geblokkeerd.

Door `"inherit"` terug te geven erft de gespawnde agent het model dat de gebruiker zelf heeft geconfigureerd in zijn Claude Code sessie — doorgaans de nieuwste opus. Zo werkt GSD in alle organisatieomgevingen zonder aanpassingen.

Bron: `references/model-profiles.md` regels 92-93:
> "GSD returns `'inherit'` for opus-tier agents, causing them to use whatever opus version the user has configured in their session."

---

## Override mechanisme

Je kunt voor specifieke agents het profielmodel overschrijven zonder het hele profiel te wisselen.

**Via CLI:**
```bash
node "./.claude/get-shit-done/bin/gsd-tools.cjs" config set model_overrides.gsd-executor opus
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

## Profiel filosofie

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

## Zie ook

- [Config Systeem](config-systeem.md) — `model_profile` en `model_overrides` config keys, hoe je profielen permanent instelt
- [Command Flow](command-flow.md) — waar `resolveModelInternal()` wordt aangeroepen in de orchestratorflow, hoe het model als parameter aan Task wordt meegegeven
