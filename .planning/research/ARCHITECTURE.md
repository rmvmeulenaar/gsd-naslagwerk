# Research: Architectuur van het Naslagwerk

## Component Structuur

### Wiki-versie
```
naslagwerk/
├── index.md                    ← Inhoudsopgave + navigatie
├── 01-architectuur/
│   ├── overzicht.md
│   ├── command-flow.md         ← Commando → workflow → agent → tool
│   ├── gsd-tools.md            ← Centrale CLI anatomie
│   ├── state-management.md     ← STATE.md + frontmatter sync
│   ├── config-systeem.md       ← config.json, profielen, defaults
│   ├── model-selectie.md       ← Agent → model mapping
│   ├── git-integratie.md       ← Commit wrapper, branches
│   └── context-management.md   ← Context rot, /clear, frisse windows
├── 02-commandos/
│   ├── overzicht.md            ← Categorie-index
│   ├── projectstart.md         ← new-project, map-codebase, new-milestone
│   ├── fase-voorbereiding.md   ← discuss, research, list-assumptions
│   ├── plannen-uitvoeren.md    ← plan-phase, validate, execute-phase
│   ├── testen-debuggen.md      ← verify-work, diagnose, add-tests, debug
│   ├── snelle-taken.md         ← quick, quick --discuss, quick --full
│   ├── roadmap-beheer.md       ← add-phase, insert-phase, remove-phase, plan-milestone-gaps
│   ├── milestone.md            ← audit-milestone, complete-milestone
│   ├── sessie-management.md    ← progress, pause, resume
│   ├── configuratie.md         ← settings, set-profile, health
│   └── varianten.md            ← -team, -review-teamagents, -review-codexcli
├── 03-patronen/
│   ├── model-optimalisatie.md
│   ├── parallel-sequentieel.md
│   ├── claude-md-sturing.md
│   ├── mcp-combinaties.md
│   ├── vastgelopen-fase.md
│   ├── token-management.md
│   └── auto-mode.md
├── 04-software/
│   ├── greenfield.md
│   ├── brownfield.md
│   ├── debugging.md
│   ├── tdd-patronen.md
│   └── quick-tasks.md
├── 05-niet-software/
│   ├── principe.md             ← GSD is output-agnostisch
│   ├── boek-schrijven.md
│   ├── contentstrategie.md
│   ├── businessplan.md
│   ├── juridisch.md
│   └── creatief-strategisch.md
├── recepten/
│   ├── eerste-project.md
│   ├── vastgelopen-fase-fixen.md
│   ├── mid-project-scope-change.md
│   ├── boek-via-gsd.md
│   └── ...
├── changelog.md
└── appendix/
    ├── gsd-tools-reference.md  ← Alle gsd-tools.cjs commando's
    └── model-profiles.md       ← Volledige model-agent matrix
```

### Boek-versie
Doorlopend document met dezelfde content maar dan lineair geordend met chapter breaks.

## Data Flow
1. Gebruiker typt `/gsd:command`
2. Claude Code laadt skill → workflow .md
3. Workflow roept `gsd-tools.cjs init <command>` aan voor context
4. Orchestrator volgt workflow stappen
5. Agents worden gespawned via Agent tool met specifiek model
6. Agents schrijven naar .planning/ directory
7. gsd-tools.cjs commit wrapper handelt git af

## Build Order
1. Architectuur-hoofdstuk eerst (fundament)
2. Commando-referentie (bouwt op architectuur)
3. Recepten (concrete toepassing van commando's)
4. Geavanceerde patronen (verdieping)
5. Software + niet-software toepassingen (parallel)
6. Changelog + appendix (afrondend)
7. Engelse vertaling (laatste fase)

## Confidence: 85% — structuur kan verschuiven na requirements fase
