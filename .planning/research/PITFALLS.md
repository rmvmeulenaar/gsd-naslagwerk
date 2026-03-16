# Research: Valkuilen & Risico's

## 1. Incorrecte broncode-referenties
**Risico:** Claims over GSD-internals die niet kloppen met de werkelijke broncode.
**Preventie:** Elk statement over gsd-tools.cjs, workflows, of agent gedrag moet geverifieerd worden tegen de bron. Cross-reference verificatie door onafhankelijke agent.
**Fase:** Execute + Verify bij elk hoofdstuk.

## 2. Verouderde informatie
**Risico:** GSD is actief in ontwikkeling (v1.22.4). Features kunnen veranderen.
**Preventie:** Changelog sectie met versienummer. Duidelijk markeren wat versie-specifiek is. "Laatst geverifieerd tegen v1.22.4."
**Fase:** Alle hoofdstukken.

## 3. Te abstract voor praktisch gebruik
**Risico:** Naslagwerk wordt theoretisch in plaats van opzoekbaar.
**Preventie:** Elk concept illustreren met concrete voorbeelden en code snippets. Recepten als bridge tussen theorie en praktijk.
**Fase:** Vooral hoofdstuk 3 (patronen) en 5 (niet-software).

## 4. Wiki-stijl navigatie faalt
**Risico:** Cross-links breken, bestanden raken geïsoleerd, moeilijk te navigeren.
**Preventie:** Index.md als centraal navigatiepunt. Consistente link-structuur. Validatie van alle cross-references.
**Fase:** Afrondende fase.

## 5. Niet-software hoofdstuk wordt te vaag
**Risico:** Zonder concrete codebases als voorbeeld wordt het niet-software hoofdstuk abstract.
**Preventie:** Volledig uitgewerkte scenario's: een boek schrijven, een businessplan maken. Geen hypothetische voorbeelden maar stap-voor-stap walkthroughs.
**Fase:** Hoofdstuk 5.

## 6. Twee formats divergeren
**Risico:** Wiki en boek-versie raken uit sync.
**Preventie:** Wiki als single source of truth. Boek wordt gebouwd uit wiki-bestanden met een gedefinieerde volgorde. Geen content die alleen in het boek staat.
**Fase:** Architectuur-beslissing in fase 1.

## 7. Doelgroep-conflict
**Risico:** Drie doelgroepen (zelf, team, community) hebben verschillende kennisniveaus.
**Preventie:** Naslagwerk-stijl: geen beginner-uitleg, wel complete context bij elk onderwerp. Recepten voor de minder technische doelgroep (team).
**Fase:** Tone of voice beslissing in fase 1.

## 8. Token/cost explosie bij research agents
**Risico:** Broncode-analyse en verificatie kosten veel tokens.
**Preventie:** Haiku voor mechanische taken (formatting, PDF generatie). Sonnet voor schrijven. Opus alleen voor architectuur-analyse.
**Fase:** Configuratie.

## Confidence: 80% — gebaseerd op ervaring met documentatieprojecten
