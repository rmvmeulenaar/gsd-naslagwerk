# Phase 3: Geavanceerde Patronen — Research

**Researched:** 2026-03-16
**Domain:** GSD framework advanced patterns — documentation writing
**Confidence:** HIGH

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

- **Gewogen diepte naar complexiteit**: zware patronen (PAT-01, PAT-02, PAT-05, PAT-06) krijgen 1500+ woorden met uitgebreide code excerpts; lichtere patronen (PAT-04, PAT-07) krijgen compacte behandeling (~600-800 woorden); medium patronen (PAT-03, PAT-08) ergens daartussenin
- **Recovery format (PAT-05)**: beslisboom bovenaan als navigatiehulp (tekstueel if-then-else), dan scenario-uitwerkingen eronder voor begrip
- **Elk patroon levert minimaal één kopieerbaar blok**: config.json snippet, CLAUDE.md regel, workflow override, of commando-reeks — copy-paste klaar

### Claude's Discretion

- Exacte clustering van patronen over wiki-bestanden (1 bestand per patroon of logische groepen)
- Welke code excerpts uit core.cjs/gsd-tools.cjs het meest illustratief zijn per patroon
- Volgorde van scenario's in de recovery beslisboom
- Hoe diep MCP-integratie gaat (beschrijvend vs hands-on)

### Deferred Ideas (OUT OF SCOPE)

- Wiki cross-link validatie en index generatie — Phase 4
- Doorlopend boekformat samenstelling — Phase 4
- PDF generatie en Engelse vertaling — Phase 4
- Changelog met versienummer — Phase 4
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| PAT-01 | Model selectie optimalisatie: wanneer opus vs sonnet vs haiku per fase en taaktype | MODEL_PROFILES matrix + resolveModelInternal() volledig gelezen uit core.cjs; filosofie per profiel gedocumenteerd |
| PAT-02 | Waves systeem: parallel vs sequentieel, plan indexing, wanneer wat | execute-phase.md workflow volledig gelezen; wave discovery, dependency-analyse, parallel spawning mechanisme gedocumenteerd |
| PAT-03 | CLAUDE.md en REVIEW.md als stuurinstrument voor GSD-gedrag | execute-plan context loading gedocumenteerd; CLAUDE.md wordt geladen door elke executor-agent; patroon uit NSW-06 bevestigd |
| PAT-04 | MCP server combinaties met GSD workflows | Context7 gebruik in discovery-phase.md en discuss-phase.md; brave_search config in core.cjs; beperkte maar concrete integratiepunten |
| PAT-05 | Vastgelopen fase recovery: escalatie, alternatieve aanpak, fallback patronen | Gap-closure cyclus volledig gedocumenteerd in execute-phase.md; debug scenario walkthrough gelezen; recovery stroom helder |
| PAT-06 | Token management: model profiles, haiku voor mechanische taken, cost optimalisatie | MODEL_PROFILES gelezen; profiel-filosofie gedocumenteerd; override mechanisme geverifieerd uit resolveModelInternal() |
| PAT-07 | Auto-advance chains (--auto mode) uitgelegd met workflow | plan-phase.md stap 14 + execute-phase.md offer_next volledig gelezen; _auto_chain_active + workflow.auto_advance mechanisme gedocumenteerd |
| PAT-08 | Hooks systeem patronen: automatische acties bij events, praktische voorbeelden | hooks.md uit Phase 1 gelezen; SessionStart hook, state json polling, git hooks patronen gedocumenteerd |
</phase_requirements>

---

## Summary

Phase 3 documenteert 8 geavanceerde GSD-patronen voor gevorderde gebruikers die het framework willen optimaliseren. De broncode is volledig beschikbaar en geverifieerd — alle technische claims kunnen direct worden teruggevoerd op `core.cjs`, `gsd-tools.cjs`, `execute-phase.md` en `plan-phase.md`.

De patronen vallen in twee clusters: **optimalisatie-patronen** (PAT-01, PAT-06 model/token management; PAT-02, PAT-07 waves en auto-advance) en **stuur- en recovery-patronen** (PAT-03 CLAUDE.md als stuurinstrument; PAT-05 recovery; PAT-08 hooks; PAT-04 MCP). Deze clustering is logisch voor wiki-bestandsindeling maar elke patroon-pagina moet ook standalone bruikbaar zijn.

