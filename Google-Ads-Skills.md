# Google Ads Skills — AI-Powered Campaign Management

The 12 Google Ads skills are the flagship category of Agent Skills™, powering the core of [googleadsagent.ai™](https://googleadsagent.ai)'s **Buddy™ Agent**. These skills transform any compatible AI coding agent into a Google Ads expert capable of auditing accounts, building campaigns, optimizing bids, and generating performance reports — all through natural language.

![Audit Engine — comprehensive Google Ads account analysis](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/audit-engine.png)

---

## The 12 Google Ads Skills

### Google Ads Audit Engine

The foundational skill for any Google Ads engagement. The Audit Engine performs a comprehensive analysis of an entire Google Ads account — evaluating campaign structure, bidding strategies, keyword health, ad copy quality, audience targeting, and budget allocation.

**Use cases:** New client onboarding, quarterly account reviews, identifying wasted spend, pre-optimization diagnostics.

**Key outputs:** Account health score, prioritized recommendations, wasted spend identification, competitor gap analysis.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/audit-engine/SKILL.md)

---

### Campaign Builder

Constructs new Google Ads campaigns from scratch based on business goals, target audience, and budget. The Campaign Builder skill guides the agent through campaign type selection, ad group structure, keyword grouping, bid strategy configuration, and ad copy drafting.

**Use cases:** Launching new products, entering new markets, seasonal campaigns, restructuring existing accounts.

**Key outputs:** Complete campaign structure, keyword lists, ad copy variants, recommended bid strategy.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/campaign-builder/SKILL.md)

---

### Keyword Research

AI-powered keyword discovery that goes beyond basic suggestion tools. This skill analyzes search intent, competition density, estimated CPCs, and long-tail opportunities to build comprehensive keyword strategies.

**Use cases:** New campaign planning, expanding existing coverage, competitive keyword conquest, seasonal keyword targeting.

**Key outputs:** Keyword lists with intent classification, CPC estimates, competition scores, recommended match types.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/keyword-research/SKILL.md)

---

### Ad Copy Generator

Generates high-converting responsive search ad (RSA) headlines and descriptions, display ad copy, and call-to-action variations. The skill follows Google Ads best practices for ad strength and relevance.

**Use cases:** Scaling ad creation across campaigns, A/B testing copy variants, refreshing stale ads, multilingual ad generation.

**Key outputs:** RSA headlines (15), descriptions (4), display ad variations, CTA recommendations.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/ad-copy-generator/SKILL.md)

---

### Bid Optimizer

Real-time bid management skill that analyzes performance data to recommend and execute bid adjustments. Supports Target ROAS, Target CPA, Maximize Conversions, and manual CPC strategies.

**Use cases:** Daily bid optimization, strategy transitions (manual to automated), seasonal bid adjustments, device and geo bid modifiers.

**Key outputs:** Bid recommendations by keyword, projected impact analysis, strategy migration plan.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/bid-optimizer/SKILL.md)

---

### Budget Allocator

Intelligent budget distribution across campaigns based on performance signals, business priorities, and diminishing returns analysis. Prevents overspend on underperforming campaigns and maximizes ROI across the account.

**Use cases:** Monthly budget planning, reallocating from underperformers, scaling winning campaigns, portfolio budget management.

**Key outputs:** Budget reallocation recommendations, projected performance impact, diminishing returns curves.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/budget-allocator/SKILL.md)

---

### Quality Score Analyzer

Diagnoses Quality Score issues at the keyword, ad group, and campaign level. Identifies the specific factors dragging down scores — expected CTR, ad relevance, or landing page experience — and provides actionable improvement plans.

**Use cases:** Reducing CPCs, improving ad rank, Quality Score recovery, new account optimization.

**Key outputs:** Quality Score breakdown by factor, prioritized fix list, projected CPC savings.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/quality-score-analyzer/SKILL.md)

---

### Negative Keyword Manager

Identifies search terms that waste budget and builds comprehensive negative keyword lists. Analyzes search term reports, identifies irrelevant traffic patterns, and recommends negative keyword match types.

**Use cases:** Weekly search term cleanup, new campaign protection, cross-campaign conflict resolution, brand protection.

