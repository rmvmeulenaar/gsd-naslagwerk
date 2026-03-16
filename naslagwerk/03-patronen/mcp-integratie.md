# MCP Server Combinaties

`PAT-04 | Integratie | Gerelateerd:` [Config Systeem](../01-architectuur/config-systeem.md)

---

## Scenario

Je wilt dat GSD's research-fase betere resultaten oplevert. De standaard discovery-flow werkt met wat Claude al weet uit trainingsdata, maar bij nieuwe libraries, recente API-wijzigingen of versie-specifieke documentatie schiet dat tekort. MCP servers verrijken de input die GSD-agents ontvangen met actuele, externe informatie.

GSD is een **MCP-consumer**, geen MCP-provider. Het framework biedt geen eigen MCP server aan de buitenwereld. Wat het wel doet: twee bestaande MCP-mechanismen benutten als input-verrijking voor research-agents.

---

## Context7: Library Documentatie

Context7 levert actuele documentatie van libraries en frameworks, direct opvraagbaar door GSD-agents.

**Waar het gebruikt wordt:**
- `gsd-phase-researcher` en `gsd-project-researcher` in discovery-flows
- `discuss-phase` bij library-keuzes en framework-vergelijkingen

**Tool calls die GSD-agents maken:**
1. `mcp__context7__resolve-library-id` — vertaalt een library-naam naar een Context7-compatible ID
2. `mcp__context7__query-docs` — haalt documentatie op voor dat ID

**Activatie:** Context7 MCP moet geconfigureerd zijn in je Claude Code settings. Dit is een Claude Code MCP-configuratie, niet een GSD-configuratie. Raadpleeg de Claude Code documentatie voor MCP server setup.

**Wanneer nuttig:**
- Nieuwe library die je nog niet eerder gebruikte
- Versie-specifieke API vragen (v4 vs v5 migratie)
- Framework documentatie die recent gewijzigd is
- Vergelijking tussen libraries op basis van actuele docs

**Wanneer overbodig:**
- Stabiele, goed-bekende libraries (React basics, Express routing)
- Projecten zonder externe dependencies

---

## Brave Search: Web Research

Brave Search geeft GSD-agents toegang tot actuele zoekresultaten. Het is een optionele verbetering, geen vereiste.

**Configuratie in GSD:**

```json
// .planning/config.json
{
  "brave_search": true
}
```

De default is `false`. GSD activeert Brave Search alleen als de config-key expliciet op `true` staat.

**API key instellen (eenmalig):**

```bash
mkdir -p ~/.gsd && echo "jouw-api-key" > ~/.gsd/brave_api_key
```

Alternatief: zet de `BRAVE_API_KEY` environment variable.

**Gebruik door agents:**

```bash
gsd-tools websearch "query" --limit 10 --freshness week
```

Research-agents gebruiken dit commando automatisch wanneer `brave_search: true` is geconfigureerd.

**Fallback:** Als `brave_search: false` (default), gebruiken agents de ingebouwde WebSearch tool van Claude Code. Die werkt zonder API key maar levert minder gerichte resultaten.

**Wanneer nuttig:**
- Recente informatie die niet in trainingsdata zit
- State-of-the-art vergelijkingen (welke tool is nu het beste voor X?)
- Actuele pricing, beschikbaarheid, of compatibility-informatie
- Technische blog posts en recente releases

---

## Kopieerbare Templates

### Brave Search activeren

```json
// .planning/config.json — voeg brave_search toe
{
  "brave_search": true
}
```

```bash
# Brave API key instellen (eenmalig)
mkdir -p ~/.gsd && echo "jouw-api-key" > ~/.gsd/brave_api_key
```

### Context7 controleren

Context7 heeft geen GSD-configuratie nodig. Controleer of het beschikbaar is in je Claude Code MCP setup. Als het geconfigureerd is, gebruiken research-agents het automatisch.

---

## Beperkingen

- **MCP servers zijn Claude Code configuratie**, niet GSD-configuratie. GSD kan geen MCP servers installeren of activeren — dat doe je in Claude Code's settings.
- **Context7 vereist een werkende MCP server setup.** Zonder Context7 MCP in je Claude Code config worden de tool calls genegeerd.
- **Brave Search vereist een API key.** Een gratis tier is beschikbaar via Brave's developer portal. Zonder key werkt de fallback (ingebouwde WebSearch).
- **GSD heeft geen eigen MCP server.** Het consumeert bestaande MCP servers maar biedt er geen aan.
- **Geen versie-garanties voor Context7.** De MCP-specificatie evolueert; raadpleeg Context7's eigen documentatie voor actuele setup-instructies.

---

## Zie ook

- [Config Systeem](../01-architectuur/config-systeem.md) — `brave_search` config key en defaults
- [Model Selectie](../01-architectuur/model-selectie.md) — welke agents research doen (en dus MCP benutten)
