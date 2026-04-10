# Claude Mythos — Advanced Agent Techniques

**Claude Mythos** is a collection of 10 advanced cognitive techniques developed by the [googleadsagent.ai™](https://googleadsagent.ai) engineering team. These are not standard prompting patterns — they represent original research into how AI agents can reason more effectively, catch their own errors, transfer knowledge across domains, and maintain awareness of their own limitations.

Each technique is implemented as a standalone Agent Skill™ that can be used independently or composed with others to create agents with significantly enhanced reasoning capabilities.

---

## The 10 Techniques

### Cognitive Scaffolding

**Philosophy:** Human experts don't solve complex problems purely in their heads — they use whiteboards, diagrams, outlines, and structured notes to extend their working memory. Cognitive Scaffolding gives AI agents the same capability by providing external thinking structures that persist across reasoning steps.

**How it works:** The agent constructs explicit scaffolds — outlines, decision matrices, state trackers, and intermediate result caches — before attempting to solve the core problem. These scaffolds are maintained and updated throughout the reasoning process, preventing the loss of intermediate insights that typically occurs in long-context conversations.

**Key insight:** Agents that build external scaffolds before reasoning produce measurably better outputs on complex tasks. The scaffold acts as a "cognitive exoskeleton" that compensates for context window limitations and attention drift.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/cognitive-scaffolding/SKILL.md)

---

### Temporal Reasoning

**Philosophy:** Most AI agents reason in a flat, atemporal space — treating all information as equally present regardless of when it was generated or when it will be relevant. Temporal Reasoning introduces structured time-awareness, enabling agents to reason about sequences, durations, deadlines, and temporal dependencies.

**How it works:** The agent maintains an explicit timeline, tags information with temporal metadata, and uses temporal logic operators (before, after, during, overlaps) to reason about causal sequences. For planning tasks, it constructs forward and backward temporal chains to identify critical paths and scheduling conflicts.

**Key insight:** Temporal awareness dramatically improves agent performance on planning, scheduling, and forecasting tasks. Without it, agents commonly produce plans with impossible timelines or miss critical dependencies.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/temporal-reasoning/SKILL.md)

---

### Adversarial Self-Critique

**Philosophy:** The most dangerous errors are the ones you're confident about. Adversarial Self-Critique implements an internal red team — a structured process where the agent systematically attacks its own reasoning before presenting it to the user.

**How it works:** After generating an initial response, the agent switches to an adversarial persona and attempts to find errors, biases, logical fallacies, unstated assumptions, and edge cases in its own output. The critique is structured around five attack vectors: factual accuracy, logical consistency, completeness, bias detection, and edge case analysis. Only outputs that survive the adversarial review are presented.

**Key insight:** Self-critique catches 40-60% of errors that would otherwise reach the user. The key is making the adversarial step explicit and structured rather than relying on vague "let me double check" patterns.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/adversarial-self-critique/SKILL.md)

---

### Metacognitive Monitoring

**Philosophy:** Knowing what you don't know is as important as knowing what you do. Metacognitive Monitoring gives agents the ability to assess their own confidence levels, identify knowledge gaps, and flag areas where they're likely to be unreliable.

**How it works:** The agent maintains a running "confidence map" across its reasoning — explicitly tagging each claim, recommendation, or inference with a confidence level and the basis for that confidence. High-confidence claims backed by direct knowledge are distinguished from medium-confidence inferences and low-confidence extrapolations. The agent proactively surfaces its uncertainty rather than burying it.

**Key insight:** Agents with metacognitive monitoring are significantly more trustworthy because they tell you when they're guessing. This is especially critical in high-stakes domains like advertising budget decisions.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/metacognitive-monitoring/SKILL.md)

---

### Analogical Transfer

**Philosophy:** Human expertise is largely built on analogies — recognizing that a new problem shares deep structural similarity with a solved problem in a different domain. Analogical Transfer formalizes this process for AI agents.

**How it works:** When encountering a novel problem, the agent explicitly searches for structural analogs in other domains. It maps the relationships between entities in the source domain to the target domain, identifies where the analogy holds and where it breaks down, and uses the mapping to generate candidate solutions. The process follows Gentner's structure-mapping theory.

