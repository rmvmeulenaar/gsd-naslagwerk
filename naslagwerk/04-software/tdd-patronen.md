# SW-04: TDD Patronen in GSD

> Test-Driven Development via GSD: wanneer TDD toepassen, hoe de RED-GREEN-REFACTOR cyclus werkt, en hoe validate-phase de Nyquist-compliance controleert.

---

## Wat is TDD in GSD

GSD ondersteunt Test-Driven Development via twee mechanismen:

**1. Dedicated TDD plans** (`type: tdd`) — Een volledig plan gewijd aan één feature. Het plan doorloopt de volledige RED → GREEN → REFACTOR cyclus en produceert 2-3 atomic commits. Dit is de standaard aanpak voor features waar TDD de meeste waarde levert.

**2. Task-level TDD** (`tdd="true"`) — In reguliere plans kunnen individuele taken als TDD-taak worden gemarkeerd. De executor voert dan de RED-GREEN-REFACTOR cyclus uit voor die specifieke taak, in dezelfde context als de omringende taken.

Het kernprincipe van TDD in GSD is hetzelfde als buiten GSD: gedrag beschrijven vóór implementeren dwingt tot beter interface-design en produceert code die van nature testbaar is.

---

## Wanneer TDD — de heuristic

Eén vraag bepaalt of TDD zinvol is:

> **Kun je `expect(fn(input)).toBe(output)` schrijven voor de implementatie bestaat?**
>
> → Ja: gebruik TDD
> → Nee: standaard plan, voeg tests toe na implementatie

**TDD kandidaten:**

- Business logic met gedefinieerde inputs en outputs
- API endpoints met request/response contracts
- Data transformaties, parsing, formattering
- Validatieregels en constraints
- Algoritmen met testbaar gedrag
- State machines en workflows
- Utility-functies met duidelijke specificaties

**Geen TDD:**

- UI layout, styling, visuele componenten
- Configuratie-aanpassingen
- Glue code die bestaande componenten verbindt
- Eenmalige scripts en migraties
- Simpele CRUD zonder business logic
- Exploratieve prototyping

De grens zit bij of het gedrag volledig specificeerbaar is vóór implementatie. Een `formatDate(date, locale)`-functie is dat: je weet precies wat je invoert en wat je terugkrijgt. Een login-scherm met responsief layout is dat niet.

---

## validate-phase — Nyquist-compliance na executie

`/gsd:validate-phase N` is het commando waarmee je controleert of een uitgevoerde fase voldoende test-coverage heeft. Het staat los van de TDD-cyclus zelf — het is een audit-instrument voor nadat de executie klaar is.

```
/gsd:validate-phase 3
```

**Wat validate-phase controleert:**

validate-phase leest alle PLAN.md en SUMMARY.md bestanden van de fase, bouwt een requirement-to-task map, en scant de codebase naar testbestanden. Per requirement classificeert het:

| Status | Criteria |
|--------|----------|
| COVERED | Test bestaat, targets het gedrag, runt groen |
| PARTIAL | Test bestaat, maar slaagt niet of is onvolledig |
| MISSING | Geen test gevonden |

**De Nyquist-regel** — dit is het criterium dat validate-phase afdwingt: elke requirement die via een geautomatiseerd verify-commando gedekt kan worden, moet ook via zo'n commando gedekt zijn. Requirements die fundamenteel niet automatisch te testen zijn (UI-layout, gebruikerservaring) worden als `manual-only` gemarkeerd.

**Verwachte output — gaps aanwezig:**

```
GSD > VALIDATE PHASE 3: [Naam]

Gap Analysis:

| Task    | Requirement | Status  | Suggestie                              |
|---------|-------------|---------|----------------------------------------|
| 03-01   | AUTH-04     | MISSING | tests/auth/token-refresh.test.ts       |
| 03-02   | DATA-02     | PARTIAL | src/utils/parser.test.ts (2 cases missen) |

Options:
1. Fix all gaps (spawns gsd-nyquist-auditor)
2. Skip — mark manual-only
3. Cancel
```

Als je "Fix all gaps" kiest, spawnt GSD een `gsd-nyquist-auditor` agent die de ontbrekende tests schrijft op basis van de PLAN.md behavior-beschrijvingen.

**Wanneer validate-phase gebruiken:**

- Na een fase met veel business logic om compliance te controleren
- Vóór `audit-milestone` als je zeker wilt zijn dat alles gedekt is
- Als tdd-plannen aanwezig waren maar je wil verifiëren dat de tests correct zijn

validate-phase vereist dat de fase al uitgevoerd is. Bij een fase die nog niet geëxecuteerd is geeft het: "Phase N not executed. Run /gsd:execute-phase N first."

Zie [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) voor de volledige validate-phase documentatie.

---

## De RED-GREEN-REFACTOR cyclus in GSD

Een TDD plan heeft een vaste structuur. Het frontmatter markeert het als `type: tdd`. Het bevat een `<feature>` blok met een `<behavior>` sectie (wat het plan moet testen) en een `<implementation>` sectie (hoe te implementeren als tests slagen).

```yaml
---
phase: 03-auth
plan: 02
type: tdd
---
```

De executor voert de drie fasen sequentieel uit:

### RED — schrijf de falende test

De executor leest de `<behavior>` sectie van het plan en vertaalt die naar een test. De test beschrijft het verwachte gedrag; de implementatie bestaat nog niet.

