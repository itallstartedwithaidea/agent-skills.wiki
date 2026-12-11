[English](Getting-Started) | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | **[中文](Getting-Started-zh)** | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# 快速入门

## 要求

能够读取 `SKILL.md` 文件的 AI 代理，例如 Claude Code、Cursor、Codex 或 Gemini CLI。使用 `npx` 方式还需要 Node.js 18 或更高版本。

## 安装

### Claude Code

将本仓库添加为插件市场，然后安装所需的技能包：

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

`ai-agent-engineering-skills`, `mythos-skills`, `software-dev-skills`, `security-skills`, 或全部安装: `all-skills`.

### Cursor、Codex、Gemini CLI 等

在项目中运行以下命令，它会询问要安装哪些技能以及用于哪些代理：

```bash
npx skills add itallstartedwithaidea/agent-skills
```

### 手动安装

将技能文件夹直接复制到代理的技能目录中，只保留一层：

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/*/* ~/.claude/skills/
```

## 试一试

打开新会话并输入：

> 审核我的 Google Ads 账户，并列出浪费的支出。

## 更新

```bash
npx skills update
```

```
/plugin marketplace update googleadsagent-skills
```

## 如果技能未被使用

确认每个技能都位于 `<技能目录>/<技能名>/SKILL.md`，然后打开新会话。也可以在请求中直接写出技能名称。

[技能目录](Skills-Catalog-zh) · [Google Ads 技能](Google-Ads-Skills-zh)
