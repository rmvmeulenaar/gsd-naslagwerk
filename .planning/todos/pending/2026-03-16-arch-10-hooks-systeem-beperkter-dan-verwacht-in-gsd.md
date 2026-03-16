---
created: 2026-03-16T13:54:40.290Z
title: "ARCH-10 hooks systeem beperkter dan verwacht in GSD"
area: tooling
files:
  - ~/.claude/get-shit-done/bin/lib/state.cjs
  - ~/.claude/get-shit-done/workflows/update.md
---

## Problem

ARCH-10 in de requirements verwacht een event-driven hooks systeem in GSD. Research tegen de broncode toont dat dit niet bestaat als eigen API. Wat er wel is:

1. **Claude Code SessionStart hook** — `gsd-check-update.js` draait bij sessiestart voor update checks. Dit is een Claude Code feature, geen GSD hooks API.
2. **STATE.md frontmatter als machine-readable interface** — `state json` output is ontworpen zodat externe scripts en CI pipelines GSD state kunnen lezen zonder fragiele regex parsing.
3. **`workflow._auto_chain_active`** — ephemere config vlag als event propagation mechanisme voor auto-advance chains.

Er is geen `on_event`, `hook`, of event-emitter code in de GSD lib/*.cjs bestanden.

## Solution

Twee opties:
1. **In het naslagwerk**: ARCH-10 eerlijk documenteren wat er IS, niet wat verwacht werd. Hooks = Claude Code hooks + STATE.md frontmatter als integration point. Geen eigen event-driven API claimen.
2. **In GSD zelf (toekomstig)**: Overwegen om een lichtgewicht hooks systeem toe te voegen (before_execute, after_plan, etc.) als feature request richting GSD maintainers. Dit is een GSD improvement, niet een naslagwerk taak.
