[English](Getting-Started) | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | **[Nederlands](Getting-Started-nl)** | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# Aan de slag

## Vereisten

Een AI-agent die `SKILL.md`-bestanden leest, zoals Claude Code, Cursor, Codex of Gemini CLI. Voor de `npx`-methode is ook Node.js 18 of nieuwer nodig.

## Installeren

### Claude Code

Voeg deze repository toe als marketplace en installeer de sets die je wilt:

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

`ai-agent-engineering-skills`, `mythos-skills`, `software-dev-skills`, `security-skills`, of alles: `all-skills`.

### Cursor, Codex, Gemini CLI en andere

Voer dit uit in je project. Je kiest welke skills je installeert en voor welke agents:

```bash
npx skills add itallstartedwithaidea/agent-skills
```

### Handmatig

Kopieer de mappen rechtstreeks naar de skillmap van je agent, één niveau diep:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/*/* ~/.claude/skills/
```

## Probeer het

Start een nieuwe sessie en vraag:

> Controleer mijn Google Ads-account en geef een lijst van verspilde uitgaven.

## Bijwerken

```bash
npx skills update
```

```
/plugin marketplace update googleadsagent-skills
```

## Als een skill niet wordt gebruikt

Controleer of elke skill in `<map>/<naam>/SKILL.md` staat en start een nieuwe sessie. Je kunt de skill ook bij naam noemen.

[Skillcatalogus](Skills-Catalog-nl) · [Google Ads-skills](Google-Ads-Skills-nl)