De centrale uitdaging van Phase 3 is diepte-verdeling: PAT-01/06 overlappen sterk op model-selectie, PAT-02/07 op waves en auto-advance. De oplossing is bewuste cross-linking — PAT-01 legt de matrix uit, PAT-06 legt de kostenoptimalisatie-logica uit. PAT-02 legt waves uit, PAT-07 legt auto-advance uit als de mode die waves ketting-schakelt.

**Primary recommendation:** Schrijf 8 bestanden (1 per PAT) in `naslagwerk/03-patronen/`, elk met een kopieerbaar blok dat de lezer direct kan gebruiken, en cross-link bewust naar de Phase 1 architectuur-pagina's die de basis documenteerden.

---

## Standard Stack

### Core Documentation Conventions

| Conventie | Toepassing | Bron |
|-----------|-----------|------|
| Geannoteerde code excerpts | `// ← uitleg` inline in code blocks | Phase 1 beslissing, consistent toegepast |
| Use-case driven opbouw | Concreet scenario eerst, dan systematische uitleg | Phase 1 beslissing, consistent toegepast |
| Copy-paste blokken | config.json snippets, CLAUDE.md regels, commando-reeksen | Phase 2 NSW-06 patroon bewezen effectief |
| Twee-lagen format | Referentiekaart (compact) + deep dive sectie | Phase 1 P05 beslissing |
| Verwachte-output blokken | Exacte GSD-banners met [Placeholder] voor variabele content | Phase 2 P01 beslissing |

### Bestandsindeling

```
naslagwerk/
├── 03-patronen/
│   ├── model-selectie-optimalisatie.md     # PAT-01 (zwaar, 1500+ woorden)
│   ├── waves-systeem.md                    # PAT-02 (zwaar, 1500+ woorden)
│   ├── claude-md-als-stuurinstrument.md    # PAT-03 (medium)
│   ├── mcp-integratie.md                   # PAT-04 (compact, ~600-800 woorden)
│   ├── vastgelopen-fase-recovery.md        # PAT-05 (zwaar, 1500+ woorden)
│   ├── token-management.md                 # PAT-06 (zwaar, 1500+ woorden)
│   ├── auto-advance-chains.md              # PAT-07 (compact, ~600-800 woorden)
│   └── hooks-patronen.md                  # PAT-08 (medium)
```

Elke pagina is standalone bruikbaar en cross-linkt naar relevante Phase 1 architectuur-pagina's.

---

## Architecture Patterns

### Patroon-paginastructuur: referentie + diepte

Elk bestand volgt dezelfde structuur:

```
# [Patroon naam]

[1-2 regel badge: PAT-XX | Categorie | Gerelateerd: links]

## Scenario (concreet probleem)
[2-3 alinea's: wanneer gebruik je dit, wat gaat er mis zonder dit patroon]

## [Kerninhoud — afhankelijk van patroon type]

## Kopieerbaar template
[Het copy-paste blok dat de lezer direct kan gebruiken]

## Zie ook
[Cross-links naar architectuur, andere patronen, recepten]
```

### PAT-01: Model Selectie Optimalisatie

**Kerninhoud:** De volledig geannoteerde MODEL_PROFILES matrix (12 agents × 3 profielen) met uitleg van de filosofie achter elke keuze. Waarom krijgt `gsd-planner` ook in `balanced` opus? Waarom krijgt `gsd-codebase-mapper` in `balanced` haiku? De beslisregels.

**Overlap met Phase 1:** `model-selectie.md` documenteerde de matrix en `resolveModelInternal()`. PAT-01 gaat dieper op **wanneer je welk profiel kiest** per fase en taaktype — de optimalisatielaag bovenop de basis.

**Kopieerbaar template:**
```json
// config.json: switch naar quality voor architectuurfase
{
  "model_profile": "quality"
}

// Of gerichte override zonder profielswitch:
{
  "model_overrides": {
    "gsd-executor": "opus"
  }
}
```

**Beslisregels voor profiel per fase:**
- Research/architectuurfase met veel onzekerheid → `quality`
- Standaardfase → `balanced` (default)
- Bulk schrijf- of codeerwerk → `budget`
- Specifieke agent upgraden zonder profielswitch → `model_overrides`

