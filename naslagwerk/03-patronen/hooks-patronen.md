# Hooks Patronen

`PAT-08 | Automatisering | Gerelateerd:` [Hooks Systeem](../01-architectuur/hooks.md), [State Management](../01-architectuur/state-management.md)

---

## De Eerlijke Uitgangspositie

GSD heeft **geen eigen event-driven hooks API**. Er is geen `hooks.register('phase:complete', fn)`. Geen `on_plan_complete` callback. Geen plugin systeem. Als je zoekt naar een `hooks.js` configuratiebestand of `before_execute` / `after_plan` registraties in de broncode — die bestaan niet.

Wat er WEL is: drie mechanismen die je kunt combineren voor praktische automatisering. Geen daarvan is een hooks API in de traditionele zin. Het zijn integratiepunten die je creatief kunt benutten. Dit patroon documenteert hoe.

Voor de technische achtergrond van elk mechanisme, zie [Hooks Systeem](../01-architectuur/hooks.md). Hier focus je op de praktische patronen.

---

## De Drie Mechanismen

### 1. Claude Code SessionStart Hook

GSD registreert precies een hook bij Claude Code: de update-checker (`gsd-check-update.js`). Dit is een **Claude Code platform-feature**, niet een GSD-specifiek hook-systeem. Het wordt uitgevoerd bij elke nieuwe Claude Code-sessie en controleert of er een nieuwere GSD-versie beschikbaar is.

Je kunt dit mechanisme niet uitbreiden vanuit GSD. Wel kun je via Claude Code's eigen SessionStart configuratie aanvullende scripts registreren die bij sessie-start draaien.

### 2. `state json` als Read-Interface

GSD's STATE.md bevat machine-leesbare projectstatus in YAML-frontmatter. Via `gsd-tools state json` kun je die gestructureerd opvragen. Het is een poll-interface: jij vraagt, GSD antwoordt. Er is geen push-mechanisme.

### 3. `workflow._auto_chain_active` als Event Propagation

Een ephemere vlag in `config.json` die aangeeft of er een automatische keten actief is. Workflows lezen deze vlag bij elke stap. Het is geen event-emitter maar een shared state vlag die je extern kunt monitoren.

---

## Drie Praktische Patronen

### Patroon 1: Polling via `state json`

Monitor GSD-voortgang vanuit een extern script. Nuttig voor CI/CD integratie, voortgangsmonitoring en notificaties.

```bash
#!/bin/bash
# Monitor GSD voortgang vanuit een extern script
while true; do
  STATUS=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json \
    | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('status',''))")
  PHASE=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" state json \
    | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('current_phase',''))")
  echo "[$(date)] Status: $STATUS | Phase: $PHASE"
  if [ "$STATUS" = "complete" ]; then
    echo "Project klaar!"
    # Stuur notificatie, trigger deploy, etc.
    break
  fi
  sleep 30
done
```

**Wanneer gebruiken:** Je wilt een extern proces laten wachten tot GSD klaar is. Denk aan een deploy-pipeline die pas start na voltooiing, of een Slack-bot die voortgang rapporteert.

**Beperkingen:** Polling is niet real-time. Met een interval van 30 seconden mis je kortstondige statussen. Verlaag het interval niet onder 10 seconden — `state json` leest van disk en je wilt geen I/O-druk.

### Patroon 2: Git Post-Commit Hook voor CI/CD

GSD schrijft commits met herkenbare prefixen (`docs(`, `feat(`, `fix(`). Een git post-commit hook kan die detecteren en externe acties triggeren.

```bash
#!/bin/bash
# .git/hooks/post-commit
MSG=$(git log -1 --pretty=%B)
if echo "$MSG" | grep -q "^docs("; then
  echo "GSD metadata commit gedetecteerd"
  # Trigger: webhook, Slack notificatie, CI pipeline
elif echo "$MSG" | grep -q "^feat("; then
  echo "GSD feature commit gedetecteerd"
  # Trigger: test suite, preview deploy
fi
```

**Wanneer gebruiken:** Automatische CI/CD bij GSD-commits. Slack-notificaties wanneer een fase vordert. Preview deploys bij feature-commits.

**Installatie:**
```bash
# Kopieer naar .git/hooks/ en maak executable
cp post-commit-script.sh .git/hooks/post-commit
chmod +x .git/hooks/post-commit
```

**Beperkingen:** Git hooks zijn lokaal — ze reizen niet mee met de repository tenzij je ze in een gedeelde directory plaatst en symlinkt. Gebruik `core.hooksPath` in `.gitconfig` als je ze wilt delen.

### Patroon 3: Shell Alias Wrapper

Wrap een GSD-commando met pre- en post-acties via een shell functie.

```bash
# ~/.zshrc of ~/.bashrc
gsd-execute-and-notify() {
  # Draai execute-phase
  /gsd:execute-phase "$@"
  # Post-execute: stuur notificatie
  osascript -e 'display notification "Fase klaar" with title "GSD"' 2>/dev/null || true
}
```

**Wanneer gebruiken:** Persoonlijke automatisering. Desktop notificaties na lange fasen. Logging naar een eigen bestand. Timer starten/stoppen.

**Beperkingen:** Werkt alleen als je het commando via de alias aanroept. Als GSD zelf een fase start (auto-advance), wordt de alias niet gebruikt.

---

## Kopieerbaar Template: Git Post-Commit Hook

Het meest universeel bruikbare patroon. Kopieer naar `.git/hooks/post-commit` en pas aan:

```bash
#!/bin/bash
# Kopieer naar .git/hooks/post-commit en chmod +x
if git log -1 --pretty=%B | grep -q "^docs(\|^feat("; then
  echo "GSD commit — trigger je eigen actie hier"
  # Voorbeelden:
  # curl -X POST https://hooks.slack.com/services/xxx -d '{"text":"GSD commit"}'
  # gh workflow run deploy.yml
  # notify-send "GSD" "Nieuwe commit gedetecteerd"
fi
```

---

## Wat NIET Werkt

Voorkom teleurstelling — deze patronen bestaan niet in GSD:

| Wat je misschien verwacht | Realiteit |
|---------------------------|-----------|
| `hooks.register('phase:complete', fn)` | Bestaat niet — geen hook-registratie API |
| `on_plan_complete` callback | Bestaat niet — geen lifecycle callbacks |
| Plugin systeem voor extensies | Bestaat niet — GSD is niet plugin-extensible |
| Event emitter met subscribers | Bestaat niet — geen pub/sub mechanisme |
| `hooks.js` configuratiebestand | Bestaat niet — geen hooks config |

Als je event-driven automatisering nodig hebt, combineer `state json` polling met git hooks. Dat dekt de meeste use cases: polling voor status-monitoring, git hooks voor commit-gebaseerde triggers.

---

## Zie ook

- [Hooks Systeem](../01-architectuur/hooks.md) — technische achtergrond van de drie mechanismen
- [State Management](../01-architectuur/state-management.md) — `state json` als data source voor polling
- [Auto-Advance Chains](auto-advance-chains.md) — `_auto_chain_active` vlag in context
- [Config Systeem](../01-architectuur/config-systeem.md) — `workflow._auto_chain_active` en `workflow.auto_advance`
