# Hooks Systeem

## Scenario

Je wilt dat er automatisch iets gebeurt wanneer een fase wordt afgerond — een Slack-notificatie sturen, een CI-pipeline triggeren, of een externe service aanroepen. Heeft GSD hiervoor hooks? Het eerlijke antwoord: beperkt. Er is geen eigen event-driven hooks API in GSD. Wat er wel is, zijn drie mechanismen die je kunt benutten.

---

## Wat Er WEL Is

### 1. Claude Code SessionStart Hook

GSD registreert één hook in Claude Code's `settings.json`: de update-checker. Deze wordt uitgevoerd bij elke nieuwe Claude Code-sessie:

```json
// ~/.claude/settings.json (of equivalent runtime config)
"SessionStart": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "node \"/Users/pviminimac/.claude/hooks/gsd-check-update.js\""
      }
    ]
  }
]
```

Dit is een **Claude Code feature**, niet een GSD-specifieke hooks API. GSD installeert de hook bij setup, maar het mechanisme zelf komt van Claude Code (of een compatible runtime zoals OpenCode, Gemini).

Wat `gsd-check-update.js` doet:
- Detecteert de geinstalleerde GSD-versie (lokaal of globaal)
- Checkt npm in de achtergrond op een nieuwere versie
- Schrijft het resultaat naar een cache-bestand (`~/.claude/cache/gsd-update-check.json`)
- Bij de volgende sessie leest GSD de cache en toont een update-melding indien beschikbaar

Dit is de enige hook die GSD zelf registreert. Er zijn geen andere lifecycle-hooks.

### 2. `state json` als Read-Interface

GSD's STATE.md bevat een YAML-frontmatter die machine-leesbare projectstatus biedt. Externe scripts kunnen deze opvragen via:

```bash
node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json
```

Dit geeft gestructureerde JSON terug met de huidige fase, plan-nummers, status en voortgang. Het is een **read-interface**, geen callback-systeem: je pollt het actief, GSD belt niet naar jou terug.

Waarom bestaat de frontmatter? De state.cjs-code zegt het expliciet:

```javascript
// state.cjs:553-557
/**
 * Extract machine-readable fields from STATE.md markdown body and build
 * a YAML frontmatter object. Allows hooks and scripts to read state
 * reliably via `state json` instead of fragile regex parsing.
 */
```

Gebruik dit als integratiepunt voor externe scripts die weten wanneer een plan of fase voltooid is.

### 3. `workflow._auto_chain_active` als Event Propagation

GSD gebruikt een ephemere config-vlag als intern signaal voor auto-advance ketens:

```bash
# Instellen (bij start van een automatische keten)
node "./.claude/get-shit-done/bin/gsd-tools.cjs" config-set workflow._auto_chain_active true

# Lezen (door workflows bij elk nieuwe stap)
AUTO_CHAIN=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" config-get workflow._auto_chain_active)
```

Dit is geen echte event-emitter. Het is een vlag in `config.json` die fungeert als "is er momenteel een auto-keten actief?". Workflows lezen hem bij start en gedragen zich anders als hij `true` is (checkpoints worden overgeslagen, beslissingen worden automatisch gemaakt). Bij een milestone-grens of handmatige interventie wordt hij teruggezet op `false`.

---

## Wat Er NIET Is

GSD heeft geen eigen hooks-registratie systeem. In de broncode (`lib/*.cjs`) zijn er geen:

- `on_event()` registraties
- `before_execute` / `after_plan` callbacks
- Event-emitter instanties
- Plugin systeem voor lifecycle hooks

Als je zocht naar iets als `hooks.register('phase:complete', myCallback)` of een `hooks.js` configuratiebestand — dat bestaat niet in GSD. De broncode bevat geen hook-registratie code.

---

## Praktische Alternatieven

Als je automatisering wilt op basis van GSD-events, zijn er drie werkende patronen:

### Polling via `state json`

```bash
#!/bin/bash
# Extern script dat wacht tot een plan compleet is
while true; do
  STATUS=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json | python3 -c "import sys,json; print(json.load(sys.stdin).get('status',''))")
  if [ "$STATUS" = "complete" ]; then
    echo "Fase klaar, stuur notificatie..."
    break
  fi
  sleep 30
done
```

### CI/CD via Git Hooks

Omdat GSD werkt naar git commits, kun je standaard git hooks gebruiken:

```bash
# .git/hooks/post-commit
# Wordt getriggerd na elke GSD-commit (commit_docs: true)
if git log -1 --pretty=%B | grep -q "^docs("; then
  echo "GSD metadata commit gedetecteerd"
  # trigger CI, stuur webhook, etc.
fi
```

Dit is een git hook, niet een GSD hook — maar het werkt omdat GSD zijn metadata commit met een herkenbaar commit-format schrijft.

### Shell Aliases

```bash
# In ~/.zshrc of ~/.bashrc
alias gsd-execute='node ./.claude/get-shit-done/bin/gsd-tools.cjs && mijn-post-execute-script.sh'
```

Eenvoudig maar effectief voor persoonlijk gebruik.

---

## Zie ook

- [state-management.md](state-management.md) — STATE.md frontmatter als data source voor `state json`
- [config-systeem.md](config-systeem.md) — `workflow._auto_chain_active` en `workflow.auto_advance` vlaggen