### PAT-02: Waves Systeem

**Kerninhoud:** Hoe PLAN.md frontmatter-velden `wave` en `depends_on` de executievolgorde bepalen. Hoe `phase-plan-index` de plannen groepeert. Wanneer parallelisatie helpt vs schaadt.

**Kritieke broncode (execute-phase.md):**
```bash
# Wave discovery via gsd-tools
PLAN_INDEX=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" phase-plan-index "${PHASE_NUMBER}")
# Geeft: { waves: { "1": ["01-01", "01-02"], "2": ["01-03"] }, plans: [...] }
```

**Wave-indeling logica:**
- Wave 1: onafhankelijke plannen (geen `depends_on`)
- Wave N+1: plannen die afhankelijk zijn van Wave N-resultaten
- Binnen een wave: parallel als `parallelization: true` in config, sequentieel als `false`
- Checkpoint-plannen (`autonomous: false`): pauzeren de wave voor menselijke verificatie

**Kopieerbaar template (PLAN.md frontmatter):**
```yaml
---
wave: 2
depends_on: ["01-01", "01-02"]
autonomous: true
---
```

### PAT-03: CLAUDE.md als Stuurinstrument

**Kerninhoud:** Hoe CLAUDE.md-regels doorwerken in elke agent-sessie. Executor-agents lezen `./CLAUDE.md` expliciet bij elke plan-executie. REVIEW.md-patronen als alternatief voor lossere richtlijnen.

**Broncode bewijs (execute-phase.md regel 132):**
```
- ./CLAUDE.md (Project instructions, if exists — follow project-specific guidelines and coding conventions)
```

**Patroon:** CLAUDE.md-regels zijn instructies aan de agent, niet aan de gebruiker. Formuleer als imperatieven:
```
# CLAUDE.md: kwaliteitsgate voor wetenschappelijk werk
STOP als een claim zonder verifieerbare bron verschijnt.
Markeer alle onzekere claims met [ONZEKER: bronverificatie vereist].
```

**Cross-link:** PAT-03 bouwt voort op NSW-06 gates patroon (wetenschappelijk-onderzoek.md).

### PAT-04: MCP Server Combinaties

**Scope:** Compact (~600-800 woorden). GSD integreert met twee MCP-mechanismen: Context7 voor library docs en Brave Search voor web-research. Beschrijvend van aard — wat werkt, hoe activeer je het.

**Context7 integratie:**
- Gebruikt door `gsd-phase-researcher` en `gsd-project-researcher` in discovery-flows
- Tool calls: `mcp__context7__resolve-library-id` + `mcp__context7__query-docs`
- Activatie: Context7 MCP moet geconfigureerd zijn in Claude Code settings

**Brave Search integratie:**
- Config-veld `brave_search: true` in `.planning/config.json`
- Activatie: Brave API key in `~/.gsd/brave_api_key` of `$BRAVE_API_KEY` env var
- Gebruik: `gsd-tools websearch "query" --limit 10 --freshness week`
- Fallback: ingebouwde WebSearch tool als brave_search: false

**Kopieerbaar template:**
```json
// config.json: activeer brave search
{
  "brave_search": true
}
```

### PAT-05: Vastgelopen Fase Recovery

**Kerninhoud:** Beslisboom + 4 uitgewerkte scenario's. Dit is de analytische tegenhanger van het procedurele recept (REC-02).

**Beslisboom structuur (bovenaan de pagina):**
```
Fase werkt niet → wat is de situatie?

├── execute-phase mislukt tijdens uitvoering
│   ├── SUMMARY.md ontbreekt → agent gecrasht → herstart execute-phase (hervat automatisch)
│   └── classifyHandoffIfNeeded error → Claude Code bug → spot-check: summary bestaat + commits aanwezig → behandel als succes
│
├── execute-phase klaar maar verify-work vindt gaps
│   ├── 1-2 gaps → gap-closure cyclus: diagnose → plan --gaps → execute --gaps-only → verify
│   └── 3+ gaps of structureel probleem → /gsd:debug voor hypothese-analyse
│
├── gap-closure cyclus herhaalt zich (3+ pogingen, zelfde gap)
│   ├── Stop de cyclus
│   ├── Lees .planning/debug/ voor sessie-logs
│   └── Fundamenteel andere aanpak vereist (architectureel?)
│
└── Alle debug-agents komen inconclusive terug
    └── Systemisch probleem → /gsd:health → handmatige inspectie
```

