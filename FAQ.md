# Frequently Asked Questions

Find answers to the most common questions about Agent Skills™, the [googleadsagent.ai™](https://googleadsagent.ai) platform, skill installation, and contributing.

---

## General

### What is Agent Skills™?

Agent Skills™ is an open-source library of 73+ structured instruction files (called skills) that transform AI coding agents into domain experts. Each skill is a `SKILL.md` file containing trigger conditions, step-by-step instructions, tool requirements, and platform compatibility metadata. When an AI agent encounters a task matching a skill's triggers, it loads the skill and follows its instructions to produce expert-quality output.

### How is Agent Skills™ different from other prompt libraries?

Agent Skills™ is not a prompt library. Key differences:

- **Structured format** — Skills follow a strict `SKILL.md` specification with required sections, not ad-hoc prompts.
- **Agent-native** — Skills are designed for autonomous agents, not human copy-paste. Agents discover and activate them automatically.
- **Production-proven** — Every skill is tested in production at [googleadsagent.ai™](https://googleadsagent.ai), not just in demos.
- **Multi-platform** — Skills work across Claude Code, Cursor, Codex, and Gemini CLI with zero modification.
- **Categorized and curated** — 73+ skills organized into 10 categories with consistent quality standards.

### Is Agent Skills™ free?

Yes. Agent Skills™ is open source under the MIT License. You can use, modify, and distribute the skills freely. The [googleadsagent.ai™](https://googleadsagent.ai) platform (which uses these skills in production) has its own pricing tiers — see [API Reference — Rate Limits](API-Reference#rate-limits--quotas).

### Who maintains Agent Skills™?

Agent Skills™ is maintained by the [googleadsagent.ai™](https://googleadsagent.ai) engineering team and the open-source community. The project was created by [itallstartedwithaidea](https://github.com/itallstartedwithaidea).

### What is the relationship between Agent Skills™ and googleadsagent.ai™?

Agent Skills™ is the open-source skills library. [googleadsagent.ai™](https://googleadsagent.ai) is the commercial platform that uses these skills in production via the Buddy™ Agent. Think of Agent Skills™ as the engine and googleadsagent.ai™ as the car.

---

## Installation

### How do I install Agent Skills™ on Cursor?

Run this command in Cursor:

```bash
/add-plugin agent-skills
```

For detailed instructions, see [Getting Started](Getting-Started).

### How do I install Agent Skills™ on Claude Code?

Run this command in Claude Code:

```bash
/plugin install agent-skills
```

### How do I install Agent Skills™ on Codex?

```bash
codex plugins install itallstartedwithaidea/agent-skills
```

### How do I install Agent Skills™ on Gemini CLI?

```bash
gemini extensions install agent-skills
```

### Can I install Agent Skills™ manually?

Yes. Clone the repository and copy the skills to your platform's skill directory:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cp -r agent-skills/skills/ ~/.cursor/skills/agent-skills/
```

See [Getting Started — Manual Installation](Getting-Started#manual-installation) for platform-specific paths.

### How do I update Agent Skills™?

```bash
npx skills update itallstartedwithaidea/agent-skills
```

Or pull the latest from Git:

```bash
cd agent-skills && git pull origin main
```

### Skills aren't loading — what should I do?

1. Verify the skills directory exists and contains `SKILL.md` files.
2. Restart your agent platform to trigger a fresh skill scan.
3. Check that your platform version meets the minimum requirements (see [Getting Started — Prerequisites](Getting-Started#prerequisites)).
4. See the full [Troubleshooting Guide](Getting-Started#troubleshooting).

---

## Google Ads

### Do I need a Google Ads account to use Agent Skills™?

No. You can install and use Agent Skills™ without a Google Ads account. The Google Ads skills provide expert instructions that agents can follow for consulting, planning, and educational purposes. However, to execute live changes (pull data, modify bids, create campaigns), you need an active Google Ads account connected via OAuth.

### Can Agent Skills™ actually manage my Google Ads campaigns?

When used through the [googleadsagent.ai™](https://googleadsagent.ai) platform with the Buddy™ Agent, yes — the skills can read your account data, generate recommendations, and execute changes via the Google Ads API. When used standalone (e.g., in Cursor or Claude Code without the MCP server), the skills provide expert guidance but cannot directly access the API.

### Will Agent Skills™ change my campaigns without permission?

No. All modifications require explicit user confirmation. The Buddy™ Agent at googleadsagent.ai™ always presents recommendations and waits for approval before making changes. The skills themselves are instructional — they guide the agent's behavior but don't bypass safety controls.

### Which Google Ads campaign types are supported?

All major campaign types:
- Search
- Display
- Shopping
- Video (YouTube)
- Performance Max
- App
- Discovery / Demand Gen

---

## Skills

### How do I create my own skill?

Follow the step-by-step guide in [Contributing — How to Add a New Skill](Contributing#how-to-add-a-new-skill). In short: create a `SKILL.md` file following the [format specification](Contributing#skillmd-format), test it locally, and submit a PR.

### Can I use skills from other repositories?

Yes. Agent Skills™ uses a standard `SKILL.md` format. Any repository that follows this format is compatible. You can mix skills from multiple sources in your agent's skill directory.

### How many skills can I install?

There is no hard limit. The agent scans all installed skills at activation time. Performance impact is negligible — skill files are small markdown documents that load in milliseconds.

### Can I customize an existing skill?

Yes. Fork the skill, modify the `SKILL.md`, and place it in your local skills directory. Local copies take precedence over registry versions. We encourage you to submit improvements back as PRs.

### What makes a good skill?

A good skill is:
- **Specific** — Clearly scoped to a single domain or task
- **Structured** — Numbered instructions with clear steps
- **Actionable** — Agents can follow the instructions without ambiguity
- **Tested** — Verified on at least one platform with real tasks
- **Triggered well** — Trigger phrases are specific enough to avoid false positives

---

## Platforms

### Which AI agent platforms are supported?

Fully supported:
- **Claude Code** (Anthropic)
- **Cursor** (Anysphere)
- **OpenAI Codex** (OpenAI)
- **Gemini CLI** (Google)

Community-tested:
- Windsurf
- Aider
- Continue

### Can I use Agent Skills™ with ChatGPT, Claude.ai, or Gemini web?

Not directly — those are chat interfaces, not agent platforms. Agent Skills™ is designed for coding agents that can read files, execute tools, and follow structured instructions. You could manually paste skill instructions into a chat interface, but you lose the automated discovery and tool execution capabilities.

### Can I use Agent Skills™ with my own custom agent?

Yes. If your agent can read markdown files and follow structured instructions, it can use Agent Skills™. See [Architecture — Skill Format Specification](Architecture#skill-format-specification) for the format details.

---

## Languages

### What languages are Agent Skills™ available in?

Agent Skills™ supports 7 languages:

| Language | Code | Status |
|----------|------|--------|
| English | en | Complete — all 73+ skills |
| French | fr | Complete — all 73+ skills |
| Spanish | es | Complete — all 73+ skills |
| Chinese | zh | Complete — all 73+ skills |
| Dutch | nl | Complete — all 73+ skills |
| Russian | ru | Complete — all 73+ skills |
| Korean | ko | Complete — all 73+ skills |

### How do I add a new language?

See the [Translation Guide](Contributing#translation-guide) in the Contributing page. In short: copy the English `SKILL.md` files, translate the content, preserve the structure, and submit a PR.

### Are the wiki pages translated?

The wiki supports translations using GitHub's wiki page naming convention (e.g., `Home-fr.md` for French). See the language selector at the top of the [Home](Home) page. Community translations are welcome.

---

## Security

### Is Agent Skills™ safe to use?

Yes. Agent Skills™ consists of markdown instruction files — there is no executable code. The skills guide agent behavior through structured text instructions. They cannot:
- Access your file system directly
- Execute arbitrary code
- Transmit data to third parties
- Modify your system configuration

### What data does googleadsagent.ai™ collect?

When using the [googleadsagent.ai™](https://googleadsagent.ai) platform, the Buddy™ Agent processes Google Ads account data to provide recommendations. All data is:
- Encrypted in transit (TLS 1.3) and at rest (AES-256)
- Stored on Cloudflare's SOC 2 compliant infrastructure
- Never shared with third parties
- Deletable upon request (GDPR compliant)

### Can a malicious skill compromise my agent?

A skill can only provide instructions — it cannot force an agent to bypass its safety controls. However, we recommend only installing skills from trusted sources. All skills in the official Agent Skills™ repository are reviewed by maintainers before merge.

### How are secrets handled?

Agent Skills™ never stores or transmits secrets. OAuth tokens for the Google Ads API are managed by the agent platform's native authentication system. See [API Reference — Authentication](API-Reference#authentication).

---

## Contributing

### How do I contribute to Agent Skills™?

See the full [Contributing Guide](Contributing). The most impactful contributions are:
1. **New skills** — Add expertise in a new domain
2. **Translations** — Make skills accessible in more languages
3. **Bug fixes** — Improve existing skills based on real-world testing
4. **Documentation** — Improve the wiki and README

### How do I report a bug?

[Open an issue](https://github.com/itallstartedwithaidea/agent-skills/issues) on GitHub with:
- The skill name and category
- Your agent platform and version
- Steps to reproduce
- Expected vs. actual behavior

### How long does it take for a PR to be reviewed?

| PR Type | Typical Response |
|---------|-----------------|
| Bug fix | 24 hours |
| New skill | 48 hours |
| Translation | 72 hours |
| Documentation | 72 hours |

### Can I use Agent Skills™ in my own product?

Yes. Agent Skills™ is MIT licensed, so you can use it in commercial and non-commercial products without restriction. Attribution is appreciated but not required.

> **Still have questions?** [Open a discussion](https://github.com/itallstartedwithaidea/agent-skills/discussions) on GitHub or visit [googleadsagent.ai™](https://googleadsagent.ai).
