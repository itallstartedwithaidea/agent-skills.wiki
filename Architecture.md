# Architecture — How Agent Skills™ Works

This page provides a comprehensive technical overview of the Agent Skills™ architecture — from the skill file format to the Buddy™ Agent orchestrator, multi-model routing, agent lifecycle, and the Cloudflare infrastructure that powers [googleadsagent.ai™](https://googleadsagent.ai) in production.

---

## System Overview

Agent Skills™ is built on a layered architecture that separates **skill content** (the SKILL.md files) from **skill execution** (the agent platform) and **skill orchestration** (the Buddy™ Agent).

![Agent Skills™ Architecture](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

```mermaid
graph TB
    subgraph "Layer 1: Skill Content"
        A[SKILL.md Files<br>73+ Skills] --> B[Skill Registry]
        B --> C[Category Index]
        C --> D[Platform Metadata]
    end

    subgraph "Layer 2: Agent Platforms"
        E[Claude Code] --> I[Skill Loader]
        F[Cursor] --> I
        G[Codex] --> I
        H[Gemini CLI] --> I
        I --> J[Intent Matcher]
        J --> K[Instruction Executor]
    end

    subgraph "Layer 3: Buddy™ Agent Orchestrator"
        L[Multi-Model Router] --> M[Task Planner]
        M --> N[Skill Chain Builder]
        N --> O[Tool Executor]
        O --> P[Memory Manager]
        P --> Q[Output Synthesizer]
    end

    subgraph "Layer 4: Infrastructure"
        R[Cloudflare Workers] --> S[Durable Objects]
        S --> T[KV Store]
        T --> U[R2 Storage]
        U --> V[D1 Database]
    end

    D --> I
    K --> L
    Q --> R

    style A fill:#4285F4,color:#fff
    style L fill:#EA4335,color:#fff
    style R fill:#34A853,color:#fff
```

---

## Buddy™ Agent

The **Buddy™ Agent** is the intelligent orchestrator at the heart of [googleadsagent.ai™](https://googleadsagent.ai). It sits between the user and the skill library, translating natural language intent into structured skill execution.

### Core Responsibilities

| Function | Description |
|----------|-------------|
| **Intent Analysis** | Parses user messages to identify which skill(s) are needed |
| **Skill Discovery** | Scans the skill registry and matches triggers to user intent |
| **Skill Chaining** | Orchestrates multi-skill workflows (e.g., audit → keyword research → campaign build) |
| **Model Selection** | Routes each skill to the optimal model based on task complexity |
| **Memory Management** | Persists insights, account context, and user preferences across sessions |
| **Output Synthesis** | Combines results from multiple skills into coherent, actionable recommendations |

### Buddy™ Agent State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Analyzing: User Message
    Analyzing --> SkillMatching: Intent Identified
    Analyzing --> Conversing: No Skill Match
    SkillMatching --> Planning: Skills Selected
    Planning --> Executing: Plan Approved
    Executing --> Synthesizing: All Steps Complete
    Executing --> ErrorHandling: Step Failed
    ErrorHandling --> Executing: Retry
    ErrorHandling --> Reporting: Max Retries
    Synthesizing --> Responding: Output Ready
    Responding --> Idle: Response Sent
    Conversing --> Idle: Response Sent
    Reporting --> Idle: Error Reported
```

---

## Multi-Model Routing

Buddy™ Agent uses **multi-model routing** to assign each skill execution to the optimal AI model. Different skills have different requirements — deep analysis tasks need high-intelligence models, while creative generation tasks benefit from faster, more fluent models.

![Multi-Model Routing](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

### Routing Strategy

| Skill Type | Primary Model | Fallback Model | Rationale |
|------------|--------------|-----------------|-----------|
| Audit & Analysis | Claude Opus | Gemini Pro | Deep reasoning, long context |
| Campaign Building | Claude Sonnet | GPT-4o | Structured output, speed |
| Ad Copy Generation | Claude Sonnet | GPT-4o | Creative fluency |
| Data Processing | Gemini Pro | Claude Sonnet | Large context window |
| Quick Answers | Claude Haiku | Gemini Flash | Speed, low cost |

### Routing Decision Flow

```mermaid
flowchart TD
    A[Skill Execution Request] --> B{Task Complexity}
    B -->|High| C{Reasoning Depth}
    B -->|Medium| D{Output Type}
    B -->|Low| E[Claude Haiku / Gemini Flash]

    C -->|Deep Analysis| F[Claude Opus]
    C -->|Moderate| G[Claude Sonnet]

    D -->|Structured Data| H[Gemini Pro]
    D -->|Creative Text| I[Claude Sonnet]
    D -->|Code| J[GPT-4o]

    F --> K[Execute with Retry]
    G --> K
    H --> K
    I --> K
    J --> K
    E --> K

    K --> L{Success?}
    L -->|Yes| M[Return Result]
    L -->|No| N[Fallback Model]
    N --> K

    style A fill:#4285F4,color:#fff
    style F fill:#9C27B0,color:#fff
    style M fill:#34A853,color:#fff
```

---

## Agent Lifecycle

Every Agent Skills™ interaction follows an 8-step lifecycle from user message to final output.

![Agent Lifecycle](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/agent-lifecycle.png)

### The 8 Steps

**Step 1: Message Receipt**
The user sends a natural language message. Buddy™ receives it via WebSocket (real-time) or SSE (streaming).

**Step 2: Intent Analysis**
The agent analyzes the message to extract intent, entities, and context. This includes identifying references to Google Ads accounts, campaigns, date ranges, and goals.

**Step 3: Skill Discovery**
The intent is matched against the skill registry's trigger phrases and descriptions. Multiple skills may match — the agent selects the best match or plans a multi-skill chain.

**Step 4: Plan Construction**
For complex tasks, the agent constructs an execution plan — an ordered sequence of skill activations with data dependencies between them. The plan is optimized for parallelism where possible.

**Step 5: Model Routing**
Each step in the plan is assigned to the optimal model using the multi-model routing strategy. Models are selected based on task complexity, output type, and cost constraints.

**Step 6: Skill Execution**
The agent loads each SKILL.md, follows its instructions, calls required tools (Google Ads API, web scanner, search), and produces intermediate results.

**Step 7: Memory Update**
Insights, account context, and user preferences extracted during execution are persisted to the memory store. Entity extraction identifies campaigns, keywords, and metrics for structured storage.

**Step 8: Response Synthesis**
Results from all skill executions are synthesized into a coherent response — with executive summary, detailed findings, actionable recommendations, and confidence levels.

---

## Skill Format Specification

Every Agent Skill™ is defined in a single `SKILL.md` file. This format is designed to be human-readable, version-controllable, and parseable by any AI agent platform.

### Required Structure

```markdown
# Skill Name

One-line description of what the skill does.

## When to Use

Trigger conditions — natural language patterns that activate this skill.
- "audit my Google Ads account"
- "analyze campaign performance"
- "find wasted spend"

## Instructions

Step-by-step instructions the agent follows when this skill is activated.

1. Step one — what to do first
2. Step two — what to do next
3. Step three — how to structure the output

## Tools Required

- `pull_google_ads_data` — access Google Ads API
- `scan_webpage` — analyze landing pages
- `search_web` — competitive research

## Platforms

- Claude Code
- Cursor
- OpenAI Codex
- Gemini CLI
```

### Optional Sections

| Section | Purpose |
|---------|---------|
| `## Examples` | Concrete input/output examples |
| `## Constraints` | Guardrails and limitations |
| `## Related Skills` | Cross-references to complementary skills |
| `## Language` | Translation metadata |
| `## Version` | Skill version for update tracking |

---

## Tool Calling Pipeline

When a skill requires external data (e.g., Google Ads account data), the agent executes tools through a structured pipeline:

```mermaid
sequenceDiagram
    participant U as User
    participant B as Buddy™ Agent
    participant S as SKILL.md
    participant M as MCP Server
    participant G as Google Ads API
    participant W as Web Scanner

    U->>B: "Audit my Google Ads account"
    B->>S: Load Audit Engine SKILL.md
    S-->>B: Instructions + Required Tools
    B->>M: pull_google_ads_data(account_id, metrics)
    M->>G: API Request
    G-->>M: Campaign Data
    M-->>B: Structured Response
    B->>M: pull_google_ads_data(keywords, quality_scores)
    M->>G: API Request
    G-->>M: Keyword Data
    M-->>B: Structured Response
    B->>W: scan_webpage(landing_page_urls)
    W-->>B: Page Analysis
    B->>B: Execute Audit Engine Instructions
    B->>U: Comprehensive Audit Report
```

### MCP Tool Definitions

The MCP server exposes three primary tools:

| Tool | Purpose | Parameters |
|------|---------|------------|
| `pull_google_ads_data` | Query Google Ads API | `account_id`, `entity_type`, `metrics`, `date_range` |
| `scan_webpage` | Analyze web pages | `url`, `analysis_type` |
| `search_web` | Web search | `query`, `num_results` |

> For complete API documentation, see [API Reference](API-Reference).

---

## Memory & Persistence

Buddy™ Agent maintains persistent memory across sessions using a three-tier memory architecture:

### Short-Term Memory (Conversation Context)
- Current session messages and tool results
- Active skill execution state
- Stored in Durable Objects for real-time access

### Long-Term Memory (Entity Store)
- Google Ads account structures (campaigns, ad groups, keywords)
- Historical performance metrics and trends
- User preferences and communication style
- Stored in D1 (SQLite) with vector embeddings in Vectorize

### Episodic Memory (Session History)
- Past conversation summaries
- Previous recommendations and their outcomes
- Stored in KV with R2 for large artifacts

### Entity Extraction Pipeline

```mermaid
flowchart LR
    A[Agent Response] --> B[Entity Extractor]
    B --> C{Entity Type}
    C -->|Campaign| D[campaigns table]
    C -->|Keyword| E[keywords table]
    C -->|Metric| F[metrics table]
    C -->|Recommendation| G[recommendations table]
    C -->|User Preference| H[preferences KV]

    style A fill:#4285F4,color:#fff
    style B fill:#EA4335,color:#fff
```

---

## Cloudflare Infrastructure

In production at [googleadsagent.ai™](https://googleadsagent.ai), Agent Skills™ runs on Cloudflare's global edge network:

| Service | Purpose | Details |
|---------|---------|---------|
| **Workers** | Application runtime | Handles HTTP/WebSocket requests, orchestrates Buddy™ Agent |
| **Durable Objects** | Stateful sessions | One DO per conversation, manages real-time state and WebSocket connections |
| **KV** | Fast key-value storage | User preferences, session metadata, skill cache |
| **R2** | Object storage | Conversation logs, audit reports, large artifacts |
| **D1** | SQLite database | Entity store, performance history, recommendation tracking |
| **Vectorize** | Vector database | Semantic search over conversation history and account context |
| **AI Gateway** | Model routing | Unified API for Claude, GPT-4o, and Gemini with logging and rate limiting |

### Request Flow

```mermaid
flowchart LR
    A[Client] --> B[Cloudflare CDN]
    B --> C[Workers]
    C --> D[Durable Object<br>Session]
    D --> E[AI Gateway]
    E --> F[Claude API]
    E --> G[OpenAI API]
    E --> H[Gemini API]
    D --> I[KV]
    D --> J[D1]
    D --> K[R2]

    style A fill:#4285F4,color:#fff
    style C fill:#F48120,color:#fff
    style D fill:#F48120,color:#fff
    style E fill:#F48120,color:#fff
```

> For API endpoint details, see [API Reference](API-Reference). For the skill file format, see [Skill Format Specification](#skill-format-specification) above.
