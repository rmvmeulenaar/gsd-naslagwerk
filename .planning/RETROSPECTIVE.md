# Project Retrospective

*A living document updated after each milestone. Lessons feed forward into future planning.*

## Milestone: v1.0 — GSD Meesterschap Naslagwerk

**Shipped:** 2026-03-16
**Phases:** 4 | **Plans:** 17 | **Sessions:** ~5

### What Was Built
- 39 wiki-bestanden met 193 werkende cross-links, volledig broncode-geverifieerd
- 8.678 regels doorlopend boekformat met 5 Delen, 2 Appendices
- 12x3 MODEL_PROFILES matrix, 33 commando's met interne werking
- 7 niet-software walkthroughs die GSD's output-agnostische karakter aantonen
- 7 stap-voor-stap recepten voor directe toepassing
- Team review pipeline uitgevoerd met alle issues gefixed

### What Worked
- Wave-gebaseerde parallelle executie: meerdere plannen tegelijk, significant sneller
- Broncode-first approach: elke claim geverifieerd tegen gsd-tools.cjs code
- Scenario-opening patroon: concrete use case als ingang voor architectuuruitleg
- CLAUDE.md gates als kwaliteitsmechanisme voor domein-specifieke controles
- Team review na alle content af: batch review efficiënter dan per-fase

### What Was Inefficient
- Context rot bij lange sessies: kwaliteit daalde meetbaar zonder /clear tussen GSD-stappen
- Geen VERIFICATION.md voor phases 2-4: verificatie pas achteraf via team review ipv inline
- DIST-04 (Engelse vertaling) te laat als onhaalbaar herkend: had eerder geschat moeten worden
- Phase 1 VERIFICATION.md niet ge-updated na fixes: administratieve achterstand

### Patterns Established
- /clear tussen elke GSD workflow stap (research → plan → execute → verify)
- Walkthrough-recept koppeling: elke walkthrough heeft een bijbehorend beknopt recept
- NSW-01 als centraal anker: alle niet-software walkthroughs verwijzen naar output-agnostisch principe
- Twee-laags commando-documentatie: referentiekaart (max 15 regels) + deep dive (init JSON)

### Key Lessons
1. **Context rot is reëel:** Na 3+ GSD-stappen zonder /clear degradeert de output meetbaar. /clear na elke fase is verplicht.
2. **Grote vertalingen niet in één sessie:** 8.678 regels is te groot voor een single agent session — risico op truncatie en kwaliteitsverlies. Chunk per deel/sectie.
3. **Recepten kort houden:** <200 woorden per recept. Uitleg hoort in de walkthrough, niet het recept.
4. **Broncode-verificatie is non-negotiable:** Elke niet-geverifieerde claim wordt uiteindelijk een bug.

### Cost Observations
- Model mix: ~30% opus (planning, research), ~65% sonnet (executie, writing), ~5% haiku (bulk)
- Sessions: ~5 (met /clear tussendoor)
- Notable: Balanced profiel voldeed voor het meeste werk; quality profiel niet nodig gebleken

---

## Cross-Milestone Trends

### Process Evolution

| Milestone | Sessions | Phases | Key Change |
|-----------|----------|--------|------------|
| v1.0 | ~5 | 4 | /clear discipline ingevoerd na context rot ontdekking |

### Cumulative Quality

| Milestone | Wiki Files | Cross-links | Broken Links |
|-----------|-----------|-------------|--------------|
| v1.0 | 39 | 193 | 0 |

### Top Lessons (Verified Across Milestones)

1. Context rot bij lange sessies: /clear tussen GSD workflow stappen is verplicht
2. Broncode-first: elke architectuurbeschrijving geverifieerd tegen werkelijke code
