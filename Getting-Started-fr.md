[English](Getting-Started) | **[Français](Getting-Started-fr)** | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# Démarrage

## Prérequis

Un agent IA qui lit les fichiers `SKILL.md`, comme Claude Code, Cursor, Codex ou Gemini CLI. La méthode `npx` demande aussi Node.js 18 ou plus récent.

## Installation

### Claude Code

Ajoutez ce dépôt comme marketplace, puis installez les ensembles voulus :

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

`ai-agent-engineering-skills`, `mythos-skills`, `software-dev-skills`, `security-skills`, ou tout: `all-skills`.

### Cursor, Codex, Gemini CLI et autres

Lancez cette commande dans votre projet. Elle demande quelles compétences installer et pour quels agents :

```bash
npx skills add itallstartedwithaidea/agent-skills
```

### À la main

Copiez les dossiers directement dans le dossier de compétences de votre agent, sur un seul niveau :

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/*/* ~/.claude/skills/
```

## Essayer

Ouvrez une nouvelle session et demandez :

> Audite mon compte Google Ads et liste les dépenses inutiles.

## Mettre à jour

```bash
npx skills update
```

```
/plugin marketplace update googleadsagent-skills
```

## Si une compétence n’est pas utilisée

Vérifiez que chaque compétence se trouve dans `<dossier>/<nom>/SKILL.md`, puis ouvrez une nouvelle session. Vous pouvez aussi nommer la compétence dans votre demande.

[Catalogue des compétences](Skills-Catalog-fr) · [Compétences Google Ads](Google-Ads-Skills-fr)
