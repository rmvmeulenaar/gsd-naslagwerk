# Auto-Advance Chains

`PAT-07 | Executie | Gerelateerd:` [Waves Systeem](waves-systeem.md), [Config Systeem](../01-architectuur/config-systeem.md)

---

## Scenario

Je hebt een fase met drie plannen die je unattended wilt laten draaien. Normaal moet je na het plannen handmatig `execute-phase` starten, en na executie handmatig verificatie triggeren. Auto-advance schakelt deze stappen automatisch: plan-phase maakt plannen, lanceert execute-phase, die de waves uitvoert, verifieert, en rapporteert het resultaat. Eén commando, volledige fase.

Dit is vooral waardevol voor fases waar je vertrouwen hebt in de plannen en geen menselijke tussenkomst verwacht — bulk documentatie, mechanische refactoring, of fases die je eerder succesvol hebt doorlopen.

---

## De Drie Lagen

Auto-advance wordt getriggerd door drie onafhankelijke vlaggen. Als EEN van de drie `true` is, start de keten. Exact uit `plan-phase.md` stap 14 en `execute-phase.md`:

```bash
# Laag 1: Ephemere vlag (actieve keten)
AUTO_CHAIN=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" \
  config-get workflow._auto_chain_active 2>/dev/null || echo "false")
# ← Wordt gezet door een lopende auto-keten
# ← Wordt gewist bij handmatige start (zie vlaglogica hieronder)

# Laag 2: Persistente voorkeur (altijd auto)
AUTO_CFG=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" \
  config-get workflow.auto_advance 2>/dev/null || echo "false")
# ← Gebruikersinstelling in config.json
# ← Blijft staan totdat de gebruiker het uitschakelt

# Laag 3: Commando-vlag (dit commando)
# Aanwezig als --auto in $ARGUMENTS
# ← Eenmalig, geldt alleen voor deze aanroep
```

De trigger-logica: als `--auto` aanwezig is, OF `AUTO_CHAIN` is `"true"`, OF `AUTO_CFG` is `"true"` — dan lanceert plan-phase automatisch execute-phase na het plannen.

---

## Vlaglogica bij Handmatige Start

Een subtiel maar cruciaal detail: bij handmatige start (zonder `--auto`) wordt de ephemere vlag gewist. Dit voorkomt dat een eerder afgebroken auto-keten de volgende handmatige sessie onbedoeld in auto-mode zet.

```bash
# Sync chain flag met intent — wis ephemere vlag bij handmatige start
if [[ ! "$ARGUMENTS" =~ --auto ]]; then
  node "./.claude/get-shit-done/bin/gsd-tools.cjs" \
    config-set workflow._auto_chain_active false 2>/dev/null
fi
# ← Dit raakt NIET workflow.auto_advance (de persistente voorkeur)
# ← Alleen workflow._auto_chain_active (de ephemere keten-vlag)
```

Dit is een veiligheidsmechanisme. Scenario: je start een auto-keten, breekt die af met Ctrl+C, en begint later handmatig aan een andere taak. Zonder deze logica zou de oude `_auto_chain_active: true` nog in config.json staan en zou je handmatige sessie onverwacht gaan auto-advancen.

---

## Waarom Skill, Niet Task?

Wanneer plan-phase execute-phase lanceert in auto-mode, gebruikt het de **Skill-tool**, niet de Task-tool:

```
Skill(skill="gsd:execute-phase", args="${PHASE} --auto --no-transition")
```

De reden is architectureel: nested Task-sessies veroorzaken runtime-freezes door te diepe agent-nesting. Een Task spawnt een subagent die zelf weer Tasks kan spawnen — bij auto-advance zou dat plan-phase -> Task(execute-phase) -> Task(executor) -> Task(verifier) worden, vier lagen diep. Dat bevriest.

Skill houdt de keten plat. De execute-phase draait op hetzelfde niveau als plan-phase in plaats van een niveau dieper. De `--no-transition` vlag vertelt execute-phase om na verificatie terug te rapporteren in plaats van zelf een nieuwe keten te starten.

---

## Stopconditie

Auto-advance stopt bij:

- **`GAPS FOUND`** na verificatie — er zijn tekortkomingen die menselijke beoordeling vereisen
- **`checkpoint:human-action`** — een plan vereist een handmatige actie die niet geautomatiseerd kan worden (deploy, handmatige test, externe goedkeuring)
- **Milestone-grens bereikt** — het einde van de huidige milestone
- **Handmatige interventie** (Ctrl+C) — de gebruiker breekt de keten af

Bij gaps stopt de keten en presenteert de volgende stap: `/gsd:plan-phase {X} --gaps` voor gap-closure. Bij een human-action checkpoint pauzeert de keten en wacht op gebruikersinput.

---

## Kopieerbaar Template

Permanente auto-advance instelling:

```json
// config.json: altijd auto-advance
{
  "workflow": {
    "auto_advance": true
  }
}
```

Of eenmalig voor een specifieke fase:

```
/gsd:plan-phase 3 --auto
```

De eenmalige variant is veiliger voor fases waar je niet 100% zeker bent van de plannen. De permanente variant is handig voor projecten waar je het volledige GSD-orkest unattended wilt laten draaien.

---

## Zie Ook

- [Waves Systeem](waves-systeem.md) — het executiemechanisme dat auto-advance orkestreert
- [Config Systeem](../01-architectuur/config-systeem.md) — `workflow.auto_advance` en `workflow._auto_chain_active` config keys
- [Hooks Systeem](../01-architectuur/hooks.md) — `_auto_chain_active` als event propagation vlag
