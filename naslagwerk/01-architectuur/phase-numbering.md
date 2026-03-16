# Phase Nummering

## Scenario

Midden in fase 3 komt een urgente security fix. Je typt `/gsd:insert-phase 3 'security patch'`. Wat gebeurt er met de bestaande nummering? Fase 3 schuift op naar fase 4, fase 4 naar 5, enzovoort. Maar wat als je geen complete nummers wil verschuiven? GSD biedt drie formats die je laten kiezen hoe granulair je wil opsplitsen.

---

## Drie Phase Identifier Formats

GSD ondersteunt drie manieren om een fase te identificeren:

### 1. Integer (geheel getal)

```
1, 2, 3, 12
```

Het standaard format. Gebruik dit voor de hoofdfasen van een project. Bij verwijdering worden hogere fasen automatisch hergenummerd (-1).

### 2. Letter Suffix

```
12A, 12B, 12C
```

Gebruik dit wanneer je een fase wilt splitsen in parallelle varianten die los van elkaar kunnen worden uitgevoerd. De letter geeft aan dat het om een variant gaat van fase 12, niet om een subfase. Volgorde: `12A < 12B < 12C`.

### 3. Decimal (decimaal)

```
2.1, 3.1.2, 12.2
```

Gebruik dit voor subfasen: werk dat logisch onder een bovenliggende fase valt. Een decimal fase is een kind van haar bovenliggende integer fase. Bij verwijdering worden alleen de sibling decimals hergenummerd.

---

## Sorteervolgorde

GSD sorteert fase-identifiers numeriek, niet alfabetisch. De volledige volgorde voor een set met gemengde formats:

```
12 < 12A < 12B < 12.1 < 12.1.2 < 12.2 < 13
```

Waarom komen letters voor decimals? Omdat letter-suffix varianten (12A, 12B) naast hun bovenliggende fase staan — ze zijn parallelle varianten, geen sub-onderverdeling. Decimals (12.1, 12.2) zijn kinderen van 12 en komen pas daarna.

---

## Code Snippet: `comparePhaseNum()`

De sorteerfunctie handelt alle drie de formats af in drie opeenvolgende stappen:

```javascript
// core.cjs:186-212
function comparePhaseNum(a, b) {
  const pa = String(a).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i); // ← parse: int + letter + decimals
  const pb = String(b).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);
  if (!pa || !pb) return String(a).localeCompare(String(b)); // ← fallback voor onbekend format

  const intDiff = parseInt(pa[1], 10) - parseInt(pb[1], 10); // ← stap 1: vergelijk integer deel
  if (intDiff !== 0) return intDiff;                          // ← 12 vs 13: hier al beslist

  const la = (pa[2] || '').toUpperCase();                    // ← stap 2: vergelijk letter suffix
  const lb = (pb[2] || '').toUpperCase();
  if (la !== lb) {
    if (!la) return -1;  // ← geen letter < letter: 12 < 12A
    if (!lb) return 1;
    return la < lb ? -1 : 1;  // ← 12A < 12B
  }

  // Stap 3: segment-voor-segment decimaal vergelijking
  const aDecParts = pa[3] ? pa[3].slice(1).split('.').map(p => parseInt(p, 10)) : [];
  const bDecParts = pb[3] ? pb[3].slice(1).split('.').map(p => parseInt(p, 10)) : [];
  if (aDecParts.length === 0 && bDecParts.length > 0) return -1; // ← 12A < 12A.1
  if (bDecParts.length === 0 && aDecParts.length > 0) return 1;
  for (let i = 0; i < Math.max(aDecParts.length, bDecParts.length); i++) {
    const av = Number.isFinite(aDecParts[i]) ? aDecParts[i] : 0;
    const bv = Number.isFinite(bDecParts[i]) ? bDecParts[i] : 0;
    if (av !== bv) return av - bv;  // ← 12.1 < 12.2, ook 12.1 < 12.1.2
  }
  return 0;
}
```

De drie stappen zijn bewust sequentieel: integer-verschil beslist eerst, letter-suffix daarna, decimals als laatste. Dit garandeert dat `12 < 12A < 12.1` altijd correct uitkomt, ongeacht de volgorde waarin fases zijn aangemaakt.

---

## Directory Naamgeving: `normalizePhaseName()`

GSD slaat fasen op als directories onder `.planning/phases/`. De naam volgt altijd het patroon `<genormaliseerd-nummer>-<slug>`. De normalisatie zorgt voor consistente alfabetische sortering op schijf:

```javascript
// core.cjs:177-184
function normalizePhaseName(phase) {
  const match = String(phase).match(/^(\d+)([A-Z])?((?:\.\d+)*)/i);
  if (!match) return phase;
  const padded = match[1].padStart(2, '0'); // ← "1" → "01", "9" → "09", "12" → "12"
  const letter = match[2] ? match[2].toUpperCase() : ''; // ← "12a" → "12A"
  const decimal = match[3] || '';                         // ← ".1.2" blijft ".1.2"
  return padded + letter + decimal;
}
```

Zero-padding regels:
- Integers korter dan 2 cijfers krijgen een voorloopnul: `1` → `01`, `9` → `09`
- Integers van 2 of meer cijfers worden niet gepad: `12` → `12`, `100` → `100`
- Letter suffix wordt altijd naar hoofdletter geconverteerd
- Decimale segmenten worden niet gepad

Voorbeelden van directory-namen:

| Input | Normalized | Directory naam |
|-------|-----------|----------------|
| `1` | `01` | `01-fundament/` |
| `12a` | `12A` | `12A-variant/` |
| `3.1` | `03.1` | `03.1-subfase/` |

---

## Herindeling bij Verwijdering

Wanneer je een fase verwijdert met `/gsd:remove-phase`, herindelt GSD de overblijvende fasen automatisch. Het gedrag hangt af van het format:

### Integer fase verwijderd

Alle hogere integer fasen schuiven één omlaag. Als je fase `03` verwijdert:
- `04-naam` → `03-naam`
- `05-naam` → `04-naam`
- `04A-naam` → `03A-naam` (letter-suffix fasen schuiven mee)
- `04.1-naam` → `03.1-naam` (decimal kinderen schuiven mee met hun bovenliggende fase)

ROADMAP.md en STATE.md worden tegelijkertijd bijgewerkt.

### Decimal fase verwijderd

Alleen de sibling decimals van dezelfde bovenliggende fase schuiven omlaag. Als je fase `06.2` verwijdert:
- `06.3-naam` → `06.2-naam`
- `06.4-naam` → `06.3-naam`
- `07-naam` blijft `07-naam` (andere bovenliggende fase, niet aangeraakt)

Dit gedrag staat in `phase.cjs:492-539` (decimal) en `phase.cjs:541-617` (integer).

---

## Zie ook

- [command-flow.md](command-flow.md) — Fase lifecycle in de uitvoeringsflow
- [state-management.md](state-management.md) — Hoe fase-nummers worden bijgehouden in STATE.md
