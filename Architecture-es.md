[English](Architecture) | [Français](Architecture-fr) | **[Español](Architecture-es)** | [中文](Architecture-zh) | [Nederlands](Architecture-nl) | [Русский](Architecture-ru) | [한국어](Architecture-ko)

---

# Arquitectura — Cómo Funciona Agent Skills™

Este documento describe la arquitectura interna de Agent Skills™, incluyendo el formato de habilidades, el agente Buddy™, el servidor MCP y el motor de auditoría.

## Vista General de la Arquitectura

![Arquitectura de Buddy Agent](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

```mermaid
graph TB
    subgraph IDE["IDE (Cursor / Windsurf / VS Code)"]
        User[Usuario]
        Agent[Agente IA]
    end
    
    subgraph BuddyAgent["Buddy™ Agent"]
        Router[Enrutador Multi-Modelo]
        Loader[Cargador de Habilidades]
        Audit[Motor de Auditoría]
    end
    
    subgraph Skills["Biblioteca de Habilidades"]
        SK1[Google Ads]
        SK2[Claude Mythos]
        SK3[AI Engineering]
        SK4[Otros...]
    end
    
    subgraph MCP["Servidor MCP"]
        API[API REST]
        WSS[WebSocket]
    end
    
    User --> Agent
    Agent --> Router
    Router --> Loader
    Loader --> Skills
    Router --> Audit
    Agent --> MCP
    MCP --> Skills
```

## Ciclo de Vida del Agente

![Ciclo de vida del agente](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/agent-lifecycle.png)

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Agente IA
    participant B as Buddy™
    participant S as Habilidades
    participant Au as Auditoría
    
    U->>A: Solicitud
    A->>B: Análisis de la consulta
    B->>S: Carga la habilidad relevante
    S-->>B: Instrucciones SKILL.md
    B->>A: Prompt enriquecido
    A->>U: Ejecución experta
    A->>Au: Registro de ejecución
    Au-->>B: Puntuación de calidad
```

## Especificación del Formato de Habilidad {#skill-format-specification}

Cada habilidad se define en un archivo `SKILL.md` siguiendo una estructura estandarizada:

```markdown
# Nombre de la Habilidad

> Descripción breve en una línea

## Metadatos
- **Categoría:** google-ads | claude-mythos | ai-engineering | ...
- **Nivel:** Principiante | Intermedio | Avanzado | Experto
- **Modelos:** claude-sonnet-5-5, gpt-6.2-sol, gemini-4-carbon
- **Tags:** palabra-clave1, palabra-clave2

## Cuándo Usar
Condiciones de activación y casos de uso.

## Instrucciones
Instrucciones paso a paso que el agente debe seguir.

## Ejemplos
Ejemplos concretos de entrada/salida.

## Barreras de Seguridad
Restricciones y límites a respetar.
```

### Campos Obligatorios

| Campo | Descripción |
|---|---|
| `Nombre` | Identificador único de la habilidad |
| `Descripción` | Resumen de una línea |
| `Categoría` | Clasificación en la taxonomía |
| `Nivel` | Complejidad requerida |
| `Instrucciones` | Pasos de ejecución detallados |

### Campos Opcionales

| Campo | Descripción |
|---|---|
| `Modelos` | Modelos recomendados |
| `Tags` | Palabras clave para búsqueda |
| `Ejemplos` | Demostraciones de uso |
| `Barreras` | Límites y advertencias |

## Enrutamiento Multi-Modelo

![Enrutamiento Multi-Modelo](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

El enrutador multi-modelo analiza cada solicitud y selecciona el modelo óptimo en función de la complejidad, costo y especialización requerida.

| Criterio | Modelo Seleccionado |
|---|---|
| Tareas complejas, razonamiento largo | Claude Opus / GPT-6.2 Sol |
| Tareas comunes, buena calidad | Claude Sonnet / GPT-6 Luna |
| Tareas rápidas, bajo costo | Claude Haiku / GPT-6 Luna |
| Tareas multimodales | Gemini Pro / GPT-6.2 Sol |

## Motor de Auditoría

El motor de auditoría evalúa cada ejecución de habilidad en múltiples criterios:

- **Completitud** — ¿Se siguieron todos los pasos?
- **Exactitud** — ¿Son correctos los resultados?
- **Conformidad** — ¿Se respetaron las barreras de seguridad?
- **Rendimiento** — Tiempo de ejecución y uso de tokens

## Ver También

- [Referencia de API](API-Reference-es) — Documentación detallada de endpoints
- [Catálogo de Habilidades](Skills-Catalog-es) — Lista completa de habilidades
- [Contribuir](Contributing-es) — Cómo añadir nuevas habilidades

---

*Volver al [Inicio](Home-es) | Impulsado por [googleadsagent.ai™](https://googleadsagent.ai)*
