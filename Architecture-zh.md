[English](Architecture) | [Français](Architecture-fr) | [Español](Architecture-es) | **[中文](Architecture-zh)** | [Nederlands](Architecture-nl) | [Русский](Architecture-ru) | [한국어](Architecture-ko)

---

# 架构 — Agent Skills™的工作原理

本文档描述Agent Skills™的内部架构，包括技能格式、Buddy™代理、MCP服务器和审计引擎。

## 架构概览

![Buddy Agent架构](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

```mermaid
graph TB
    subgraph IDE["IDE (Cursor / Windsurf / VS Code)"]
        User[用户]
        Agent[AI代理]
    end
    
    subgraph BuddyAgent["Buddy™ Agent"]
        Router[多模型路由器]
        Loader[技能加载器]
        Audit[审计引擎]
    end
    
    subgraph Skills["技能库"]
        SK1[Google Ads]
        SK2[Claude Mythos]
        SK3[AI Engineering]
        SK4[其他...]
    end
    
    subgraph MCP["MCP服务器"]
        API[REST API]
        WSS[WebSocket]
    end
    
    User --> Agent
    Agent --> Router
    Router --> Loader
    Loader --> Skills
    Router --> Audit
    Agent --> MCP
    MCP --> Skills
```

## 代理生命周期

![代理生命周期](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/agent-lifecycle.png)

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as AI代理
    participant B as Buddy™
    participant S as 技能库
    participant Au as 审计引擎
    
    U->>A: 请求
    A->>B: 查询分析
    B->>S: 加载相关技能
    S-->>B: SKILL.md指令
    B->>A: 增强提示词
    A->>U: 专家级执行
    A->>Au: 执行日志
    Au-->>B: 质量评分
```

## 技能格式规范 {#skill-format-specification}

每项技能在`SKILL.md`文件中定义，遵循标准化结构：

```markdown
# 技能名称

> 一行简要描述

## 元数据
- **类别：** google-ads | claude-mythos | ai-engineering | ...
- **级别：** 初级 | 中级 | 高级 | 专家
- **模型：** claude-sonnet-5-5, gpt-6.2-sol, gemini-4-carbon
- **标签：** 关键词1, 关键词2

## 使用时机
触发条件和使用场景。

## 指令
代理应遵循的逐步指令。

## 示例
具体的输入/输出示例。

## 安全护栏
需要遵守的约束和限制。
```

### 必填字段

| 字段 | 描述 |
|---|---|
| `名称` | 技能的唯一标识符 |
| `描述` | 一行摘要 |
| `类别` | 分类体系中的归类 |
| `级别` | 所需复杂度 |
| `指令` | 详细执行步骤 |

### 可选字段

| 字段 | 描述 |
|---|---|
| `模型` | 推荐使用的模型 |
| `标签` | 搜索关键词 |
| `示例` | 使用演示 |
| `护栏` | 限制和警告 |

## 多模型路由

![多模型路由](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

多模型路由器分析每个请求，根据复杂度、成本和所需专业度选择最优模型。

| 标准 | 选择的模型 |
|---|---|
| 复杂任务、长推理 | Claude Opus / GPT-6.2 Sol |
| 常规任务、高质量 | Claude Sonnet / GPT-6 Luna |
| 快速任务、低成本 | Claude Haiku / GPT-6 Luna |
| 多模态任务 | Gemini Pro / GPT-6.2 Sol |

## 审计引擎

审计引擎从多个维度评估每次技能执行：

- **完整性** — 是否遵循了所有步骤？
- **准确性** — 结果是否正确？
- **合规性** — 是否遵守了安全护栏？
- **性能** — 执行时间和token使用量

## 另请参阅

- [API参考](API-Reference-zh) — 端点详细文档
- [技能目录](Skills-Catalog-zh) — 完整技能列表
- [贡献指南](Contributing-zh) — 如何添加新技能

---

*返回[首页](Home-zh) | 由[googleadsagent.ai™](https://googleadsagent.ai)提供支持*
