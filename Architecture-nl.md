[English](Architecture) | [Français](Architecture-fr) | [Español](Architecture-es) | [中文](Architecture-zh) | **[Nederlands](Architecture-nl)** | [Русский](Architecture-ru) | [한국어](Architecture-ko)

---

# Architectuur — Hoe Agent Skills™ Werkt

> Technisch overzicht van de architectuur, het vaardigheidsformaat en de systeemcomponenten van Agent Skills™.

## Systeemarchitectuur

![Buddy Agent Architectuur](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

### Componentenoverzicht

```mermaid
graph TB
    subgraph "Client Layer"
        A[Cursor IDE] --> B[MCP Protocol]
        C[CLI] --> B
        D[API Client] --> B
    end
    subgraph "Agent Layer"
        B --> E[Buddy™ Agent]
        E --> F[Skill Router]
        E --> G[Model Router]
        E --> H[Memory Manager]
    end
    subgraph "Skills Layer"
        F --> I[SKILL.md Files]
        I --> J[Google Ads Skills]
        I --> K[Claude Mythos Skills]
        I --> L[Engineering Skills]
    end
    subgraph "Infrastructure"
        G --> M[Claude API]
        G --> N[OpenAI API]
        G --> O[Gemini API]
    end
```

## Agent Levenscyclus

![Agent Levenscyclus](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/agent-lifecycle.png)

```mermaid
stateDiagram-v2
    [*] --> Initialized: Agent Start
    Initialized --> SkillLoading: Request Received
    SkillLoading --> Planning: Skills Loaded
    Planning --> Executing: Plan Created
    Executing --> Validating: Task Complete
    Validating --> Executing: Needs Revision
    Validating --> Complete: Validated
    Complete --> [*]
```

## Vaardigheidsformaat Specificatie

Elke vaardigheid volgt het `SKILL.md`-formaat:

```markdown
# Vaardigheidsnaam

> Eenregelige beschrijving

## Wanneer Gebruiken
Triggers en gebruikssituaties

## Instructies
Stapsgewijze instructies voor de agent

## Voorbeelden
Concrete voorbeelden van invoer en uitvoer
```

### Verplichte Secties

| Sectie | Doel | Vereist |
|--------|------|---------|
| Titel (H1) | Vaardigheidsnaam | ✅ |
| Beschrijving | Eenregelig overzicht | ✅ |
| Wanneer Gebruiken | Activeringsvoorwaarden | ✅ |
| Instructies | Kernlogica | ✅ |
| Voorbeelden | Gebruik demonstreren | Aanbevolen |

## Multi-Model Routering

![Multi-Model Routering](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

De Model Router selecteert automatisch het beste model op basis van:

- **Complexiteit** — Eenvoudige taken naar snelle modellen, complexe naar krachtige
- **Kosten** — Optimalisatie van API-kosten per taak
- **Latentie** — Snelheidsvereisten van de gebruiker
- **Capaciteiten** — Modelselectie op basis van vereiste functies

## MCP-server Architectuur

De MCP-server stelt vaardigheden beschikbaar als tools via het Model Context Protocol:

```typescript
interface SkillTool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
  execute(input: unknown): Promise<SkillResult>;
}
```

## Gerelateerde Pagina's

- 📖 [API Referentie](API-Reference-nl) — Volledige API-documentatie
- 📚 [Vaardigheden Catalogus](Skills-Catalog-nl) — Alle vaardigheden
- 🤝 [Bijdragen](Contributing-nl) — Eigen vaardigheden toevoegen

---

*Terug naar [Startpagina](Home-nl)*