**Key insight:** Cross-domain transfer produces the most creative and unexpected solutions. An agent that can map supply chain optimization patterns to Google Ads budget allocation, or epidemiological modeling to viral marketing, generates insights that domain-specific reasoning alone would miss.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/analogical-transfer/SKILL.md)

---

### Causal Reasoning

**Philosophy:** Correlation is the default mode of AI reasoning. Causal Reasoning pushes agents to distinguish correlation from causation — building explicit causal models that support intervention analysis and counterfactual reasoning.

**How it works:** The agent constructs directed acyclic graphs (DAGs) representing causal relationships between variables. It uses Pearl's do-calculus to reason about interventions ("What happens if we change X?") and counterfactuals ("Would Y have happened if we hadn't done X?"). The agent explicitly identifies confounders, mediators, and colliders in its causal models.

**Key insight:** In Google Ads, causal reasoning prevents the agent from making the classic mistake of attributing conversions to the last click when the actual causal driver was an earlier touchpoint. Proper causal models lead to better budget allocation and bid optimization.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/causal-reasoning/SKILL.md)

---

### Socratic Decomposition

**Philosophy:** Complex questions are rarely answered well in a single step. Socratic Decomposition implements the ancient philosophical method — breaking a complex question into a sequence of simpler, answerable sub-questions whose answers compose into a complete solution.

**How it works:** Given a complex question, the agent generates a tree of sub-questions. Each sub-question is designed to be answerable with high confidence. The agent answers sub-questions bottom-up, composing answers at each level until it reaches the root. Critically, the agent identifies when a sub-question reveals that the original framing was wrong and reformulates the root question.

**Key insight:** Decomposition quality is the single biggest predictor of answer quality on complex tasks. An agent that asks the right sub-questions will almost always arrive at a better answer than one that attempts to answer the root question directly.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/socratic-decomposition/SKILL.md)

---

### Perspective Synthesis

**Philosophy:** Every problem looks different depending on who's looking at it. Perspective Synthesis forces the agent to evaluate a problem from multiple stakeholder perspectives simultaneously — not sequentially — and then synthesize a solution that accounts for all viewpoints.

**How it works:** The agent identifies all relevant stakeholders and their objectives, constraints, and priorities. It then "inhabits" each perspective, generating analyses from each viewpoint in parallel. Finally, it synthesizes across perspectives, identifying areas of alignment, unavoidable trade-offs, and creative solutions that satisfy multiple perspectives simultaneously.

**Key insight:** In advertising, the advertiser wants ROAS, the consumer wants relevance, the platform wants engagement, and the brand team wants consistency. Perspective Synthesis produces strategies that balance all four rather than over-optimizing for one at the expense of others.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/perspective-synthesis/SKILL.md)

---

### Failure Mode Analysis

**Philosophy:** Optimism bias is the default in AI-generated plans — agents tend to describe the happy path and ignore what can go wrong. Failure Mode Analysis implements systematic pre-mortem thinking, identifying potential failure modes before they occur.

**How it works:** The agent applies a structured FMEA (Failure Mode and Effects Analysis) process to any plan, recommendation, or system design. For each component, it identifies potential failure modes, rates their severity and likelihood, assesses detection difficulty, and proposes mitigation strategies. The output is a prioritized risk register with concrete preventive actions.

**Key insight:** In Google Ads, this prevents the agent from recommending aggressive bid strategies without considering what happens if conversion tracking breaks, competition spikes, or seasonal patterns shift. Every recommendation includes its failure modes.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/failure-mode-analysis/SKILL.md)

---

### Emergent Abstraction

**Philosophy:** The highest form of intelligence is the ability to see the pattern behind the patterns — to discover higher-order abstractions that unify seemingly disparate observations. Emergent Abstraction trains agents to look for these meta-patterns.

**How it works:** Given a set of concrete examples, observations, or data points, the agent applies a layered abstraction process. Layer 1 identifies surface patterns. Layer 2 identifies structural patterns (similar relationships between entities). Layer 3 identifies functional patterns (similar purposes or effects). Layer 4 identifies generative patterns (rules that could produce the observed patterns). The agent works upward until it discovers the most parsimonious abstraction that explains the data.

