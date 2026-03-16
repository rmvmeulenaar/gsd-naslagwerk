# Recept: Model Profiel Optimaliseren

**Wanneer:** Als je de balans tussen kwaliteit, snelheid en kosten wilt aanpassen voor jouw project.

---

## De drie profielen

| Profiel | Wanneer | Kosten |
|---------|---------|--------|
| `quality` | Maximale kwaliteit: opus voor planning, executie en research | Hoogst |
| `balanced` | Standaard: opus voor planning, sonnet voor executie en research | Gemiddeld |
| `budget` | Maximale snelheid: sonnet voor alles, haiku voor research | Laagst |

**Model-keuzes per profiel (5 meest gebruikte agents — volledige 12×3 matrix in [model-selectie-optimalisatie](../03-patronen/model-selectie-optimalisatie.md)):**

| Agent | quality | balanced | budget |
|-------|---------|----------|--------|
| gsd-planner | opus | opus | sonnet |
| gsd-executor | opus | sonnet | sonnet |
| gsd-roadmapper | opus | sonnet | sonnet |
| gsd-phase-researcher | opus | sonnet | haiku |
| gsd-verifier | sonnet | sonnet | haiku |

---

## Stappen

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

## Tip

Begin met `balanced`. Schakel naar `quality` voor fasen met complexe architectuurbeslissingen of kritieke planning. Schakel naar `budget` voor fasen met bulk schrijfwerk of repetitieve taken.

---

## Zie ook

- [../01-architectuur/gsd-tools-anatomie.md](../01-architectuur/gsd-tools-anatomie.md) — `resolveModelInternal()` en MODEL_PROFILES uitgelegd
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — `set-profile` en `settings` met alle parameters
