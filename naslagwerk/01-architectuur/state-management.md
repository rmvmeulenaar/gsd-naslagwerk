# State Management

> **ARCH-03** — GSD versie 1.22.4 | Bron: `~/.claude/get-shit-done/bin/lib/state.cjs`

---

## Scenario: wat weet GSD na een voltooide plan?

Je hebt net `/gsd:execute-phase 1` uitgevoerd. Plan 01-02 is klaar. De executor schrijft een SUMMARY.md en roept `state advance-plan` aan. Hoe weet GSD nu dat je bij plan 3 van 5 bent — en hoe blijft het op schema als je de volgende dag je terminal opent en `/gsd:resume-work` typt?

Het antwoord ligt in de dubbele representatie van STATE.md: één bestand dat zowel door mensen als door machines wordt gelezen.

---

## Dubbele representatie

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

## De synchronisatie-engine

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

## Code snippet 2: buildStateFrontmatter()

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

## Code snippet 3: stateReplaceField()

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
- **Bold:** `**Current Plan:** 3` — standaard in STATE.md bestanden aangemaakt met GSD ≥ 1.x
- **Plain:** `Current Plan: 3` — aangetroffen in handmatig aangemaakte of oudere bestanden

---

## Progression engine: advance-plan en update-progress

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

## Zie ook

- **[config-systeem.md](config-systeem.md)** — `config.commit_docs` bepaalt of STATE.md commits worden aangemaakt. De `writeStateMd()` aanroep zelf schrijft altijd naar disk, maar de commit-wrapper controleert `commit_docs` voordat hij git aanroept.
- **[command-flow.md](command-flow.md)** — hoe state writes plaatsvinden in de context van de volledige execute-phase flow: executor → `state advance-plan` → `state record-metric` → `state record-session` → final commit.
