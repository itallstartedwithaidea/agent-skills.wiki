**[English](Getting-Started)** | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# Getting Started

## Requirements

An AI agent that reads `SKILL.md` files, such as Claude Code, Cursor, Codex or Gemini CLI. The `npx` method also needs Node.js 18 or later.

## Install

### Claude Code

Add this repository as a plugin marketplace, then install the sets you want:

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

`ai-agent-engineering-skills`, `mythos-skills`, `software-dev-skills`, `security-skills`, or everything: `all-skills`.

### Cursor, Codex, Gemini CLI and others

Run this in your project. It asks which skills and which agents to install for:

```bash
npx skills add itallstartedwithaidea/agent-skills
```

### By hand

Copy the skill folders directly into your agent's skills folder, one level deep:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/*/* ~/.claude/skills/
```

## Try it

Start a new session and ask:

> Audit my Google Ads account and list the wasted spend.

## Update

```bash
npx skills update
```

```
/plugin marketplace update googleadsagent-skills
```

## If a skill is not used

Check that each skill sits at `<skills folder>/<skill name>/SKILL.md`, then start a new session. You can also name the skill in your request.

[Skills Catalog](Skills-Catalog) · [Google Ads Skills](Google-Ads-Skills)
