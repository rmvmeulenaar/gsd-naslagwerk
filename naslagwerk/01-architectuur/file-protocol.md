# File Protocol — Grote payloads via @file:

**ARCH-07** | Categorie: Runtime-gedrag | Gerelateerd: [Command Flow](command-flow.md), [Context Rot](context-rot.md)

---

## Scenario: 80KB aan JSON

`init execute-phase` voor een groot project genereert 80KB aan JSON — plan-index, model-toewijzingen, fase-metadata, requirement-IDs. Hoe krijgt de orchestrator die data zonder dat de Bash tool buffer overloopt?

Het antwoord is het `@file:` protocol.

---

## Code snippet: de output() functie

Elke GSD CLI-tool sluit af met een aanroep van `output()`. Deze functie beslist of het resultaat direct als tekst terugkomt of via een tijdelijk bestand.

```javascript
// core.cjs:35-51
function output(result, raw, rawValue) {
  if (raw && rawValue !== undefined) {
    process.stdout.write(String(rawValue));   // ← raw modus: directe string output
  } else {
    const json = JSON.stringify(result, null, 2);
    // Grote payloads overschrijden Claude Code's Bash tool buffer (~50KB).
    // Schrijf naar tmpfile en stuur het pad terug met @file: prefix.
    if (json.length > 50000) {                // ← drempelwaarde: exact 50.000 bytes
      const tmpPath = path.join(require('os').tmpdir(), `gsd-${Date.now()}.json`);
      fs.writeFileSync(tmpPath, json, 'utf-8'); // ← schrijf naar /tmp/gsd-{timestamp}.json
      process.stdout.write('@file:' + tmpPath); // ← stuur alleen het pad terug
    } else {
      process.stdout.write(json);             // ← klein genoeg: direct als JSON output
    }
  }
  process.exit(0);
}
```

De functie is bewust eenvoudig: één drempelwaarde, één gedragsswitch.

---

## De drempelwaarde: exact 50.000 bytes

De grens van 50.000 bytes is hardcoded in `core.cjs` regel 42. Dit is niet willekeurig: Claude Code's Bash tool heeft een interne buffergrens van ~50KB. Output die groter is wordt afgekapt, wat leidt tot ongeldig JSON — en daarna een kapotte orchestrator die niet verder kan.

Het `@file:` protocol omzeilt dit door alleen het bestandspad terug te sturen. Een pad is altijd korter dan 50KB.

---

## Het afhandelpatroon in workflows

Elke workflow die een GSD CLI-tool aanroept die potentieel grote output genereert, gebruikt dit standaardpatroon:

```bash
INIT=$(node "./.claude/get-shit-done/bin/gsd-tools.cjs" init execute-phase "${PHASE}")
if [[ "$INIT" == @file:* ]]; then INIT=$(cat "${INIT#@file:}"); fi
```

Regels uitgelegd:
1. Roep de CLI aan, sla output op in `$INIT`
2. Controleer of output begint met `@file:` prefix
3. Als ja: lees het bestandsinhoud via `cat`, strip de prefix met `${INIT#@file:}`
4. `$INIT` bevat nu de volledige JSON-inhoud, ongeacht de grootte

Dit patroon staat letterlijk zo in `execute-phase.md` en alle andere workflows die `init` aanroepen.

---

## Waarom dit nodig is

Zonder het `@file:` protocol zou een groot project stilzwijgend falen:
- CLI genereert 80KB JSON
- Bash tool kapt af op ~50KB
- Orchestrator ontvangt ongeldig JSON
- JSON parse fout → orchestrator stopt

Met het protocol:
- CLI detecteert grote output, schrijft naar `/tmp/gsd-{timestamp}.json`
- Bash tool stuurt terug: `@file:/tmp/gsd-1773670043.json`
- Orchestrator herkent prefix, leest bestand, heeft volledige data

Het protocol is transparant voor de orchestrator-logica: na de twee regels afhandeling bevat `$INIT` altijd geldige JSON.

---

## Zie ook

- [Command Flow](command-flow.md) — waar `output()` wordt aangeroepen in de GSD CLI-flow, welke commando's grote output genereren
- [Context Rot](context-rot.md) — context-efficiëntie in bredere zin: hoe GSD context window beheer combineert met file protocol
