[English](API-Reference) | [Français](API-Reference-fr) | [Español](API-Reference-es) | **[中文](API-Reference-zh)** | [Nederlands](API-Reference-nl) | [Русский](API-Reference-ru) | [한국어](API-Reference-ko)

---

# API参考 — Buddy™代理和MCP服务器

Agent Skills™ MCP服务器REST API和WebSocket的完整文档。

## 基础URL

```
http://localhost:3000/api/v1
```

## 认证

请求需要在`Authorization`头中包含Bearer令牌：

```bash
curl -H "Authorization: Bearer <your-token>" http://localhost:3000/api/v1/skills
```

## 技能端点

### 列出所有技能

```
GET /skills
```

**查询参数：**

| 参数 | 类型 | 描述 |
|---|---|---|
| `category` | string | 按类别筛选（如：`google-ads`） |
| `level` | string | 按级别筛选（`beginner`、`intermediate`、`advanced`、`expert`） |
| `search` | string | 在名称和描述中进行文本搜索 |
| `limit` | number | 结果数量（默认：20，最大：100） |
| `offset` | number | 分页偏移量 |

**响应：**

```json
{
  "skills": [
    {
      "id": "campaign-builder",
      "name": "Campaign Builder",
      "category": "google-ads",
      "level": "advanced",
      "description": "Google Ads广告系列创建与结构化"
    }
  ],
  "total": 73,
  "limit": 20,
  "offset": 0
}
```

### 获取单项技能

```
GET /skills/:id
```

返回`SKILL.md`的完整内容，包括元数据、指令和示例。

### 将技能加载到上下文

```
POST /skills/:id/load
```

将技能加载到活跃代理的上下文中。返回可直接使用的增强提示词。

## Buddy™代理端点

### 创建会话

```
POST /agent/session
```

**请求体：**

```json
{
  "model": "claude-sonnet-4",
  "skills": ["campaign-builder", "keyword-research"],
  "audit": true
}
```

### 发送消息

```
POST /agent/session/:sessionId/message
```

**请求体：**

```json
{
  "content": "为鞋类电商创建一个搜索广告系列",
  "attachments": []
}
```

### 获取审计报告

```
GET /agent/session/:sessionId/audit
```

返回会话审计报告，包含各维度的质量评分。

## MCP协议

服务器实现标准MCP（模型上下文协议）：

### 列出可用工具

```
POST /mcp
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "id": 1
}
```

### 调用工具

```
POST /mcp
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "load_skill",
    "arguments": { "skill_id": "campaign-builder" }
  },
  "id": 2
}
```

## WebSocket

连接以获取实时更新：

```javascript
const ws = new WebSocket('ws://localhost:3000/ws');
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('事件:', data.type, data.payload);
};
```

## 错误代码

| 代码 | 含义 |
|---|---|
| `400` | 无效请求 |
| `401` | 未认证 |
| `404` | 技能未找到 |
| `429` | 达到请求限制 |
| `500` | 服务器内部错误 |

## 另请参阅

- [架构](Architecture-zh) — 内部工作原理
- [入门指南](Getting-Started-zh) — 启动MCP服务器
- [贡献指南](Contributing-zh) — 添加端点

---

*返回[首页](Home-zh) | 由[googleadsagent.ai™](https://googleadsagent.ai)提供支持*