```
test(03-02): add failing test for email validation

- Tests valid email formats accepted
- Tests invalid formats rejected
- Tests empty input handling
```

De test **moet** falen. Als de test slaagt in de RED-fase, is er iets mis: de feature bestaat al, of de test test niet wat het zou moeten testen. De executor onderzoekt dit en corrigeert vóór verder te gaan.

### GREEN — minimale implementatie

Nu schrijft de executor de minimale code om de test te laten slagen. Geen optimalisaties, geen extra features — alleen wat de test vraagt.

```
feat(03-02): implement email validation

- Regex pattern matches RFC 5322
- Returns boolean for validity
- Handles edge cases (empty, null)
```

De test **moet** slagen. Als hij dat niet doet, itereert de executor op de implementatie tot hij groen is. Doorgaan naar REFACTOR zonder groene test is niet toegestaan.

### REFACTOR — opschonen

Als de test groen is, kijkt de executor of er opschoning mogelijk is zonder gedrag te wijzigen. Geen refactorcommit als er niets te verbeteren valt.

```
refactor(03-02): extract regex to constant (optioneel)

- Moved pattern to EMAIL_REGEX constant
- No behavior changes
- Tests still pass
```

Na elke refactoreeriteratie moeten de tests opnieuw slagen. Als dat niet het geval is, wordt de refactoring teruggedraaid.

### Commit-patroon

Een TDD plan produceert 2 of 3 atomic commits:

```
test({fase}-{plan}):    add failing test for [feature]    ← RED
feat({fase}-{plan}):    implement [feature]               ← GREEN
refactor({fase}-{plan}): clean up [feature]               ← REFACTOR (optioneel)
```

Dit staat tegenover standaard plans die 1 commit per taak produceren. Het TDD-patroon maakt de git-history leesbaar als discipline-bewijs: je ziet precies wanneer de test werd geschreven, wanneer het groen werd, en wanneer het opgeschoond werd.

---

## Concreet voorbeeld — TDD plan voor een utility

Stel: fase 3 vereist een `formatPrice(amount, currency)` utility die bedragen formatteert voor weergave.

**Het TDD plan (03-03-PLAN.md, vereenvoudigd):**

```markdown
---
phase: 03-utilities
plan: 03
type: tdd
---

<feature>
  <name>formatPrice utility</name>
  <files>src/utils/format-price.ts, src/utils/format-price.test.ts</files>
  <behavior>
    formatPrice(1234.5, "EUR") → "€ 1.234,50"
    formatPrice(0, "USD")     → "$ 0,00"
    formatPrice(-50, "EUR")   → "€ -50,00"
    formatPrice(null, "EUR")  → throws TypeError
  </behavior>
  <implementation>
    Gebruik Intl.NumberFormat met de juiste locale-instellingen.
    Gooi TypeError bij null of undefined input.
  </implementation>
</feature>

<verification>
npm test -- src/utils/format-price.test.ts
</verification>
```

**RED fase** — de test wordt geschreven op basis van `<behavior>`:

```typescript
// src/utils/format-price.test.ts
describe('formatPrice', () => {
  it('formats EUR amounts with comma notation', () => {
    expect(formatPrice(1234.5, 'EUR')).toBe('€ 1.234,50')
  })

  it('formats zero correctly', () => {
    expect(formatPrice(0, 'USD')).toBe('$ 0,00')
  })

  it('formats negative amounts', () => {
    expect(formatPrice(-50, 'EUR')).toBe('€ -50,00')
  })

  it('throws TypeError for null input', () => {
    expect(() => formatPrice(null, 'EUR')).toThrow(TypeError)
  })
})
```

Test runt → mislukt (formatPrice bestaat niet) → commit `test(03-03): add failing test for formatPrice`.

**GREEN fase** — minimale implementatie:

```typescript
// src/utils/format-price.ts
export function formatPrice(amount: number | null, currency: string): string {
  if (amount === null || amount === undefined) {
    throw new TypeError('amount must be a number')
  }
  return new Intl.NumberFormat('nl-NL', {
    style: 'currency',
    currency,
  }).format(amount)
}
```

Test runt → slaagt → commit `feat(03-03): implement formatPrice utility`.

**REFACTOR fase** — de implementatie is al redelijk schoon. Eventueel: extracteer de locale-configuratie als constante. Tests blijven slagen → commit `refactor(03-03): extract locale config to constant` (of overgeslagen als onnodig).

---

## Test-kwaliteit — wat goede tests onderscheidt

Goede TDD-tests in GSD testen gedrag, niet implementatie:

| Goed | Slecht |
|------|--------|
| `expect(result).toBe('€ 1.234,50')` | `expect(Intl.NumberFormat).toHaveBeenCalledWith(...)` |
| Aparte test per edge case | Één test met 10 assertions |
| `'should reject null input'` | `'test1'` of `'handles error'` |
| Test public API | Mock interne state of private methods |

Tests die internals moken overleven refactoring niet — en dat ondermijnt het doel van TDD. Elke test moet slagen na een refactoring die het gedrag niet wijzigt.

---

## Zie ook

- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — Referentiedocumentatie voor `validate-phase`
- [greenfield-walkthrough.md](greenfield-walkthrough.md) — De volledige lifecycle waar TDD plans deel van uitmaken
- [debug-scenario.md](debug-scenario.md) — Wat te doen als tests na implementatie falen
