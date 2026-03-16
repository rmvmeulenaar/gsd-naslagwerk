# SW-05: Quick Tasks Walkthrough

> Walkthrough voor kleine, ad-hoc taken: snelle fixes, utility functions, kleinere refactorings.
> Te klein voor een volledige fase, maar groot genoeg dat je wil dat het goed gaat.
>
> Zie [../02-commandos/commando-referentie.md#gsdquick](../02-commandos/commando-referentie.md#gsdquick) voor de volledige commando-referentie.

---

## Scenario

Je bent midden in een project en wil snel iets kleins toevoegen: een date formatter utility, een bugfix in een specifieke functie, een linting-regel aanpassen. Te klein om er een hele fase voor te starten. Maar je wil wel dat het netjes gaat — atomische commit, STATE.md bijgewerkt, geen rommelige half-afgewerkte code.

Dat is `/gsd:quick`.

---

## Wanneer quick vs een volledige fase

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

## De vier varianten

### Variant A: `/gsd:quick "beschrijving"` — direct uitvoeren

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

### Variant B: `/gsd:quick --discuss "beschrijving"` — met korte discussie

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

### Variant C: `/gsd:quick --full "beschrijving"` — met plan-check en verificatie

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
## VERIFICATION PASSED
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

### Variant D: `/gsd:quick --discuss --full "beschrijving"` — maximale controle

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

## Concrete voorbeelden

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

## Wat GSD bijhoudt

Elke quick task wordt geregistreerd in STATE.md onder een "Quick Tasks Completed" tabel:

```
### Quick Tasks Completed

| # | Description | Date | Commit | Directory |
|---|-------------|------|--------|-----------|
| 001 | voeg formatDate utility toe | 2026-03-16 | a3f8c12 | [001-voeg-...](./quick/001-voeg-.../) |
| 002 | refactor auth middleware | 2026-03-16 | b7e2a45 | [002-refact...](./quick/002-refact.../) |
```

Bij `--full` modus bevat de tabel een extra Status kolom (`Verified`, `Needs Review`, of `Gaps`).

De bestanden staan in `.planning/quick/NNN-slug/` — plan, summary, en optioneel context en verification.

---

## Zie ook

- [../02-commandos/commando-referentie.md#gsdquick](../02-commandos/commando-referentie.md#gsdquick) — volledige referentiedocumentatie voor /gsd:quick
- [greenfield-walkthrough.md](greenfield-walkthrough.md) — wanneer de taak groot genoeg is voor een volledige fase
