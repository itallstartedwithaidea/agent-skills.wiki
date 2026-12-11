# Changelog

All notable changes to Agent Skills™ are documented in this file. This project adheres to [Semantic Versioning](https://semver.org/).

---

## v1.2.0 (2026-12-11)

### Added

- **14 Google Ads skills** — GAQL analysis, safe changes, PPC math, MCP connection, search terms and negatives, bidding strategy, performance diagnosis, Demand Gen, placement review, experiments, offline and enhanced conversions, account structure, ad assets, and Google Ads Scripts. The fields in every query were checked against Google Ads API v26, and the Python samples were run.

### Changed

- **Skill descriptions** — All 12 existing Google Ads skills now say when to use them, so an agent picks the right one.
- **Performance Max skill** — New queries for settings, channels, asset groups, assets and search terms. Removed the Best/Good/Low asset ratings, which Google dropped from the API, and the advice that negative keywords need a Google rep.
- **Dated advice** — Removed similar audiences, First Input Delay, and volume minimums for data-driven attribution. Noted where Smart Bidding ignores bid adjustments.
- **Unsupported numbers** — Removed or relabelled uplift and savings figures that had no source.

---

## v1.0.0 (2026-04-10)

The initial public release of Agent Skills™ — the open-source skills library powering [googleadsagent.ai™](https://googleadsagent.ai).

### Added

**Skills Library**
- 73+ production-ready skills across 10 categories
- **Google Ads** (12 skills): Audit Engine, Campaign Builder, Keyword Research, Ad Copy Generator, Bid Optimizer, Budget Allocator, Quality Score Analyzer, Negative Keyword Manager, Performance Reporter, Audience Targeting, Landing Page Analyzer, Competitor Intelligence
- **Software Development** (8 skills): Code Review, Test Generator, Refactoring Advisor, Debug Detective, Architecture Reviewer, Documentation Generator, Migration Planner, Performance Profiler
- **Web & Frontend** (6 skills): React Architect, Next.js Builder, CSS Systems, Accessibility Auditor, Web Performance, UI Component Library
- **AI Agent Engineering** (10 skills): Agent Orchestrator, Tool Calling Designer, Prompt Engineer, Memory Architect, Evaluation Framework, RAG Pipeline, Guardrails Designer, Fine-Tuning Advisor, MCP Server Builder, Agent Debugger
- **Infrastructure & DevOps** (6 skills): CI/CD Pipeline, Docker Architect, Kubernetes Operator, Cloudflare Workers, Terraform IaC, Observability
- **Scientific & Research** (8 skills): Data Analyst, Literature Reviewer, Hypothesis Tester, Bioinformatics, Climate Modeler, NLP Researcher, Research Paper Writer, Lab Notebook
- **Claude Mythos** (10 skills): Cognitive Scaffolding, Temporal Reasoning, Adversarial Self-Critique, Metacognitive Monitoring, Analogical Transfer, Causal Reasoning, Socratic Decomposition, Perspective Synthesis, Failure Mode Analysis, Emergent Abstraction
- **Productivity & Low-Code** (6 skills): Workflow Automator, Spreadsheet Engineer, API Integrator, Email Automation, No-Code App Builder, Meeting Optimizer
- **Security** (4 skills): Vulnerability Scanner, Secrets Manager, Auth Architect, Compliance Auditor
- **Media & Creative** (3 skills): Image Generator, Video Script Writer, Content Repurposer

**Translations**
- All 73+ skills available in 7 languages: English, French, Spanish, Chinese, Dutch, Russian, Korean
- Wiki landing page translated into all 7 languages

**Architecture & Documentation**
- 4 architecture diagrams: Buddy™ Agent Architecture, Skills Taxonomy, Multi-Model Routing, Agent Lifecycle
- 4 screenshots: Buddy™ Agent, Audit Engine, Homepage, Tools Index
- Comprehensive GitHub wiki with 14 pages: Home, Getting Started, Skills Catalog, Google Ads Skills, Claude Mythos, Architecture, API Reference, Contributing, FAQ, Roadmap, Changelog, Credits, Sidebar, Footer
- SKILL.md format specification with annotated template
- Full API reference for Buddy™ Agent WebSocket, SSE, and REST endpoints

**Platform Support**
- Claude Code — native plugin installation
- Cursor — native plugin installation
- OpenAI Codex — plugin installation
- Gemini CLI — extension installation
- npm universal installer: `npx skills add`
- Manual git clone installation

**Infrastructure**
- CI/CD pipeline with format validation, link checking, duplicate detection, and spell checking
- Automated deployment to skill registries on merge
- GitHub Actions workflows for testing and release

### Notes

This is the initial release. Agent Skills™ has been battle-tested in production at [googleadsagent.ai™](https://googleadsagent.ai) since January 2026. The open-source release makes these skills available to the entire AI agent community.

Special thanks to all contributors and the open-source projects that inspired this work. See [Credits](Credits) for full attribution.

---

> **Subscribe to releases:** Watch the [repository](https://github.com/itallstartedwithaidea/agent-skills) on GitHub to be notified of new versions.
