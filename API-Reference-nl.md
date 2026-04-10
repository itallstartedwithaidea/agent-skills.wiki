[English](API-Reference) | [Français](API-Reference-fr) | [Español](API-Reference-es) | [中文](API-Reference-zh) | **[Nederlands](API-Reference-nl)** | [Русский](API-Reference-ru) | [한국어](API-Reference-ko)

---

# API Referentie — Buddy™ Agent en MCP Server

> Volledige API-documentatie voor de Buddy™ Agent, MCP-server en CLI-interface.

## MCP Server API

### Vaardigheden Ophalen

```typescript
// Lijst van alle beschikbare vaardigheden
GET /skills
Response: {
  skills: Skill[];
  total: number;
  categories: string[];
}
```

### Vaardigheid Uitvoeren

```typescript
// Een specifieke vaardigheid uitvoeren
POST /skills/:skillId/execute
Body: {
  input: Record<string, unknown>;
  options?: {
    model?: string;
    timeout?: number;
    verbose?: boolean;
  }
}
Response: {
  result: unknown;
  metadata: {
    skillId: string;
    duration: number;
    model: string;
    tokensUsed: number;
  }
}
```

### Buddy™ Agent API

```typescript
// Buddy Agent initialiseren
const buddy = new BuddyAgent({
  apiKey: process.env.API_KEY,
  model: "claude-sonnet",
  skills: ["google-ads/*", "claude-mythos/*"],
});

// Taak uitvoeren
const result = await buddy.run({
  task: "Optimaliseer mijn Google Ads campagne",
  context: { accountId: "123-456-7890" },
});
```

## CLI Commando's

| Commando | Beschrijving |
|----------|-------------|
| `buddy run <skill>` | Vaardigheid uitvoeren |
| `buddy list` | Beschikbare vaardigheden tonen |
| `buddy search <query>` | Vaardigheden zoeken |
| `buddy audit <account>` | Google Ads account auditen |
| `buddy config` | Configuratie beheren |
| `buddy mcp:start` | MCP-server starten |

## Configuratie

```json
{
  "buddy": {
    "defaultModel": "claude-sonnet",
    "skillsPath": "./skills",
    "maxConcurrency": 5,
    "logging": {
      "level": "info",
      "output": "stdout"
    },
    "models": {
      "fast": "claude-haiku",
      "balanced": "claude-sonnet",
      "powerful": "claude-opus"
    }
  }
}
```

## Foutafhandeling

| Foutcode | Beschrijving | Oplossing |
|----------|-------------|-----------|
| `SKILL_NOT_FOUND` | Vaardigheid niet gevonden | Controleer de naam |
| `AUTH_FAILED` | Authenticatie mislukt | API-sleutel controleren |
| `RATE_LIMITED` | Snelheidslimiet bereikt | Even wachten |
| `EXECUTION_TIMEOUT` | Uitvoeringstijd overschreden | Timeout verhogen |

## Gerelateerde Pagina's

- 🏗️ [Architectuur](Architecture-nl) — Systeemontwerp
- 📖 [Aan de Slag](Getting-Started-nl) — Installatie
- ❓ [FAQ](FAQ-nl) — Veelgestelde vragen

---

*Terug naar [Startpagina](Home-nl)*
