# Recept: Wetenschappelijk Paper via GSD

**Wanneer:** Bij het schrijven van een wetenschappelijk paper via GSD, met automatische kwaliteitscontrole.

---

## Voorbereiding: kopieer de drie CLAUDE.md gates

Dit is stap 0 en de enige handmatige stap. Kopieer de drie gates naar het `CLAUDE.md`-bestand in je projectdirectory:

- **Gate 1 — Wetenschappelijke Data Integriteit** (STOP als data ontbreekt als bestand)
- **Gate 2 — Referentie Verificatie** (VERIFIEER elke bron via WebSearch, ghost references verboden)
- **Gate 3 — Conclusie Validatie** (onderbouwing verplicht, correlatie ≠ causaliteit, onafhankelijke review)

Volledige gate-teksten inclusief uitleg: [wetenschappelijk-onderzoek.md](../05-niet-software/wetenschappelijk-onderzoek.md)

---

## Stappen

1. Kopieer de drie CLAUDE.md gates naar je `CLAUDE.md` (zie voorbereiding)
2. `/gsd:new-project` — beschrijf hypothese, methode, verwachte output (paper v1)
3. `/gsd:discuss-phase 1` — leg zoekcriteria vast voor de literatuurstudie
4. `/gsd:research-phase 1` — literatuuronderzoek (Gate 2 actief: elke bron wordt geverifieerd)
5. `/gsd:plan-phase 1` + `/gsd:execute-phase 1` — schrijf literatuursectie
6. `/gsd:verify-work 1` — verificatie
7. Herhaal stappen 5-6 voor fase 2 (data/methode), fase 3 (analyse/resultaten), fase 4 (schrijven)
8. `/gsd:audit-milestone` — controle alle requirements gedekt
9. `/gsd:complete-milestone` — paper v1 afgerond en getagd

---

## De drie gates in één oogopslag

| Gate | Wat het afdwingt |
|------|-----------------|
| Gate 1 — Data Integriteit | Ruwe data als bestand (JSON/CSV), reproduceerbaar, n vermeld |
| Gate 2 — Referentie Verificatie | Elke referentie geverifieerd via WebSearch, ghost references verboden |
| Gate 3 — Conclusie Validatie | Conclusie onderbouwd door data, correlatie ≠ causaliteit, onafhankelijke review |

---

## Zie ook

- [../05-niet-software/wetenschappelijk-onderzoek.md](../05-niet-software/wetenschappelijk-onderzoek.md) — volledige walkthrough met uitleg bij elke gate en elk commando
- [../02-commandos/commando-referentie.md](../02-commandos/commando-referentie.md) — alle commando's met parameters
