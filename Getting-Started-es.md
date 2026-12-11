[English](Getting-Started) | [Français](Getting-Started-fr) | **[Español](Getting-Started-es)** | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# Primeros pasos

## Requisitos

Un agente de IA que lea archivos `SKILL.md`, como Claude Code, Cursor, Codex o Gemini CLI. El método `npx` también necesita Node.js 18 o posterior.

## Instalación

### Claude Code

Añade este repositorio como marketplace e instala los conjuntos que quieras:

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

`ai-agent-engineering-skills`, `mythos-skills`, `software-dev-skills`, `security-skills`, o todo: `all-skills`.

### Cursor, Codex, Gemini CLI y otros

Ejecuta esto en tu proyecto. Pregunta qué habilidades instalar y para qué agentes:

```bash
npx skills add itallstartedwithaidea/agent-skills
```

### A mano

Copia las carpetas directamente en la carpeta de habilidades de tu agente, en un solo nivel:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/*/* ~/.claude/skills/
```

## Pruébalo

Abre una sesión nueva y pide:

> Audita mi cuenta de Google Ads y enumera el gasto desperdiciado.

## Actualizar

```bash
npx skills update
```

```
/plugin marketplace update googleadsagent-skills
```

## Si no se usa una habilidad

Comprueba que cada habilidad esté en `<carpeta>/<nombre>/SKILL.md` y abre una sesión nueva. También puedes nombrar la habilidad en tu petición.

[Catálogo de habilidades](Skills-Catalog-es) · [Habilidades de Google Ads](Google-Ads-Skills-es)
