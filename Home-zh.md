[English](Home) | [Français](Home-fr) | [Español](Home-es) | **[中文](Home-zh)** | [Nederlands](Home-nl) | [Русский](Home-ru) | [한국어](Home-ko)

---

# Agent Skills™ — 权威AI代理技能库

> **87+即用型技能**，涵盖Google Ads、AI工程、软件开发、基础设施等领域——专为Cursor、Windsurf、Copilot及所有兼容AI代理的IDE设计。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills: 87+](https://img.shields.io/badge/Skills-87%2B-blue.svg)](#)
[![Agent: Buddy™](https://img.shields.io/badge/Agent-Buddy™-green.svg)](#)

![Buddy Agent架构](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

## 为什么选择Agent Skills™？

AI代理功能强大——但缺乏结构化技能时，它们只能猜测而非执行。**Agent Skills™**通过`SKILL.md`文件将您的IDE转变为领域专家，教会您的代理*如何*像专业人士一样工作。

| 特性 | 描述 |
|---|---|
| **87+技能** | 从Google Ads广告系列到Kubernetes基础设施 |
| **10个类别** | Google Ads、Claude Mythos、AI工程、软件开发、Web前端、基础设施、科学研究、生产力、安全、媒体 |
| **Buddy™代理** | 具备多模型路由和审计引擎的编排代理 |
| **MCP服务器** | 对完整技能库的编程访问 |
| **开源** | MIT许可证——自由使用、修改和贡献 |

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/itallstartedwithaidea/agent-skills.git

# 进入目录
cd agent-skills

# 安装依赖
npm install

# 启动MCP服务器
npm run mcp:start
```

## 技能分类体系

![技能分类](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/skills-taxonomy.png)

```mermaid
graph TD
    A[Agent Skills™] --> B[Google Ads - 26]
    A --> C[Claude Mythos - 10]
    A --> D[AI Engineering - 10]
    A --> E[Software Dev - 8]
    A --> F[Web & Frontend - 6]
    A --> G[Infrastructure - 6]
    A --> H[Scientific - 8]
    A --> I[Productivity - 6]
    A --> J[Security - 4]
    A --> K[Media - 3]
```

## 工作原理

1. **安装**仓库到您的工作区
2. **激活**技能——通过`.cursor/skills/`或MCP服务器
3. **提问**您的代理——它会自动加载相关技能
4. **代理执行**，具备专业级别的专业知识

## Buddy™代理截图

![Buddy Agent实战](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/buddy-agent.png)

## 快速链接

- [入门指南](Getting-Started-zh) — 安装与配置
- [技能目录](Skills-Catalog-zh) — 浏览87+技能
- [Google Ads技能](Google-Ads-Skills-zh) — 26项专业技能
- [架构](Architecture-zh) — 内部工作原理
- [API参考](API-Reference-zh) — MCP服务器文档
- [贡献指南](Contributing-zh) — 加入社区
- [常见问题](FAQ-zh) — 解答常见疑问
- [路线图](Roadmap-zh) — 未来计划

---

*由[googleadsagent.ai™](https://googleadsagent.ai)提供支持 — [itallstartedwithaidea](https://github.com/itallstartedwithaidea)创建*
