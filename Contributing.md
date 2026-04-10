# Contributing to Agent Skills™

Thank you for your interest in contributing to Agent Skills™! Whether you're adding a new skill, translating existing skills, improving documentation, or reporting bugs — every contribution makes the library better for the entire community.

Agent Skills™ is maintained by the [googleadsagent.ai™](https://googleadsagent.ai) team and the open-source community.

---

## How to Add a New Skill

Adding a new skill is the most impactful contribution you can make. Each skill empowers thousands of AI agents to perform new tasks with expert-level quality.

### Step 1: Choose a Category

Pick the category that best fits your skill. See the [Skills Catalog](Skills-Catalog) for the 10 categories:

| Category | Directory |
|----------|-----------|
| Google Ads | `skills/google-ads/` |
| Software Development | `skills/software-development/` |
| Web & Frontend | `skills/web-frontend/` |
| AI Agent Engineering | `skills/ai-agent-engineering/` |
| Infrastructure & DevOps | `skills/infrastructure-devops/` |
| Scientific & Research | `skills/scientific-research/` |
| Claude Mythos | `skills/claude-mythos/` |
| Productivity & Low-Code | `skills/productivity-low-code/` |
| Security | `skills/security/` |
| Media & Creative | `skills/media-creative/` |

> **New category?** If your skill doesn't fit any existing category, propose a new one in your PR description.

### Step 2: Create the Skill Directory

```bash
mkdir -p skills/{category}/{skill-name}
touch skills/{category}/{skill-name}/SKILL.md
```

### Step 3: Write the SKILL.md

Follow the format specification below. Use the template as a starting point.

### Step 4: Test the Skill

Install your skill locally and test it on at least one platform:

```bash
# Copy to Cursor
cp -r skills/{category}/{skill-name} ~/.cursor/skills/agent-skills/skills/{category}/

# Test by asking the agent
"Use the {skill-name} skill to {task description}"
```

### Step 5: Submit a PR

Fork the repo, create a branch, commit your skill, and open a pull request.

---

## SKILL.md Format

Every skill must follow this format. Required sections are marked with **(required)**.

### Template

```markdown
# Skill Name (required)

One-line description of what this skill does. (required)

## When to Use (required)

Trigger conditions that activate this skill. List natural language
patterns, keywords, and scenarios.

- "trigger phrase one"
- "trigger phrase two"
- "trigger phrase three"
- When the user asks about [topic]
- When the task involves [domain]

## Instructions (required)

Step-by-step instructions the agent must follow when this skill
is activated. Be specific, structured, and actionable.

1. **Step One Title** — Detailed description of what to do first.
   Include substeps if needed:
   - Substep a
   - Substep b

2. **Step Two Title** — What to do next. Reference specific tools
   if applicable.

3. **Step Three Title** — How to structure and deliver the output.

## Output Format (recommended)

Describe the expected output structure:
- Executive summary
- Detailed findings
- Recommendations with priority

## Tools Required (required if applicable)

- `tool_name` — Description of what this tool does
- `another_tool` — Description

## Constraints (recommended)

- Guardrail 1: What the agent should NOT do
- Guardrail 2: Accuracy requirements
- Guardrail 3: Scope limitations

## Examples (recommended)

### Example 1: [Scenario Name]

**User:** "Example user message"

**Agent:** Summary of expected agent behavior and output

## Related Skills (optional)

- [Related Skill Name](../related-skill/SKILL.md)

## Platforms (required)

- Claude Code
- Cursor
- OpenAI Codex
- Gemini CLI

## Version

1.0.0

## Language

en
```

### Format Guidelines

| Rule | Details |
|------|---------|
| **File name** | Always `SKILL.md` — no exceptions |
| **Heading level** | H1 for skill name only; H2 for sections; H3 for subsections |
| **Trigger phrases** | Include 3-5 natural language patterns minimum |
| **Instructions** | Numbered steps with bold titles; 3-10 steps recommended |
| **Tone** | Professional, authoritative, instructional |
| **Length** | 200-800 lines recommended; longer is fine if necessary |

---

## Translation Guide

Agent Skills™ supports 7 languages. Translations help the library reach developers worldwide.

### Supported Languages

| Language | Code | Directory Suffix |
|----------|------|-----------------|
| English | `en` | (default — no suffix) |
| French | `fr` | `-fr` |
| Spanish | `es` | `-es` |
| Chinese | `zh` | `-zh` |
| Dutch | `nl` | `-nl` |
| Russian | `ru` | `-ru` |
| Korean | `ko` | `-ko` |

### Translating a Skill

1. Copy the English `SKILL.md` to a new file with the language suffix:

```bash
cp skills/google-ads/audit-engine/SKILL.md skills/google-ads/audit-engine/SKILL-fr.md
```

2. Translate all content while preserving:
   - The markdown structure and heading levels
   - Tool names (keep in English — they are code identifiers)
   - Platform names (keep in English)
   - Code blocks and examples (keep in English unless language-specific)

3. Update the `## Language` section to the target language code.

### Translating Wiki Pages

Wiki pages follow the GitHub wiki naming convention:

| English Page | French Translation |
|-------------|-------------------|
| `Home.md` | `Home-fr.md` |
| `Getting-Started.md` | `Getting-Started-fr.md` |
| `Skills-Catalog.md` | `Skills-Catalog-fr.md` |

Translate the content but preserve:
- Internal wiki links (update to point to translated pages where they exist)
- Image URLs (images are language-neutral)
- Mermaid diagram labels (translate these)
- Code blocks (keep in English)

---

## PR Process

All contributions follow this workflow:

```mermaid
flowchart TD
    A[Fork Repository] --> B[Create Feature Branch]
    B --> C[Write / Edit Skill]
    C --> D[Test Locally]
    D --> E{Tests Pass?}
    E -->|No| C
    E -->|Yes| F[Commit & Push]
    F --> G[Open Pull Request]
    G --> H[Automated Checks]
    H --> I{CI Pass?}
    I -->|No| C
    I -->|Yes| J[Maintainer Review]
    J --> K{Approved?}
    K -->|Changes Requested| C
    K -->|Approved| L[Merge to Main]
    L --> M[Auto-Deploy to Registry]

    style A fill:#4285F4,color:#fff
    style L fill:#34A853,color:#fff
    style M fill:#FBBC04,color:#000
```

### PR Requirements

- [ ] Skill follows the [SKILL.md Format](#skillmd-format)
- [ ] Tested on at least one platform (specify which in PR)
- [ ] No sensitive data or API keys in the skill
- [ ] Trigger phrases are specific enough to avoid false positives
- [ ] Instructions are clear, numbered, and actionable
- [ ] PR description explains the skill's purpose and use cases

### Automated Checks

The CI pipeline validates:
1. **Format compliance** — SKILL.md structure and required sections
2. **Link validation** — All internal links resolve
3. **Duplicate detection** — No duplicate trigger phrases across skills
4. **Spelling** — Automated spell check on prose content

### Review Timeline

| Priority | Response Time |
|----------|--------------|
| Bug fix | 24 hours |
| New skill | 48 hours |
| Translation | 72 hours |
| Documentation | 72 hours |

---

## Code of Conduct

Agent Skills™ follows the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

### Our Standards

- **Be respectful** — Treat everyone with dignity, regardless of experience level.
- **Be constructive** — Provide actionable feedback in code reviews.
- **Be inclusive** — Welcome contributors from all backgrounds and skill levels.
- **Be patient** — Remember that everyone is volunteering their time.

### Enforcement

Violations of the code of conduct should be reported to [conduct@googleadsagent.ai](mailto:conduct@googleadsagent.ai). All reports are reviewed within 48 hours.

---

## Recognition

Every contributor is recognized for their work:

### Contributors File

All contributors are listed in the repository's `CONTRIBUTORS.md` file with their GitHub handle, contribution type, and date.

### Changelog Credit

New skills and significant contributions are credited in the [Changelog](Changelog) with each release.

### Hall of Fame

Top contributors are featured on the [Credits](Credits) page and the googleadsagent.ai™ website.

### Contribution Types

| Type | Badge | Description |
|------|-------|-------------|
| New Skill | Skill Author | Created a new skill |
| Translation | Translator | Translated skills or wiki pages |
| Bug Fix | Bug Fixer | Fixed a bug in an existing skill |
| Documentation | Doc Writer | Improved documentation or wiki |
| Review | Reviewer | Reviewed pull requests |

> **Ready to contribute?** Fork the [repository](https://github.com/itallstartedwithaidea/agent-skills) and start building!
