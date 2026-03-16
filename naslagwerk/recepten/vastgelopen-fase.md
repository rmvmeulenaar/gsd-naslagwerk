# Recept: Vastgelopen Fase Diagnosticeren

**Wanneer:** Als een fase niet werkt na execute-phase, of als verify-work herhaaldelijk gaps vindt.

---

1. `/gsd:verify-work N` — identificeer precies welke requirements falen
2. `/gsd:diagnose-issues` — GSD spawnt parallelle debug-agents per gap om de root cause te vinden
3. `/gsd:plan-phase N --gaps` — maak gerichte fix-plannen op basis van de diagnose
4. `/gsd:execute-phase N --gaps-only` — voer alleen de fix-plannen uit
5. `/gsd:verify-work N` — controleer opnieuw

**Als nog steeds kapot:**
6. `/gsd:debug "beschrijf het probleem"` — diepere analyse met parallelle hypothese-agents

**Escalatie:** Na 3 mislukte pogingen voor hetzelfde gap: stop de cyclus, lees `.planning/debug/` voor de sessie-logs, onderzoek handmatig. Herhalen van dezelfde aanpak bij dezelfde fout is niet zinvol.

---

**Zie ook:** [../04-software/debug-scenario.md](../04-software/debug-scenario.md) voor de uitgewerkte walkthrough met verwachte outputs bij elke stap.