**Key outputs:** Negative keyword lists by campaign/ad group, estimated savings, conflict detection report.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/negative-keyword-manager/SKILL.md)

---

### Performance Reporter

Generates executive-level performance reports with contextual insights, trend analysis, and actionable recommendations. Supports daily, weekly, monthly, and custom date ranges.

**Use cases:** Client reporting, executive dashboards, performance reviews, board presentations.

**Key outputs:** KPI summaries, trend charts data, insight narratives, next-period recommendations.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/performance-reporter/SKILL.md)

---

### Audience Targeting

Builds and refines audience segments for Display, Video, and Search campaigns. Covers in-market audiences, custom intent, remarketing lists, customer match, and similar audiences.

**Use cases:** Expanding reach beyond keywords, retargeting website visitors, lookalike targeting, audience layering.

**Key outputs:** Audience segment recommendations, targeting strategy, audience exclusion lists.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/audience-targeting/SKILL.md)

---

### Landing Page Analyzer

Audits landing pages for alignment with ad messaging, load performance, mobile responsiveness, and conversion optimization. Integrates with web scanning tools to provide data-driven recommendations.

**Use cases:** Improving Quality Score landing page component, conversion rate optimization, new landing page validation.

**Key outputs:** Landing page audit report, performance scores, specific improvement recommendations, competitive comparison.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/landing-page-analyzer/SKILL.md)

---

### Competitor Intelligence

Analyzes competitor advertising strategies using auction insights, ad previews, and market positioning data. Identifies competitive gaps and opportunities for differentiation.

**Use cases:** Competitive positioning, bid strategy against competitors, market entry analysis, share of voice tracking.

**Key outputs:** Competitor ad analysis, auction insight reports, competitive gap assessment, strategic recommendations.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/competitor-intelligence/SKILL.md)

---

## Integration with Buddy™ Agent

In production at [googleadsagent.ai™](https://googleadsagent.ai), these 12 skills are orchestrated by the **Buddy™ Agent** — the platform's intelligent AI orchestrator. Buddy™ combines multi-model routing with persistent memory to deliver continuous, context-aware Google Ads management.

![Buddy™ Agent — the intelligent orchestrator](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/buddy-agent.png)

Key integration points:

- **Skill Chaining** — Buddy™ chains multiple skills in sequence. An audit triggers keyword research, which feeds the campaign builder, which produces ad copy for the ad copy generator.
- **Persistent Memory** — Insights from audits persist across sessions. Buddy™ remembers your account structure, past recommendations, and performance trends.
- **Tool Execution** — Skills connect to the Google Ads API through the MCP server's `pull_google_ads_data` tool, enabling real-time data access and campaign modifications.
- **Multi-Model Routing** — Different skills route to different models. The Audit Engine uses Claude Opus for deep analysis; the Ad Copy Generator uses Claude Sonnet for creative speed.

---

## Workflow

A typical end-to-end Google Ads optimization workflow using multiple skills:

```mermaid
flowchart TD
    A[Client Onboarding] --> B[Audit Engine]
    B --> C{Issues Found?}
    C -->|Structure| D[Campaign Builder]
    C -->|Keywords| E[Keyword Research]
    C -->|Budget| F[Budget Allocator]
    C -->|Quality Score| G[Quality Score Analyzer]

    D --> H[Ad Copy Generator]
    E --> H
    F --> I[Bid Optimizer]
    G --> I

    H --> J[Landing Page Analyzer]
    I --> J

    J --> K[Negative Keyword Manager]
    K --> L[Audience Targeting]
    L --> M[Competitor Intelligence]

    M --> N[Performance Reporter]
    N --> O{Goals Met?}
    O -->|No| B
    O -->|Yes| P[Ongoing Monitoring]
    P --> N

    style A fill:#4285F4,color:#fff
    style B fill:#EA4335,color:#fff
    style N fill:#34A853,color:#fff
    style P fill:#FBBC04,color:#000
```

This workflow is fully automated in the Buddy™ Agent. Advertisers simply onboard, and the agent continuously cycles through audit → optimize → report → repeat.

> **Ready to try it?** See [Getting Started](Getting-Started) for installation instructions, or visit [googleadsagent.ai™](https://googleadsagent.ai) to experience the full Buddy™ Agent platform.