**Scenario-uitwerkingen** (elk ~300 woorden met exacte commando-reeksen):
1. classifyHandoffIfNeeded false failure
2. Gap-closure cyclus: standaard stroom
3. Hardnekkige gap na 3 pogingen: escalatiestroom
4. Incomplete wave recovery: herstart

**Kopieerbaar template (escalatie-reeks):**
```
/gsd:verify-work N        ← wat is kapot?
/gsd:diagnose-issues      ← waarom kapot? (parallel)
/gsd:plan-phase N --gaps  ← fix-plannen
/gsd:execute-phase N --gaps-only ← fixes uitvoeren
/gsd:verify-work N        ← opnieuw controleren

Als dit 3x mislukt voor dezelfde gap:
/gsd:debug "exacte probleembeschrijving"
```

### PAT-06: Token Management

**Kerninhoud:** De kostenoptimalisatie-logica achter MODEL_PROFILES. Welke agents KUNNEN haiku draaien (mechanisch werk) en welke NIET (strategische redenering). Wanneer switch je profiel. Override vs profiel.

**Kernonderscheid:**

| Agent | Haiku geschikt? | Reden |
|-------|----------------|-------|
| gsd-codebase-mapper | Ja (`balanced` al haiku) | Puur lezen + structureren |
| gsd-research-synthesizer | Ja (`quality` = sonnet) | Volgt expliciete instructies |
| gsd-verifier | Nee (sonnet minimum in quality) | Goal-backward redeneren vereist |
| gsd-planner | Nee (opus in quality + balanced) | Architectuurbeslissingen |
| gsd-executor | Nee (sonnet minimum) | Complexe multi-stap uitvoering |

**Overlap met PAT-01:** PAT-01 documenteert de matrix en profiel-filosofie. PAT-06 documenteert de kostenoptimalisatie-strategie — wanneer je downgrades, wanneer niet, wat de werkelijke impact is.

**Cross-link:** PAT-06 verwijst naar `model-profiel-optimaliseren.md` (REC-07) voor de procedurele stappen.

### PAT-07: Auto-Advance Chains

**Scope:** Compact (~600-800 woorden). Twee mechanismen: `--auto` flag (eenmalig) en `workflow.auto_advance: true` (persistent). Hoe ze samenwerken via `_auto_chain_active`.

**De drie lagen (uit plan-phase.md stap 14):**
```bash
# Ephemere vlag (actieve keten)
AUTO_CHAIN=$(config-get workflow._auto_chain_active)

# Persistente voorkeur (altijd auto)
AUTO_CFG=$(config-get workflow.auto_advance)

# Stap-vlag (dit commando)
# Aanwezig als --auto in $ARGUMENTS
```

Trigger als één van de drie `true` is: plan-phase lanceert execute-phase via Skill-tool (niet Task) om nesting te voorkomen.

**Waarom Skill, niet Task?** Nested Task-sessies veroorzaken runtime-freezes door te diepe nesting. Skill houdt de keten plat.

**Kopieerbaar template:**
```json
// config.json: altijd auto-advance
{
  "workflow": {
    "auto_advance": true
  }
}
```

Of éénmalig: `/gsd:plan-phase 3 --auto`

**Stopconditie:** Auto-advance stopt bij gaps (`GAPS FOUND`) of `human-action` checkpoints — dingen die menselijke input vereisen.

### PAT-08: Hooks Patronen

**Scope:** Medium. Eerlijk documenteren wat er IS (niet wat je zou verwachten).

**Wat er IS:**
1. Claude Code SessionStart hook (GSD update-checker)
2. `state json` als read-interface voor externe scripts
3. `workflow._auto_chain_active` als event propagation vlag

**Drie praktische patronen:**
- Polling via `state json` (bash script voorbeeld)
- CI/CD via git post-commit hook (detecteert `docs(` prefix)
- Shell alias wrapper voor post-execute scripts

**Cross-link:** PAT-08 verwijst naar `hooks.md` in `01-architectuur/` voor de volledige technische achtergrond.

---

## Don't Hand-Roll

