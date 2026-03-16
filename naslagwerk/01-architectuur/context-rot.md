# Context Rot — Waarom /clear werkt zonder dataverlies

**ARCH-06** | Categorie: Runtime-gedrag | Gerelateerd: [Command Flow](command-flow.md), [File Protocol](file-protocol.md)

---

## Scenario: een vol context window

Na een uur plan-phase zit je context window vol. Je typt `/clear` en dan `/gsd:execute-phase 1`. Waarom werkt dat zonder dataverlies?

Het antwoord ligt in hoe GSD state opslaat en hoe context windows worden gebruikt.

---

## Wat is context rot?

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

## Hoe GSD dit oplost

GSD hanteert drie mechanismen die context rot structureel voorkomen:

### Mechanisme 1: Orchestrator houdt zichzelf lean

De orchestrator-agent legt zichzelf een strikte context-limiet op. Uit `execute-phase.md`:

> "Orchestrator: ~10-15% context. Subagents: fresh 200k each. No polling (Task blocks). No context bleed."

De orchestrator leest alleen wat hij nodig heeft om te coördineren: plan-index, wave-structuur, resultaten. Hij leest geen volledige bronbestanden of uitgebreide outputs.

### Mechanisme 2: /clear + nieuw commando = frisse 200k

`/clear` wist het volledige context window van de huidige sessie. Maar alle relevante state staat op disk:
- `.planning/STATE.md` — huidige positie, beslissingen, blockers
- `.planning/ROADMAP.md` — voortgang per fase
- `.planning/phases/XX-*/` — plan-bestanden en SUMMARY.md's

Wanneer je daarna `/gsd:execute-phase 1` typt, laadt de nieuwe orchestrator al die state opnieuw. Er gaat niets verloren — de state leefde nooit in het context window, alleen op disk.

### Mechanisme 3: Subagents krijgen eigen frisse context

Elke agent die de orchestrator spawnt (executor, verifier, researcher) start met een leeg 200k window. Ze ontvangen alleen de informatie die ze nodig hebben voor hun specifieke taak — niet de volledige sessiegeschiedenis.

Dit is by design: orchestrator coördineert, agents voeren uit. Scheiding van verantwoordelijkheden heeft ook een context-efficiency reden.

---

## Praktisch advies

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

## Zie ook

- [Command Flow](command-flow.md) — subagent spawning mechanisme, hoe agents worden gespawnd met frisse context
- [File Protocol](file-protocol.md) — hoe grote payloads worden doorgegeven zonder het context window te belasten
