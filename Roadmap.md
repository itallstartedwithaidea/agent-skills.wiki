# Roadmap — Agent Skills™ Future Plans

This roadmap outlines the planned development of Agent Skills™ through 2026 and beyond. Priorities may shift based on community feedback and platform ecosystem changes.

> **Want to influence the roadmap?** [Open a discussion](https://github.com/itallstartedwithaidea/agent-skills/discussions) or vote on existing proposals.

---

## Timeline Overview

```mermaid
gantt
    title Agent Skills™ Roadmap 2026
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section v1.0 — Launch
    Initial Release (73+ skills)        :done, v1, 2026-04-10, 1d
    7 Language Translations              :done, v1lang, 2026-04-10, 1d
    Architecture Diagrams                :done, v1arch, 2026-04-10, 1d
    Wiki & Documentation                 :done, v1docs, 2026-04-10, 1d

    section v1.1 — Expansion
    20+ New Skills                       :active, v11skills, 2026-04-15, 45d
    Japanese Translation                 :v11ja, 2026-05-01, 30d
    Portuguese Translation               :v11pt, 2026-05-01, 30d
    Skill Quality Scoring                :v11quality, 2026-05-15, 30d
    Community Contributions Program      :v11community, 2026-05-01, 45d

    section v2.0 — Platform
    MCP Registry Listing                 :v2mcp, 2026-07-01, 30d
    Interactive Skill Builder            :v2builder, 2026-07-15, 45d
    Community Marketplace                :v2market, 2026-08-01, 45d
    Skill Analytics Dashboard            :v2analytics, 2026-08-15, 30d
    Skill Versioning & Updates           :v2version, 2026-07-01, 60d

    section v3.0 — Enterprise
    Team Collaboration                   :v3teams, 2026-10-01, 45d
    Custom Skill Hosting                 :v3hosting, 2026-10-15, 45d
    Enterprise Admin Dashboard           :v3admin, 2026-11-01, 45d
    SSO & SCIM Integration               :v3sso, 2026-11-01, 30d
    Audit Logging                        :v3audit, 2026-11-15, 30d
```

---

## Q2 2026 — v1.1: Expansion

**Release target:** June 2026

### 20+ New Skills

Expanding the library with high-demand skills across all categories:

| Category | Planned Skills |
|----------|---------------|
| Google Ads | Shopping Campaign Optimizer, Conversion Tracking Debugger, Asset Group Manager |
| Software Development | API Design Reviewer, Database Schema Optimizer |
| AI Agent Engineering | Agent Benchmarker, Prompt Regression Tester |
| Web & Frontend | Progressive Web App Builder, Design System Auditor |
| Scientific & Research | Statistical Power Calculator, Meta-Analysis Engine |
| New: Data Engineering | ETL Pipeline Builder, Data Quality Validator, Schema Evolution Manager |

### Japanese & Portuguese Translations

Adding two new languages to expand our reach in key developer markets:

- **Japanese (ja)** — Japan's thriving AI engineering community
- **Portuguese (pt)** — Brazil's rapidly growing tech ecosystem

This brings the total supported languages to **9**.

### Skill Quality Scoring

Introducing automated quality scores for every skill based on:
- Instruction clarity and structure
- Trigger phrase specificity
- Platform test coverage
- Community rating and usage data

### Community Contributions Program

A structured program to encourage and recognize community contributions:
- Monthly "Skill of the Month" spotlight
- Contributor leaderboard on the wiki
- Swag and recognition for top contributors

---

## Q3 2026 — v2.0: Platform

**Release target:** September 2026

### MCP Registry Listing

Publish Agent Skills™ to the official MCP (Model Context Protocol) registry, making skills discoverable and installable directly from any MCP-compatible agent:

```bash
mcp install agent-skills
```

### Interactive Skill Builder

A web-based tool at [googleadsagent.ai/skill-builder](https://googleadsagent.ai) that guides users through creating new skills:
- Step-by-step SKILL.md wizard
- Real-time format validation
- AI-assisted instruction generation
- One-click PR submission to the repository

### Community Marketplace

A curated marketplace for community-contributed skills:
- Browse and discover skills by category, rating, and platform
- One-click install to any supported agent platform
- Author profiles and contribution history
- Quality badges (Verified, Production-Tested, Community Favorite)

### Skill Analytics Dashboard

For skill authors:
- Installation counts and trends
- Usage analytics (how often skills are activated)
- User feedback and ratings
- Performance metrics (task completion rate)

### Skill Versioning & Updates

Semantic versioning for skills with automatic update notifications:
- `SKILL.md` version field enforcement
- Breaking change detection
- Automated update notifications in agent platforms
- Rollback support for enterprise users

---

## Q4 2026 — v3.0: Enterprise

**Release target:** December 2026

### Team Collaboration

Multi-user skill management for teams:
- Shared skill libraries within organizations
- Role-based access control (Admin, Author, Viewer)
- Collaborative skill editing with conflict resolution
- Team-wide skill deployment and synchronization

### Custom Skill Hosting

Host private skill repositories for proprietary knowledge:
- Private skill registries with access control
- Self-hosted option for air-gapped environments
- Integration with GitHub Enterprise and GitLab
- Custom domain support for skill discovery

### Enterprise Admin Dashboard

Centralized management console:
- Organization-wide skill usage analytics
- Compliance and audit logging
- User management and provisioning
- Budget and cost tracking for API usage

### SSO & SCIM Integration

Enterprise identity management:
- SAML 2.0 and OIDC single sign-on
- SCIM provisioning for automated user management
- Integration with Okta, Azure AD, and Google Workspace

### Audit Logging

Comprehensive audit trail for compliance:
- Every skill activation logged with timestamp, user, and context
- Tool execution logging with input/output capture
- Exportable audit reports for SOC 2 and ISO 27001
- Configurable retention policies

---

## Beyond 2026

Our long-term vision for Agent Skills™:

### Autonomous Skill Generation
AI agents that can write new skills by observing expert behavior — the library that grows itself.

### Cross-Agent Skill Sharing
Real-time skill sharing between agents in a team, enabling collaborative problem-solving where one agent's expertise complements another's.

### Domain-Specific Skill Packs
Pre-configured skill bundles for specific industries:
- **Healthcare** — HIPAA compliance, clinical trial design, medical literature review
- **Finance** — Portfolio optimization, risk modeling, regulatory compliance
- **Legal** — Contract analysis, case law research, compliance checking
- **E-commerce** — Product catalog optimization, pricing strategy, customer segmentation

### Skill Composition Language
A declarative language for composing skills into complex workflows:

```yaml
workflow: full-account-optimization
steps:
  - skill: audit-engine
    output: audit_results
  - skill: keyword-research
    input: audit_results.keyword_gaps
    parallel: true
  - skill: bid-optimizer
    input: audit_results.bid_issues
    parallel: true
  - skill: performance-reporter
    input: [keyword_results, bid_results]
```

### Global Skill Network
A decentralized network of skill repositories where anyone can publish, discover, and install skills from a global registry — like npm for AI agent expertise.

---

> **Have ideas for the roadmap?** We'd love to hear them. [Open a discussion](https://github.com/itallstartedwithaidea/agent-skills/discussions) or reach out at [hello@googleadsagent.ai](mailto:hello@googleadsagent.ai).