| Probleem | Bouw NIET zelf | Gebruik Bestaand | Reden |
|----------|---------------|-----------------|-------|
| Model-selectie matrix | Geen eigen lookup tabel | MODEL_PROFILES uit core.cjs (kopieer exact) | Waarden zijn geverifieerd broncode; afwijkingen veroorzaken discrepanties |
| Wave discovery logica | Geen eigen wave-parser | `phase-plan-index` commando + resultaat documenteren | De logica in phase.cjs is niet triviaal; documenteer het resultaat niet de implementatie |
| Auto-advance vlaglogica | Geen eigen flow-diagram | Kopieer exact de drie-lagen logica uit plan-phase.md stap 14 | Subtiele volgorde: chain flag eerst clearen, dan lezen |
| Recovery commando-reeksen | Geen eigen volgorde bedenken | Kopieer exact uit execute-phase.md + vastgelopen-fase.md | Volgorde is functioneel: diagnose VOOR plan --gaps, anders geen root causes |
| Hooks-patronen | Geen eigen hooks API documenteren | Documenteer de drie bestaande mechanismen eerlijk | GSD heeft GEEN eigen hook-registratie systeem (zie hooks.md Phase 1 beslissing) |

**Key insight:** De waarde van dit naslagwerk is technische correctheid vanuit broncode. Elk zelfbedacht alternatief dat afwijkt van de broncode is een latente fout.

---

## Common Pitfalls

### Pitfall 1: Model-waarden verwisselen

**Wat gaat er mis:** `gsd-planner` balanced is `opus` (niet sonnet), `gsd-codebase-mapper` balanced is `haiku` (niet sonnet). Deze twee wijken af van het patroon.

**Waarom het gebeurt:** Lezer neemt aan dat "balanced = sonnet voor iedereen". Dat klopt niet voor gsd-planner (architects need depth) en gsd-codebase-mapper (pure reading needs no reasoning).

**Hoe te vermijden:** Gebruik de matrix uit core.cjs regels 18-31 verbatim. Voeg een "Opvallende keuzes" sectie toe die expliciet de uitzonderingen benoemt.

**Verificatie:** `grep -A20 "MODEL_PROFILES = {" ~/.claude/get-shit-done/bin/lib/core.cjs`

### Pitfall 2: `inherit` uitleggen als implementatiedetail, niet als feature

**Wat gaat er mis:** Documentatie zegt "resolveModelInternal() geeft 'inherit' terug voor opus" als implementatiedetail. Lezer begrijpt niet waarom.

**Waarom het bestaat:** Organisaties via Anthropic Console kunnen specifieke opus-versies blokkeren. `'inherit'` geeft de agent het model dat de gebruiker in zijn sessie heeft geconfigureerd (doorgaans nieuwste opus). Dit is een bewuste compatibiliteitsfeature.

**Hoe te documenteren:** Leg de organisatie-incompatibiliteitsreden uit. Citeer `references/model-profiles.md` regels 92-93 als bron.

### Pitfall 3: Auto-advance vlaglogica verkeerd beschrijven

**Wat gaat er mis:** Documentatie zegt "als --auto → execute" maar mist dat `_auto_chain_active` eerst gecleard wordt bij handmatige start, en dat de Skill-tool (niet Task) gebruikt wordt.

**Waarom het cruciaal is:** Task zou nested sessies maken → runtime freeze. Skill houdt de keten plat. Dit is een architecturele beslissing die uitgelegd moet worden.

**Hoe te vermijden:** Citeer plan-phase.md stap 14 volledig, inclusief het "sync chain flag with intent" comment.

### Pitfall 4: Wave dependencies als optioneel beschrijven

**Wat gaat er mis:** Documentatie beschrijft `depends_on` als optioneel detail. Lezer stelt alle plannen op wave 1, agents proberen tegelijkertijd bestanden te schrijven die elkaars output verwachten.

**Waarom het kritisch is:** Parallelle agents met overlappende file writes produceren merge-conflicten en race conditions.

**Hoe te documenteren:** Geef een concreet voorbeeld van een verkeerde en een goede wave-indeling. Maak het gevolg van foute indeling zichtbaar.

### Pitfall 5: Hooks sterk overschatten

**Wat gaat er mis:** Documentatie impliceert dat GSD een rijke hooks-API heeft. Lezer zoekt `hooks.register()` of `on_phase_complete`. Bestaat niet.

