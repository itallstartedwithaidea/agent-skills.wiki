[English](FAQ) | [Français](FAQ-fr) | **[Español](FAQ-es)** | [中文](FAQ-zh) | [Nederlands](FAQ-nl) | [Русский](FAQ-ru) | [한국어](FAQ-ko)

---

# Preguntas Frecuentes

Respuestas a las preguntas más comunes sobre Agent Skills™.

## General

### ¿Qué es Agent Skills™?

Agent Skills™ es una biblioteca de código abierto con más de 73 habilidades estructuradas diseñadas para agentes IA en IDEs modernos. Cada habilidad es un archivo `SKILL.md` que enseña a tu agente cómo realizar una tarea específica con experiencia de nivel profesional.

### ¿Qué IDEs son compatibles?

Agent Skills™ funciona con cualquier IDE que soporte agentes IA:
- **Cursor** — Integración nativa a través de `.cursor/skills/`
- **Windsurf** — A través del servidor MCP
- **VS Code + Copilot** — A través del servidor MCP
- **Cualquier cliente MCP** — Acceso completo mediante el protocolo MCP

### ¿Es gratuito Agent Skills™?

Sí. Agent Skills™ se publica bajo licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente, incluso en proyectos comerciales.

## Instalación y Configuración

### ¿Cómo instalo Agent Skills™?

Consulta la guía [Primeros Pasos](Getting-Started-es) para instrucciones detalladas. En resumen:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills && npm install
```

### ¿Es obligatorio el servidor MCP?

No. Puedes usar las habilidades directamente copiándolas en el directorio de habilidades de tu IDE. El servidor MCP es opcional y ofrece acceso programático adicional.

### ¿Cómo actualizo las habilidades?

```bash
cd agent-skills
git pull origin main
npm install
```

## Habilidades

### ¿Qué es un archivo SKILL.md?

Un archivo `SKILL.md` es un documento Markdown estructurado que contiene las instrucciones, ejemplos y barreras de seguridad que un agente IA debe seguir para realizar una tarea específica. Ver la [especificación del formato](Architecture-es#skill-format-specification).

### ¿Puedo crear mis propias habilidades?

¡Por supuesto! Sigue la guía [Contribuir](Contributing-es) para aprender a crear y compartir tus propias habilidades.

### ¿Se traducen los nombres de las habilidades?

No. Los nombres de las habilidades permanecen en inglés ya que son identificadores técnicos. Las descripciones e instrucciones pueden ser localizadas.

## Buddy™ Agent

### ¿Qué es Buddy™ Agent?

Buddy™ es el agente orquestador de Agent Skills™. Gestiona el enrutamiento multi-modelo, la carga automática de habilidades y la auditoría de calidad. Ver [Arquitectura](Architecture-es) para más detalles.

### ¿Qué modelos de IA se soportan?

Buddy™ soporta varios proveedores:
- **Anthropic** — Claude Opus, Sonnet, Haiku
- **OpenAI** — GPT-4o, GPT-4o-mini, GPT-3.5
- **Google** — Gemini Pro, Gemini Flash

### ¿Cómo funciona el enrutamiento multi-modelo?

El enrutador analiza la complejidad de cada solicitud y selecciona automáticamente el modelo más adecuado en términos de calidad, costo y velocidad. Ver [Arquitectura](Architecture-es).

## Solución de Problemas

### El agente no carga las habilidades

1. Verifica que los archivos estén en el directorio correcto (`.cursor/skills/`)
2. Reinicia tu IDE
3. Verifica los logs: `npm run dev -- --verbose`

### El servidor MCP no arranca

1. Verifica que el puerto 3000 esté disponible
2. Verifica Node.js 18+: `node --version`
3. Reinstala las dependencias: `rm -rf node_modules && npm install`

## Ver También

- [Primeros Pasos](Getting-Started-es) — Guía de instalación
- [Arquitectura](Architecture-es) — Funcionamiento interno
- [Contribuir](Contributing-es) — Cómo participar

---

*Volver al [Inicio](Home-es) | Impulsado por [googleadsagent.ai™](https://googleadsagent.ai)*
