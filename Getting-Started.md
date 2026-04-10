# Getting Started with Agent Skills™

This guide walks you through installing Agent Skills™, configuring your preferred AI agent platform, and running your first skill — all in under five minutes.

> **New to Agent Skills™?** Start with the [Home](Home) page for an overview of what Agent Skills™ is and why it matters.

---

## Prerequisites

Before installing Agent Skills™, ensure you have the following:

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Node.js** | 18+ | Required for npx-based installation |
| **Git** | 2.30+ | Required for manual installation |
| **AI Agent Platform** | Latest | One of: Claude Code, Cursor, OpenAI Codex, or Gemini CLI |

You also need an active internet connection for initial skill downloads and updates.

---

## Installation

Choose the installation method that matches your platform.

### Cursor

The fastest path for Cursor users. Run this command in the Cursor command palette or terminal:

```bash
/add-plugin agent-skills
```

Skills are automatically placed in `~/.cursor/skills/` and discovered by the agent on your next session.

### Claude Code

Install directly from the Claude Code plugin registry:

```bash
/plugin install agent-skills
```

Claude Code will download all 73+ skills and make them available for agent discovery. You can verify with:

```bash
/plugin list
```

### OpenAI Codex

Install via the Codex plugin manager:

```bash
codex plugins install itallstartedwithaidea/agent-skills
```

### Gemini CLI

Install as a Gemini extension:

```bash
gemini extensions install agent-skills
```

### npm (Universal)

The universal installer works with any platform that supports the skills protocol:

```bash
npx skills add itallstartedwithaidea/agent-skills
```

This fetches the latest release from npm, installs all skill files, and registers them with your active agent platform.

### Manual Installation

For maximum control, clone the repository directly:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills
```

Then copy skills to your platform's skill directory:

```bash
# Cursor
cp -r skills/ ~/.cursor/skills/agent-skills/

# Claude Code
cp -r skills/ ~/.claude/skills/agent-skills/

# Custom location
export AGENT_SKILLS_PATH=/path/to/your/skills
cp -r skills/ $AGENT_SKILLS_PATH/agent-skills/
```

---

## Quick Start

### Step 1: Install Agent Skills™

Use any installation method above. We recommend the platform-specific command for the smoothest experience.

### Step 2: Ask Your Agent to Use a Skill

Once installed, skills are activated automatically when your agent encounters a matching task. Simply ask your agent a question that falls within a skill's domain:

```
"Audit my Google Ads account and identify wasted spend."
```

The agent will:
1. Scan installed skills for a match
2. Load the **Google Ads Audit Engine** skill
3. Follow the skill's structured instructions
4. Execute the audit using available tools

### Step 3: Watch It Work

The agent uses the skill's instructions to guide its behavior — structuring its analysis, calling the right tools, and producing expert-quality output. No additional configuration needed.

---

## Skill Discovery

Agent Skills™ uses a deterministic discovery process to match user intent to the right skill:

```mermaid
flowchart LR
    A[User Message] --> B{Intent Analysis}
    B --> C[Scan SKILL.md Files]
    C --> D{Match Triggers?}
    D -->|Yes| E[Load Skill Instructions]
    D -->|No| F[Default Agent Behavior]
    E --> G[Execute with Tools]
    G --> H[Structured Output]

    style A fill:#4285F4,color:#fff
    style E fill:#34A853,color:#fff
    style H fill:#FBBC04,color:#000
```

Each `SKILL.md` file contains:
- **Trigger phrases** — natural language patterns that activate the skill
- **Instructions** — step-by-step guidance for the agent
- **Tool requirements** — which MCP tools or APIs the skill needs
- **Platform compatibility** — which agent platforms support the skill

The agent reads the `SKILL.md` at activation time and follows its instructions throughout the task.

---

## Verifying Installation

### Check Installed Skills

Ask your agent directly:

```
"List all installed Agent Skills."
```

Or verify manually by listing the skills directory:

```bash
# Cursor
ls ~/.cursor/skills/agent-skills/skills/

# Claude Code
ls ~/.claude/skills/agent-skills/skills/
```

You should see directories for each category:

```
google-ads/
software-development/
web-frontend/
ai-agent-engineering/
infrastructure-devops/
scientific-research/
claude-mythos/
productivity-low-code/
security/
media-creative/
```

### Test a Skill

Run a quick test to confirm skills are working:

```
"Using Agent Skills, explain the structure of a Google Ads campaign."
```

If the agent responds with structured, expert-level guidance referencing the Google Ads skill, your installation is working correctly.

---

## Troubleshooting

### Skills Not Found

**Symptom:** Agent doesn't seem to use any skills.

**Solutions:**
1. Verify the skills directory exists and contains `SKILL.md` files
2. Restart your agent platform to trigger a fresh skill scan
3. Check that your platform version supports the skills protocol

### Permission Errors

**Symptom:** `EACCES: permission denied` during installation.

**Solutions:**
```bash
# Fix permissions on the skills directory
chmod -R 755 ~/.cursor/skills/

# Or install with elevated permissions
sudo npx skills add itallstartedwithaidea/agent-skills
```

### Outdated Skills

**Symptom:** Skills reference APIs or techniques that are outdated.

**Solutions:**
```bash
# Update via npx
npx skills update itallstartedwithaidea/agent-skills

# Or pull the latest from Git
cd agent-skills && git pull origin main
```

### Platform-Specific Issues

| Platform | Common Issue | Fix |
|----------|-------------|-----|
| Cursor | Skills not in plugin list | Run `/add-plugin agent-skills` again |
| Claude Code | Plugin conflict | Run `/plugin uninstall agent-skills` then reinstall |
| Codex | Extension timeout | Check internet connection, retry |
| Gemini CLI | Version mismatch | Update Gemini CLI to latest: `gemini update` |

---

## Next Steps

You're all set. Here's where to go from here:

- **[Skills Catalog](Skills-Catalog)** — Browse the complete library of 73+ skills across 10 categories.
- **[Google Ads Skills](Google-Ads-Skills)** — Deep dive into the 12 flagship Google Ads skills.
- **[Architecture](Architecture)** — Understand how Agent Skills™ works under the hood.
- **[Contributing](Contributing)** — Add your own skills and help grow the library.
- **[FAQ](FAQ)** — Common questions answered.
