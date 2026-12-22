# Agent Skills™ — The Definitive AI Agent Skills Library for Google Ads

**English** | [Français](Home-fr) | [Español](Home-es) | [中文](Home-zh) | [Nederlands](Home-nl) | [Русский](Home-ru) | [한국어](Home-ko)

**Agent Skills™** is the premier open-source skills library powering [googleadsagent.ai™](https://ahmeego.com), the AI-powered Google Ads management platform trusted by advertisers worldwide. With **87+ production-ready skills** spanning **10 categories** and **7 languages**, Agent Skills™ transforms any compatible AI coding agent — including Claude Code, Cursor, Codex, and Gemini CLI — into a domain expert capable of managing Google Ads campaigns, engineering AI agents, conducting scientific research, and much more.

![Buddy™ Agent — the intelligent orchestrator powering googleadsagent.ai™](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/buddy-agent.png)

---

## Why Agent Skills™?

- **Comprehensive** — 87+ meticulously crafted skills across 10 categories, from Google Ads campaign optimization to advanced cognitive architectures. Every skill ships with structured instructions, use-case triggers, platform compatibility metadata, and real-world examples.
- **Production-Proven** — These are not theoretical exercises. Agent Skills™ powers the live [googleadsagent.ai™](https://ahmeego.com) platform, where the Buddy™ Agent orchestrates Google Ads management for real advertisers with real budgets every single day.
- **Universal** — Agent Skills™ works across every major AI agent platform. Whether you use Claude Code, Cursor, OpenAI Codex, or Gemini CLI, skills are automatically discovered and activated with zero configuration.

---

## Quick Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, setup, and your first skill in 60 seconds |
| [Skills Catalog](Skills-Catalog) | Complete catalog of all 87+ skills across 10 categories |
| [Google Ads Skills](Google-Ads-Skills) | Deep dive into the 26 Google Ads skills |
| [Claude Mythos](Claude-Mythos) | 10 advanced agent techniques — original research |
| [Architecture](Architecture) | System design, Buddy™ Agent, multi-model routing |
| [API Reference](API-Reference) | Connecting agents to live Google Ads data |
| [Contributing](Contributing) | How to add skills, translate, and submit PRs |
| [FAQ](FAQ) | Frequently asked questions |
| [Roadmap](Roadmap) | What's coming next |
| [Changelog](Changelog) | Release history |
| [Credits](Credits) | Attribution and acknowledgments |

---

## Architecture Overview

Agent Skills™ is built on a layered architecture centered around the **Buddy™ Agent**, an intelligent orchestrator that routes tasks to the right model, discovers relevant skills, and manages the full agent lifecycle.

```mermaid
graph TB
    subgraph "Client Layer"
        A[Claude Code] --> D[Skill Discovery]
        B[Cursor] --> D
        C[Codex / Gemini] --> D
    end

    subgraph "Agent Skills™ Core"
        D --> E[SKILL.md Parser]
        E --> F[Skill Registry — 87+ Skills]
        F --> G[Category Router]
    end

    subgraph "Buddy™ Agent — googleadsagent.ai™"
        G --> H[Multi-Model Router]
        H --> I[Claude Opus / Sonnet]
        H --> J[Gemini Pro]
        H --> K[GPT-6.2 Sol]
        I --> L[Tool Executor]
        J --> L
        K --> L
    end

    subgraph "Infrastructure"
        L --> M[Google Ads API]
        L --> N[MCP Server]
        L --> O[Cloudflare Workers]
        O --> P[Durable Objects]
        O --> Q[KV / R2 / D1]
    end
```

![Agent Skills™ Architecture](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

> For the full technical deep dive, see [Architecture](Architecture).

---

## Skills at a Glance

| Category | Skills | Description | Wiki Page |
|----------|--------|-------------|-----------|
| Google Ads | 26 | Campaign management, audit, optimization, reporting | [Google Ads Skills](Google-Ads-Skills) |
| AI Agent Engineering | 10 | Agent design, tool calling, orchestration, memory | [AI Engineering](Skills-Catalog#ai-agent-engineering) |
| Claude Mythos | 10 | Advanced cognitive techniques — original research | [Claude Mythos](Claude-Mythos) |
| Software Development | 8 | Code review, testing, refactoring, debugging | [Software Dev](Skills-Catalog#software-development) |
| Scientific & Research | 8 | Data analysis, literature review, hypothesis testing | [Scientific](Skills-Catalog#scientific--research) |
| Web & Frontend | 6 | React, Next.js, accessibility, performance | [Web & Frontend](Skills-Catalog#web--frontend) |
| Infrastructure & DevOps | 6 | CI/CD, Docker, Kubernetes, Cloudflare Workers | [Infrastructure](Skills-Catalog#infrastructure--devops) |
| Productivity & Low-Code | 6 | Automation, workflows, integrations | [Productivity](Skills-Catalog#productivity--low-code) |
| Security | 4 | Vulnerability scanning, secrets management, OWASP | [Security](Skills-Catalog#security) |
| Media & Creative | 3 | Image generation, video editing, content creation | [Media](Skills-Catalog#media--creative) |

---

## Get Started

Claude Code:

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

Cursor, Codex, Gemini CLI and others:

```bash
npx skills add itallstartedwithaidea/agent-skills
```

> For other methods, see [Getting Started](Getting-Started).

---

## The googleadsagent.ai™ Platform

[googleadsagent.ai™](https://ahmeego.com) is the AI-powered Google Ads management platform built on Agent Skills™. It features the **Buddy™ Agent** — an intelligent orchestrator that combines multi-model routing, persistent memory, and the full suite of Google Ads skills to deliver autonomous campaign management.

![googleadsagent.ai™ Homepage](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/homepage.png)

Key capabilities:
- **Autonomous Campaign Audits** — Buddy™ analyzes account structure, bidding strategy, keyword quality, and ad copy across your entire Google Ads account.
- **Real-Time Optimization** — Continuous monitoring and bid adjustments powered by multi-model AI routing.
- **Natural Language Control** — Talk to your campaigns in plain English. Buddy™ translates intent into Google Ads API actions.
- **Security** — OAuth 2.0 sign-in and encrypted credentials, hosted on Cloudflare.

---

## Community & Contributing

Agent Skills™ is open source under the MIT License. We welcome contributions of all kinds:

- **Add a new skill** — See the [Contributing Guide](Contributing) for the SKILL.md template and PR process.
- **Translate** — Help us reach more developers by translating skills into new languages. See the [Translation Guide](Contributing#translation-guide).
- **Report issues** — Found a bug or have an idea? [Open an issue](https://github.com/itallstartedwithaidea/agent-skills/issues).
- **Star the repo** — Show your support on [GitHub](https://github.com/itallstartedwithaidea/agent-skills).

> See the full list of contributors and acknowledgments on the [Credits](Credits) page.

## Use Buddy without any setup

**[Buddy by Ahmeego](https://ahmeego.com)** is our hosted Google Ads agent. No API keys needed.

- **Inside Claude, Cursor or Gemini CLI:** add the connector `https://mcp.ahmeego.com/mcp` and sign in with Google ([setup guide](https://ahmeego.com/docs/mcp/))
- **On the web:** [ahmeego.com](https://ahmeego.com)
- **On your phone:** [iPhone and Android](https://ahmeego.com/apps/)

Buddy reads Google Ads, Analytics and Search Console, and shows you every change before it is made.