**Waarom het relevant is:** STATE.md zegt "ARCH-10 hooks systeem beperkter dan verwacht in GSD". Phase 1 legde dit eerlijk vast.

**Hoe te documenteren:** Begin PAT-08 met de eerlijke statement uit hooks.md: "GSD heeft geen eigen event-driven hooks API." Dan: drie dingen die WEL bestaan.

---

## Code Examples

Geverifieerde patronen direct uit broncode:

### MODEL_PROFILES matrix (core.cjs:18-31)

```javascript
const MODEL_PROFILES = {
  'gsd-planner':              { quality: 'opus', balanced: 'opus',   budget: 'sonnet' },
  'gsd-roadmapper':           { quality: 'opus', balanced: 'sonnet', budget: 'sonnet' },
  'gsd-executor':             { quality: 'opus', balanced: 'sonnet', budget: 'sonnet' },
  'gsd-phase-researcher':     { quality: 'opus', balanced: 'sonnet', budget: 'haiku' },
  'gsd-project-researcher':   { quality: 'opus', balanced: 'sonnet', budget: 'haiku' },
  'gsd-research-synthesizer': { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku' },
  'gsd-debugger':             { quality: 'opus', balanced: 'sonnet', budget: 'sonnet' },
  'gsd-codebase-mapper':      { quality: 'sonnet', balanced: 'haiku', budget: 'haiku' },
  'gsd-verifier':             { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku' },
  'gsd-plan-checker':         { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku' },
  'gsd-integration-checker':  { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku' },
  'gsd-nyquist-auditor':      { quality: 'sonnet', balanced: 'sonnet', budget: 'haiku' },
};
```

### resolveModelInternal() (core.cjs:367-382)

```javascript
function resolveModelInternal(cwd, agentType) {
  const config = loadConfig(cwd);

  // Trap 1: kijk of er een per-agent override is ingesteld
  const override = config.model_overrides?.[agentType]; // ← leest model_overrides uit config.json
  if (override) {
    return override === 'opus' ? 'inherit' : override; // ← opus → 'inherit' voor org-compatibiliteit
  }

  // Trap 2: gebruik het actieve profiel
  const profile = config.model_profile || 'balanced';       // ← default is balanced
  const agentModels = MODEL_PROFILES[agentType];
  if (!agentModels) return 'sonnet';                         // ← onbekende agent: veilige fallback
  const resolved = agentModels[profile] || agentModels['balanced'] || 'sonnet';
  return resolved === 'opus' ? 'inherit' : resolved;         // ← ook hier: opus → 'inherit'
}
```

### Auto-advance vlaglogica (plan-phase.md stap 14)

```bash
# Sync chain flag met intent — wis ephemere vlag bij handmatige start
if [[ ! "$ARGUMENTS" =~ --auto ]]; then
  node "./.claude/get-shit-done/bin/gsd-tools.cjs" config-set workflow._auto_chain_active false
fi

# Lees beide vlaggen
AUTO_CHAIN=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" config-get workflow._auto_chain_active)
AUTO_CFG=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" config-get workflow.auto_advance)

# Als één van de drie triggers actief is:
# → start execute-phase via Skill (NIET Task — voorkomt runtime freeze door nesting)
Skill(skill="gsd:execute-phase", args="${PHASE} --auto --no-transition")
#       ↑ --no-transition: execute-phase geeft status terug, start geen nieuwe keten
```

### State json polling (voor externe scripts)

```bash
#!/bin/bash
# state json als read-interface — geen callback, actief pollen
while true; do
  STATUS=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json \
    | python3 -c "import sys,json; print(json.load(sys.stdin).get('status',''))")
  if [ "$STATUS" = "complete" ]; then
    echo "Fase klaar"
    break
  fi
  sleep 30
done
```

### Git post-commit hook (CI/CD koppeling)

```bash
#!/bin/bash
# .git/hooks/post-commit — detecteert GSD metadata commits
if git log -1 --pretty=%B | grep -q "^docs("; then
  echo "GSD metadata commit — trigger CI"
  # webhook, notificatie, etc.
fi
```

### loadConfig() defaults (core.cjs:70-84)

