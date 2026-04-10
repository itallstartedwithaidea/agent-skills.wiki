[English](Getting-Started) | [Français](Getting-Started-fr) | **[Español](Getting-Started-es)** | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# Primeros Pasos con Agent Skills™

Esta guía te acompaña en la instalación, configuración y primer uso de Agent Skills™ en tu IDE.

## Requisitos Previos

- **Node.js** 18+ y **npm** 9+
- Un IDE compatible con agentes IA (Cursor, Windsurf, VS Code + Copilot)
- Git instalado en tu sistema
- (Opcional) Clave API de Claude para las habilidades Claude Mythos

## Instalación

### Método 1: Clon de Git (Recomendado)

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills
npm install
```

### Método 2: Paquete NPM

```bash
npm install -g @agent-skills/cli
agent-skills init mi-proyecto
```

### Método 3: Servidor MCP

```bash
npm install -g @agent-skills/mcp-server
agent-skills-mcp --port 3000
```

## Configuración

Crea un archivo `.agent-skills.yml` en la raíz de tu proyecto:

```yaml
version: "1.0"
skills:
  - google-ads/*
  - claude-mythos/*
agent:
  model: claude-sonnet-4
  audit: true
mcp:
  enabled: true
  port: 3000
```

## Inicio Rápido {#quick-start}

### Paso 1: Activar las Habilidades

En Cursor, añade las habilidades al directorio `.cursor/skills/`:

```bash
cp -r agent-skills/skills/ .cursor/skills/
```

### Paso 2: Probar una Habilidad

Abre tu IDE y pide a tu agente:

> «Crea una campaña de Google Ads de Búsqueda con las mejores prácticas para un e-commerce de zapatos.»

El agente cargará automáticamente la habilidad **Google Ads Campaign Builder** y generará una campaña optimizada.

### Paso 3: Usar el Servidor MCP

```bash
npm run mcp:start
```

El servidor expone las habilidades mediante el protocolo MCP, permitiendo que cualquier cliente compatible acceda a ellas.

## Estructura del Proyecto

```
agent-skills/
├── skills/                  # Biblioteca de habilidades
│   ├── google-ads/          # Habilidades Google Ads (12)
│   ├── claude-mythos/       # Habilidades Claude Mythos (10)
│   ├── ai-engineering/      # Ingeniería IA (10)
│   └── ...                  # Otras categorías
├── buddy-agent/             # Agente orquestador Buddy™
├── mcp-server/              # Servidor MCP
├── audit-engine/            # Motor de auditoría
└── docs/                    # Documentación
```

## Verificación de la Instalación

```bash
# Verificar que todo funciona
npm test

# Ejecutar la auditoría de habilidades
npm run audit

# Iniciar en modo desarrollo
npm run dev
```

## Próximos Pasos

- Explora el [Catálogo de Habilidades](Skills-Catalog-es) para descubrir todas las habilidades
- Revisa las [Habilidades de Google Ads](Google-Ads-Skills-es) para gestión de campañas
- Consulta la [Arquitectura](Architecture-es) para entender el funcionamiento interno
- Lee la [Referencia de API](API-Reference-es) para la integración MCP

---

*Volver al [Inicio](Home-es) | Impulsado por [googleadsagent.ai™](https://googleadsagent.ai)*
