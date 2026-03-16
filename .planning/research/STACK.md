# Research: Stack & Technologie

## GSD Framework Stack (v1.22.4)

### Runtime
- **Node.js** — gsd-tools.cjs is de centrale CLI, draait via `node`
- **CommonJS modules** — alle lib bestanden zijn .cjs (geen ESM)
- **Claude Code** — host environment, levert tools (Read, Write, Bash, Agent, AskUserQuestion etc.)

### Broncode Structuur
```
~/.claude/get-shit-done/
├── bin/
│   ├── gsd-tools.cjs          ← CLI router (main entry point)
│   └── lib/
│       ├── core.cjs            ← Model profiles, git utils, phase utils
│       ├── commands.cjs        ← Standalone commands (slug, timestamp, commit, scaffold)
│       ├── config.cjs          ← Config CRUD (.planning/config.json)
│       ├── state.cjs           ← STATE.md operations + progression engine
│       ├── phase.cjs           ← Phase CRUD, lifecycle, plan indexing
│       ├── roadmap.cjs         ← Roadmap parsing + updates
│       ├── verify.cjs          ← Verification suite, health checks
│       ├── milestone.cjs       ← Milestone completion + requirements
│       ├── init.cjs            ← Compound init commands (workflow bootstrapping)
│       ├── template.cjs        ← Template fill operations
│       └── frontmatter.cjs     ← YAML frontmatter CRUD
├── workflows/                   ← 30+ workflow definitions (.md)
├── templates/                   ← Document templates
├── references/                  ← Shared reference docs
├── GSD-HANDLEIDING.md          ← Gebruikershandleiding
└── VERSION                      ← 1.22.4
```

### Agent Systeem
12 gespecialiseerde agent types met model selectie per profiel:

| Agent | Quality | Balanced | Budget |
|-------|---------|----------|--------|
| gsd-planner | opus | opus | sonnet |
| gsd-roadmapper | opus | sonnet | sonnet |
| gsd-executor | opus | sonnet | sonnet |
| gsd-phase-researcher | opus | sonnet | haiku |
| gsd-project-researcher | opus | sonnet | haiku |
| gsd-research-synthesizer | sonnet | sonnet | haiku |
| gsd-debugger | opus | sonnet | sonnet |
| gsd-codebase-mapper | sonnet | haiku | haiku |
| gsd-verifier | sonnet | sonnet | haiku |
| gsd-plan-checker | sonnet | sonnet | haiku |
| gsd-integration-checker | sonnet | sonnet | haiku |
| gsd-nyquist-auditor | sonnet | sonnet | haiku |

### Data Formaten
- **Markdown** met YAML frontmatter voor alle planning docs
- **JSON** voor config en tool output (gsd-tools.cjs communiceert via JSON stdout)
- **@file: protocol** voor grote payloads (>50KB worden naar tmpfile geschreven)

## Confidence: 95% — gebaseerd op directe broncode-analyse