```javascript
const defaults = {
  model_profile: 'balanced',
  commit_docs: true,
  search_gitignored: false,
  branching_strategy: 'none',
  research: true,
  plan_checker: true,
  verifier: true,
  nyquist_validation: true,
  parallelization: true,
  brave_search: false,  // ← false tenzij ~/.gsd/brave_api_key of $BRAVE_API_KEY bestaat
};
```

---

## State of the Art

| Aspect | Hoe GSD het doet | Implicatie voor documentatie |
|--------|-----------------|------------------------------|
| Opus-activering | `'inherit'` ipv `'opus'` string — voor org-compatibiliteit | Expliciet uitleggen waarom, niet alleen wat |
| Auto-advance | Skill-tool (niet Task) voor keten om nesting te voorkomen | Architectural rationale documenteren |
| Wave-discovery | `phase-plan-index` CLI commando, niet inline parsing | Commando als enkel integratiepunt tonen |
| Hooks | Geen eigen hooks API — drie mechanismen via platform + polling + git | Eerlijk over beperkingen zijn |
| Brave Search | Optionele externe API-sleutel, niet altijd beschikbaar | Als optionele verbetering documenteren, niet als vereiste |

**Deprecated/uitgedaagd:**
- `depth` config-key: gemigreerd naar `granularity` (wordt automatisch gemigreerd door loadConfig())
- Direct `"opus"` meegeven aan Task: werkt niet in alle org-omgevingen, gebruik `resolveModelInternal()`

---

## Open Questions

1. **REVIEW.md als stuurinstrument (PAT-03)**
   - Wat we weten: CLAUDE.md wordt expliciet geladen door elke executor-agent. REVIEW.md wordt niet in de broncode benoemd als altijd-geladen bestand.
   - Wat onduidelijk is: Bestaat er een REVIEW.md conventie die GSD daadwerkelijk laadt, of is dit een gebruikersconventie buiten GSD?
   - Aanbeveling: In PAT-03 CLAUDE.md centraal stellen (broncode-geverifieerd). REVIEW.md als gebruikers-gedefinieerde aanvulling documenteren die via CLAUDE.md kan worden gerefereerd. Niet documenteren als GSD-native feature.

2. **MCP server versie-specificiteit (PAT-04)**
   - Wat we weten: Context7 en Brave Search zijn de twee MCP-mechanismen die GSD gebruikt.
   - Wat onduidelijk is: Of er specifieke versie-vereisten zijn voor Context7 MCP die gedocumenteerd moeten worden.
   - Aanbeveling: Documenteer gebruik-patroon zonder versie-claims. Verwijs naar Claude Code MCP configuratie-documentatie voor setup.

---

## Integration Points — Cross-link Strategie

Elke PAT-pagina moet cross-linken naar bestaande pagina's:

| PAT | Cross-links naar |
|-----|-----------------|
| PAT-01 | `01-architectuur/model-selectie.md` (basis), `recepten/model-profiel-optimaliseren.md` (procedureel) |
| PAT-02 | `01-architectuur/command-flow.md` (where wave execution fits), `04-software/greenfield-walkthrough.md` (waves in context) |
| PAT-03 | `05-niet-software/wetenschappelijk-onderzoek.md` (NSW-06 gates patroon als voorbeeld) |
| PAT-04 | Geen specifieke Phase 1/2 pagina — nieuwe content |
| PAT-05 | `recepten/vastgelopen-fase.md` (procedureel REC-02), `04-software/debug-scenario.md` (uitgewerkt SW-03) |
| PAT-06 | `01-architectuur/model-selectie.md` (basis matrix), `recepten/model-profiel-optimaliseren.md` |
| PAT-07 | `01-architectuur/config-systeem.md` (workflow.auto_advance config key), `01-architectuur/hooks.md` (_auto_chain_active) |
| PAT-08 | `01-architectuur/hooks.md` (Phase 1 basis), `01-architectuur/state-management.md` (state json) |

---

## Validation Architecture

> `workflow.nyquist_validation` is niet expliciet op `false` gezet in config.json. Sectie wordt opgenomen.

### Test Framework

