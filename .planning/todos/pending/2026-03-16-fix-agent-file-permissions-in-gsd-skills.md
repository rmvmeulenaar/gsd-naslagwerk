---
created: 2026-03-16T00:00:00
title: Fix agent file permissions in GSD skills
area: tooling
files:
  - ~/.claude/get-shit-done/bin/gsd-tools.cjs
  - ~/.claude/get-shit-done/workflows/new-project.md
---

## Problem

Achtergrond research agents (gespawned via Agent tool met subagent_type=Explore) faalden tijdens /gsd:new-project omdat ze geen toegang hadden tot bestanden buiten de working directory — specifiek `~/.claude/get-shit-done/`. De agents kregen permission errors bij het lezen van GSD-bronbestanden.

Dit is een GSD-breed probleem: elke workflow die agents spawnt om GSD-broncode te analyseren loopt hier tegenaan als de working directory niet `~/.claude/` zelf is.

## Solution

Opties om te onderzoeken:
1. **Absolute paden in agent prompts** — agents expliciet instrueren met volledige paden (`/Users/.../get-shit-done/`) in plaats van relatieve
2. **Pre-load strategie** — relevante broncode eerst inlezen in de orchestrator en als context meegeven aan agents
3. **Worktree met symlinks** — agents in een worktree draaien die symlinks bevat naar de GSD-directory
4. **Permission scope uitbreiden** — onderzoeken of Agent tool permissions breder geconfigureerd kunnen worden
