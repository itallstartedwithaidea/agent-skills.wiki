[English](Getting-Started) | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | **[Nederlands](Getting-Started-nl)** | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# Aan de Slag met Agent Skills™

> Leer hoe u Agent Skills™ installeert, configureert en uw eerste AI-agentvaardigheden uitvoert.

## Vereisten

| Vereiste | Versie | Doel |
|----------|--------|------|
| Node.js | ≥ 18.0 | Runtime-omgeving |
| npm/pnpm | ≥ 9.0 | Pakketbeheer |
| Git | ≥ 2.40 | Versiebeheer |
| AI-provider API-sleutel | — | Claude, OpenAI of Gemini |

## Installatie

```bash
# Stap 1: Repository klonen
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills

# Stap 2: Afhankelijkheden installeren
npm install

# Stap 3: Omgevingsvariabelen instellen
cp .env.example .env
# Bewerk .env met uw API-sleutels
```

## Snel Starten

### Optie A: Als MCP-server

```bash
npm run mcp:start
```

Voeg toe aan uw `mcp_config.json`:

```json
{
  "mcpServers": {
    "agent-skills": {
      "command": "node",
      "args": ["./dist/mcp-server.js"]
    }
  }
}
```

### Optie B: Direct gebruik in Cursor

Kopieer de gewenste `SKILL.md`-bestanden naar uw `.cursor/skills/`-map:

```bash
cp skills/google-ads/*.md ~/.cursor/skills/
```

## Uw Eerste Vaardigheid Laden

```mermaid
sequenceDiagram
    participant U as Gebruiker
    participant A as AI Agent
    participant S as Skill Loader
    participant SK as SKILL.md

    U->>A: "Optimaliseer mijn Google Ads campagne"
    A->>S: loadSkill("google-ads-optimizer")
    S->>SK: Lees SKILL.md
    SK-->>A: Instructies + context
    A-->>U: Geoptimaliseerd campagneplan
```

## Projectstructuur

```
agent-skills/
├── skills/           # Alle SKILL.md bestanden
│   ├── google-ads/   # Google Ads vaardigheden (12)
│   ├── claude-mythos/# Claude Mythos technieken (10)
│   └── ...           # Overige categorieën
├── src/              # Broncode
│   ├── mcp-server.ts # MCP-server implementatie
│   └── buddy/        # Buddy™ Agent
├── tests/            # Testbestanden
└── docs/             # Documentatie
```

## Volgende Stappen

- 📚 [Vaardigheden Catalogus](Skills-Catalog-nl) — Bekijk alle beschikbare vaardigheden
- 🏗️ [Architectuur](Architecture-nl) — Begrijp hoe het werkt
- 📖 [API Referentie](API-Reference-nl) — Volledige API-documentatie

---

*Terug naar [Startpagina](Home-nl)*
