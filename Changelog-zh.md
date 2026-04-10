[English](Changelog) | [Français](Changelog-fr) | [Español](Changelog-es) | **[中文](Changelog-zh)** | [Nederlands](Changelog-nl) | [Русский](Changelog-ru) | [한국어](Changelog-ko)

---

# 更新日志

Agent Skills™的所有重要变更均记录在此。本项目遵循[语义化版本](https://semver.org/lang/zh-CN/)规范。

## [1.4.0] — 2026-04-10

### 新增
- Wiki文档翻译为7种语言（FR、ES、ZH、NL、RU、KO）
- AI工程类别新增5项技能
- MCP服务器支持WebSocket
- Buddy™ API新增会话审计端点

### 变更
- 改进多模型路由器，支持Gemini Flash
- 更新Google Ads技能以适配Performance Max v2
- 重构审计引擎，提供更详细的报告

### 修复
- 修复离线模式下技能加载问题
- 解决长会话中的内存泄漏问题
- 修复`/skills`端点的分页问题

## [1.3.0] — 2026-03-01

### 新增
- 生产力类别新增8项技能
- 完整JSON-RPC协议的MCP服务器
- `agent-skills audit` CLI命令用于本地审计
- 组合技能支持（Beta）

### 变更
- 最低版本迁移至Node.js 18
- 改进API文档

### 修复
- 修复Cursor中的自动技能检测
- 解决Windows兼容性问题

## [1.2.0] — 2026-02-01

### 新增
- 12项完整Google Ads技能
- 10项Claude Mythos技能
- 具有多模型路由的Buddy™代理
- 审计引擎 v1

### 变更
- 重构技能目录结构
- 改进SKILL.md格式，增加结构化元数据

## [1.1.0] — 2026-01-15

### 新增
- 10项AI工程技能
- 8项软件开发技能
- 技能分类系统
- 所有技能的自动化测试

## [1.0.0] — 2026-01-01

### 新增
- Agent Skills™首次发布
- 30项基础技能
- 基本项目结构
- 初始文档
- MIT许可证

---

*返回[首页](Home-zh) | [路线图](Roadmap-zh) | 由[googleadsagent.ai™](https://googleadsagent.ai)提供支持*