**Key insight:** Emergent Abstraction is how the agent discovers that a Google Ads optimization pattern is actually an instance of a general resource allocation principle — and then applies that principle to entirely new campaign types it hasn't seen before.

[View SKILL.md →](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/claude-mythos/emergent-abstraction/SKILL.md)

---

## The Cognitive Architecture

The 10 Claude Mythos techniques are designed to work together as an integrated cognitive architecture. Each technique addresses a specific cognitive capability, and together they form a complete reasoning system:

```mermaid
graph TB
    subgraph "Input Processing"
        A[Socratic Decomposition] --> B[Problem Sub-Questions]
    end

    subgraph "Knowledge & Memory"
        C[Cognitive Scaffolding] --> D[External Working Memory]
        E[Temporal Reasoning] --> F[Timeline & Sequences]
    end

    subgraph "Reasoning Engine"
        B --> G[Causal Reasoning]
        B --> H[Analogical Transfer]
        D --> G
        D --> H
        F --> G
        G --> I[Candidate Solutions]
        H --> I
    end

    subgraph "Multi-Perspective Analysis"
        I --> J[Perspective Synthesis]
        J --> K[Balanced Solution]
    end

    subgraph "Quality Assurance"
        K --> L[Adversarial Self-Critique]
        L --> M{Passed?}
        M -->|No| G
        M -->|Yes| N[Metacognitive Monitoring]
        N --> O[Confidence-Tagged Output]
    end

    subgraph "Risk Management"
        O --> P[Failure Mode Analysis]
        P --> Q[Risk-Aware Recommendation]
    end

    subgraph "Learning"
        Q --> R[Emergent Abstraction]
        R --> S[Abstract Patterns]
        S -.-> C
        S -.-> H
    end

    style A fill:#4285F4,color:#fff
    style G fill:#EA4335,color:#fff
    style J fill:#FBBC04,color:#000
    style L fill:#34A853,color:#fff
    style R fill:#9C27B0,color:#fff
```

**Processing flow:**
1. **Decomposition** breaks the problem into manageable pieces
2. **Scaffolding** and **Temporal Reasoning** provide structural support
3. **Causal Reasoning** and **Analogical Transfer** generate candidate solutions
4. **Perspective Synthesis** balances stakeholder viewpoints
5. **Adversarial Self-Critique** filters out errors
6. **Metacognitive Monitoring** tags confidence levels
7. **Failure Mode Analysis** identifies risks
8. **Emergent Abstraction** extracts reusable patterns for future problems

---

## Why These Matter for Google Ads

The Claude Mythos techniques were developed specifically in the context of Google Ads management, where the stakes are real (advertising budgets) and the complexity is high (thousands of interacting variables).

| Technique | Google Ads Application |
|-----------|----------------------|
| Cognitive Scaffolding | Maintaining account structure context across long audit sessions |
| Temporal Reasoning | Analyzing seasonal trends, scheduling campaign launches, forecasting performance |
| Adversarial Self-Critique | Catching bid recommendation errors before they waste budget |
| Metacognitive Monitoring | Flagging low-confidence recommendations that need human review |
| Analogical Transfer | Applying optimization patterns from one industry vertical to another |
| Causal Reasoning | Attribution modeling — understanding what actually drove conversions |
| Socratic Decomposition | Breaking "optimize my account" into specific, actionable sub-tasks |
| Perspective Synthesis | Balancing advertiser ROAS goals with brand safety and user experience |
| Failure Mode Analysis | Pre-mortem on aggressive bid strategies and budget changes |
| Emergent Abstraction | Discovering general optimization principles from account-specific patterns |

These techniques are what allow the Buddy™ Agent at [googleadsagent.ai™](https://googleadsagent.ai) to deliver enterprise-grade analysis with the nuance and judgment that advertisers expect from senior strategists.

> **Want to contribute a technique?** See the [Contributing Guide](Contributing) for how to submit new Claude Mythos skills.
