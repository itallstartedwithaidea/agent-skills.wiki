[English](FAQ) | [Français](FAQ-fr) | [Español](FAQ-es) | **[中文](FAQ-zh)** | [Nederlands](FAQ-nl) | [Русский](FAQ-ru) | [한국어](FAQ-ko)

---

# 常见问题

关于Agent Skills™最常见问题的解答。

## 通用

### 什么是Agent Skills™？

Agent Skills™是一个开源库，包含73+结构化技能，专为现代IDE中的AI代理设计。每项技能是一个`SKILL.md`文件，教会您的代理如何以专业水准完成特定任务。

### 支持哪些IDE？

Agent Skills™支持所有兼容AI代理的IDE：
- **Cursor** — 通过`.cursor/skills/`原生集成
- **Windsurf** — 通过MCP服务器
- **VS Code + Copilot** — 通过MCP服务器
- **任何MCP客户端** — 通过MCP协议完整访问

### Agent Skills™免费吗？

是的。Agent Skills™以MIT许可证发布。您可以自由使用、修改和分发，包括在商业项目中。

## 安装与配置

### 如何安装Agent Skills™？

请查看[入门指南](Getting-Started-zh)获取详细说明。简要步骤：

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills && npm install
```

### MCP服务器是必需的吗？

不是。您可以直接将技能复制到IDE的技能目录中使用。MCP服务器是可选的，提供额外的编程访问方式。

### 如何更新技能？

```bash
cd agent-skills
git pull origin main
npm install
```

## 技能相关

### 什么是SKILL.md文件？

`SKILL.md`文件是一个结构化的Markdown文档，包含AI代理执行特定任务时需要遵循的指令、示例和安全护栏。参见[格式规范](Architecture-zh#skill-format-specification)。

### 我可以创建自己的技能吗？

当然可以！请参阅[贡献指南](Contributing-zh)了解如何创建和分享您自己的技能。

### 技能名称会被翻译吗？

不会。技能名称保持英文，因为它们是技术标识符。描述和指令可以进行本地化。

## Buddy™代理

### 什么是Buddy™代理？

Buddy™是Agent Skills™的编排代理。它管理多模型路由、自动技能加载和质量审计。详情请参见[架构](Architecture-zh)。

### 支持哪些AI模型？

Buddy™支持多家供应商：
- **Anthropic** — Claude Opus、Sonnet、Haiku
- **OpenAI** — GPT-4o、GPT-4o-mini、GPT-3.5
- **Google** — Gemini Pro、Gemini Flash

### 多模型路由如何工作？

路由器分析每个请求的复杂度，根据质量、成本和速度自动选择最合适的模型。参见[架构](Architecture-zh)。

## 故障排除

### 代理不加载技能

1. 检查文件是否在正确目录中（`.cursor/skills/`）
2. 重启IDE
3. 检查日志：`npm run dev -- --verbose`

### MCP服务器无法启动

1. 检查端口3000是否可用
2. 确认Node.js 18+：`node --version`
3. 重新安装依赖：`rm -rf node_modules && npm install`

## 另请参阅

- [入门指南](Getting-Started-zh) — 安装指南
- [架构](Architecture-zh) — 内部工作原理
- [贡献指南](Contributing-zh) — 如何参与

---

*返回[首页](Home-zh) | 由[googleadsagent.ai™](https://googleadsagent.ai)提供支持*