| Property | Value |
|----------|-------|
| Framework | Geen — dit is een documentatieproject |
| Config file | N/A |
| Quick run command | Handmatige review: lees het bestand, controleer code snippets tegen broncode |
| Full suite command | `grep -n "MODEL_PROFILES\|resolveModelInternal\|auto_chain\|phase-plan-index" ~/.claude/get-shit-done/bin/lib/core.cjs` |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| PAT-01 | MODEL_PROFILES matrix compleet en correct | manual | Vergelijk tabel in model-selectie-optimalisatie.md met `core.cjs:18-31` | ❌ Wave 1 |
| PAT-02 | Wave-indeling logica correct beschreven | manual | Vergelijk met execute-phase.md discover_and_group_plans stap | ❌ Wave 1 |
| PAT-03 | CLAUDE.md-loading bewijs aanwezig | manual | Verifieer execute-phase.md files_to_read sectie | ❌ Wave 1 |
| PAT-04 | MCP-integratiepunten correct | manual | Verifieer brave_search veld in core.cjs defaults | ❌ Wave 2 |
| PAT-05 | Beslisboom dekt alle failure modes | manual | Vergelijk met execute-phase.md failure_handling sectie | ❌ Wave 1 |
| PAT-06 | Haiku-geschiktheid per agent correct | manual | Vergelijk met MODEL_PROFILES budget kolom | ❌ Wave 1 |
| PAT-07 | Auto-advance drie-lagen logica correct | manual | Vergelijk met plan-phase.md stap 14 | ❌ Wave 2 |
| PAT-08 | Drie hooks-mechanismen correct gedocumenteerd | manual | Vergelijk met hooks.md en execute-phase.md checkpoint_handling | ❌ Wave 2 |

### Sampling Rate

- Per taak commit: Broncode verificatiecheck (grep commando hierboven)
- Per wave merge: Lees alle nieuwe bestanden, verifieer elke code snippet
- Phase gate: Alle PAT-pagina's aanwezig, alle cross-links werkend

### Wave 0 Gaps

Geen — dit is een documentatieproject zonder test-infrastructuur. Verificatie is broncode-vergelijking, niet geautomatiseerd.

---

## Sources

### Primary (HIGH confidence)

- `~/.claude/get-shit-done/bin/lib/core.cjs` — MODEL_PROFILES matrix (regels 18-31), resolveModelInternal() (regels 367-382), loadConfig() defaults
- `~/.claude/get-shit-done/workflows/execute-phase.md` — Wave systeem, checkpoint handling, auto-advance, failure handling
- `~/.claude/get-shit-done/workflows/plan-phase.md` — Auto-advance stap 14, Skill vs Task keuze, _auto_chain_active sync
- `~/.claude/get-shit-done/bin/lib/config.cjs` — config-set/get implementatie, global defaults mechanisme
- `./naslagwerk/01-architectuur/model-selectie.md` — Phase 1 model-selectie basis (cross-link, niet dupliceren)
- `./naslagwerk/01-architectuur/hooks.md` — Phase 1 hooks documentatie (eerlijke scope-beperkingen)
- `./naslagwerk/04-software/debug-scenario.md` — Recovery stroom uitgewerkt (SW-03)
- `./naslagwerk/recepten/vastgelopen-fase.md` — Recovery recept (REC-02)
- `./naslagwerk/recepten/model-profiel-optimaliseren.md` — Model profiel recept (REC-07)

### Secondary (MEDIUM confidence)

- `~/.claude/get-shit-done/workflows/discovery-phase.md` — Context7 MCP gebruik patronen
- `~/.claude/get-shit-done/workflows/discuss-phase.md` — Context7 voor library choices
- `./planning/STATE.md` — Accumulated decisions uit Phase 1 en 2

---

## Metadata

**Confidence breakdown:**
- Technische correctheid (MODEL_PROFILES, resolveModelInternal, auto-advance): HIGH — direct geverifieerd uit broncode
- Documentatiestructuur en diepte-verdeling: HIGH — gebaseerd op CONTEXT.md locked decisions + bewezen Phase 1/2 patronen
- MCP-integratie scope: MEDIUM — broncode toont gebruik maar versie-specificaties niet geverifieerd
- REVIEW.md als stuurinstrument: MEDIUM — CLAUDE.md is broncode-geverifieerd, REVIEW.md is inferentie

**Research date:** 2026-03-16
**Valid until:** 2026-04-16 (broncode stabiel, geen snelle beweging verwacht)
