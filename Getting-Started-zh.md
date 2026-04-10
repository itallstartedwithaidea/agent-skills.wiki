[English](Getting-Started) | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | **[中文](Getting-Started-zh)** | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# 入门指南

本指南将帮助您完成Agent Skills™在IDE中的安装、配置和首次使用。

## 前提条件

- **Node.js** 18+ 和 **npm** 9+
- 兼容AI代理的IDE（Cursor、Windsurf、VS Code + Copilot）
- 系统已安装Git
- （可选）Claude API密钥，用于Claude Mythos技能

## 安装

### 方法一：Git克隆（推荐）

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills
npm install
```

### 方法二：NPM包

```bash
npm install -g @agent-skills/cli
agent-skills init my-project
```

### 方法三：MCP服务器

```bash
npm install -g @agent-skills/mcp-server
agent-skills-mcp --port 3000
```

## 配置

在项目根目录创建`.agent-skills.yml`文件：

```yaml
version: "1.0"
skills:
  - google-ads/*
  - claude-mythos/*
agent:
  model: claude-sonnet-4
  audit: true
mcp:
  enabled: true
  port: 3000
```

## 快速开始 {#quick-start}

### 步骤一：激活技能

在Cursor中，将技能添加到`.cursor/skills/`目录：

```bash
cp -r agent-skills/skills/ .cursor/skills/
```

### 步骤二：测试技能

打开IDE，向代理提问：

> "创建一个适用于鞋类电商的Google Ads搜索广告系列，采用最佳实践。"

代理将自动加载**Google Ads Campaign Builder**技能，生成优化的广告系列。

### 步骤三：使用MCP服务器

```bash
npm run mcp:start
```

服务器通过MCP协议公开技能，允许任何兼容客户端访问。

## 项目结构

```
agent-skills/
├── skills/                  # 技能库
│   ├── google-ads/          # Google Ads技能 (12)
│   ├── claude-mythos/       # Claude Mythos技能 (10)
│   ├── ai-engineering/      # AI工程 (10)
│   └── ...                  # 其他类别
├── buddy-agent/             # Buddy™编排代理
├── mcp-server/              # MCP服务器
├── audit-engine/            # 审计引擎
└── docs/                    # 文档
```

## 验证安装

```bash
# 验证一切正常
npm test

# 对技能运行审计
npm run audit

# 以开发模式启动
npm run dev
```

## 下一步

- 浏览[技能目录](Skills-Catalog-zh)发现所有技能
- 探索[Google Ads技能](Google-Ads-Skills-zh)了解广告系列管理
- 查看[架构](Architecture-zh)了解内部工作原理
- 阅读[API参考](API-Reference-zh)了解MCP集成

---

*返回[首页](Home-zh) | 由[googleadsagent.ai™](https://googleadsagent.ai)提供支持*
