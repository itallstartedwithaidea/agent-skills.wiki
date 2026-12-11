[English](Home) | [Français](Home-fr) | [Español](Home-es) | [中文](Home-zh) | **[Nederlands](Home-nl)** | [Русский](Home-ru) | [한국어](Home-ko)

---

# Agent Skills™ — De Definitieve AI Agent Vaardigheden Bibliotheek voor Google Ads

> **87+ productieklare AI-agentvaardigheden** voor Google Ads, campagneoptimalisatie, Claude Mythos-technieken en nog veel meer — samengesteld door [googleadsagent.ai™](https://googleadsagent.ai)

[![Buddy™ Agent](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/buddy-agent.png)](Architecture)

## Wat is Agent Skills™?

**Agent Skills™** is de meest uitgebreide open-source bibliotheek van AI-agentvaardigheden, speciaal ontworpen voor Google Ads-campagnebeheer en AI-engineering. Elke vaardigheid is een zelfstandig, herbruikbaar `SKILL.md`-bestand dat door elke AI-agent kan worden geladen.

### Belangrijkste Kenmerken

| Kenmerk | Beschrijving |
|---------|-------------|
| **87+ Vaardigheden** | In 10 categorieën, van Google Ads tot beveiliging |
| **Productiekwaliteit** | Elke vaardigheid is getest en gedocumenteerd |
| **Agentisch Ontwerp** | Ontworpen voor autonome AI-agenten |
| **MCP Server** | Model Context Protocol integratie |
| **Buddy™ Agent** | Ingebouwde orkestrator voor vaardigheden |

## Architectuur Overzicht

![Buddy Agent Architectuur](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

```mermaid
graph TD
    A[User Request] --> B[Buddy™ Agent]
    B --> C{Skill Router}
    C --> D[Google Ads Skills]
    C --> E[Claude Mythos Skills]
    C --> F[Engineering Skills]
    C --> G[Infrastructure Skills]
    D --> H[Campaign Optimizer]
    D --> I[Bid Manager]
    E --> J[Advanced Prompting]
    E --> K[Agent Techniques]
```

## Snel Starten

```bash
# Repository klonen
git clone https://github.com/itallstartedwithaidea/agent-skills.git

# Buddy™ Agent installeren
cd agent-skills && npm install

# MCP-server starten
npm run mcp:start
```

## Vaardigheden Taxonomie

![Vaardigheden Taxonomie](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/skills-taxonomy.png)

### Categorieën Overzicht

| Categorie | Aantal | Beschrijving |
|-----------|--------|-------------|
| 🎯 Google Ads | 26 | Campagnebeheer, biedingen, doelgroepen |
| 🧠 Claude Mythos | 10 | Geavanceerde agent-technieken |
| 🤖 AI Engineering | 10 | Agent-ontwerp, RAG, evaluatie |
| 💻 Software Dev | 8 | TDD, code-review, architectuur |
| 🌐 Web & Frontend | 6 | React, Next.js, prestaties |
| ⚙️ Infrastructuur | 6 | Cloudflare, Docker, CI/CD |
| 🔬 Wetenschappelijk | 8 | Data-analyse, onderzoek |
| 📋 Productiviteit | 6 | Automatisering, workflows |
| 🔒 Beveiliging | 4 | Auditing, compliance |
| 🎨 Media | 3 | Beeldverwerking, creatief |

## Multi-Model Routering

![Multi-Model Routering](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

Agent Skills™ ondersteunt intelligente model-routering, waarbij taken automatisch worden toegewezen aan het meest geschikte AI-model op basis van complexiteit, kosten en snelheid.

## Volgende Stappen

- 📖 [Aan de Slag](Getting-Started-nl) — Installatie en eerste configuratie
- 📚 [Vaardigheden Catalogus](Skills-Catalog-nl) — Blader door alle 87+ vaardigheden
- 🏗️ [Architectuur](Architecture-nl) — Technische diepgang
- 🤝 [Bijdragen](Contributing-nl) — Word onderdeel van de gemeenschap

---

*Onderhouden door [itallstartedwithaidea](https://github.com/itallstartedwithaidea) · Aangedreven door [googleadsagent.ai™](https://googleadsagent.ai)*
