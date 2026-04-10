# API Reference — Buddy™ Agent & MCP Server

This page documents the public APIs for the Buddy™ Agent at [googleadsagent.ai™](https://googleadsagent.ai), including WebSocket and SSE endpoints, MCP tool schemas, authentication flows, and rate limits.

---

## Buddy™ Agent API

The Buddy™ Agent exposes two real-time communication protocols for client integration.

### WebSocket Endpoint

```
wss://api.googleadsagent.ai/v1/agent/ws
```

The primary protocol for real-time, bidirectional communication with Buddy™.

**Connection:**

```javascript
const ws = new WebSocket('wss://api.googleadsagent.ai/v1/agent/ws', {
  headers: {
    'Authorization': `Bearer ${accessToken}`,
    'X-Account-ID': accountId
  }
});

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'message',
    content: 'Audit my Google Ads account',
    session_id: 'session_abc123'
  }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  switch (data.type) {
    case 'thinking':
      console.log('Agent thinking:', data.content);
      break;
    case 'tool_call':
      console.log('Calling tool:', data.tool, data.params);
      break;
    case 'tool_result':
      console.log('Tool result:', data.result);
      break;
    case 'response':
      console.log('Agent response:', data.content);
      break;
    case 'error':
      console.error('Error:', data.message);
      break;
  }
};
```

**Message Types — Client to Server:**

| Type | Description | Fields |
|------|-------------|--------|
| `message` | Send a user message | `content`, `session_id`, `attachments?` |
| `cancel` | Cancel current operation | `session_id` |
| `ping` | Keep-alive | — |

**Message Types — Server to Client:**

| Type | Description | Fields |
|------|-------------|--------|
| `thinking` | Agent reasoning stream | `content`, `skill?` |
| `tool_call` | Tool invocation | `tool`, `params`, `call_id` |
| `tool_result` | Tool execution result | `call_id`, `result`, `duration_ms` |
| `response` | Final or streaming response | `content`, `done`, `metadata?` |
| `error` | Error message | `message`, `code`, `retryable` |
| `pong` | Keep-alive response | — |

### Server-Sent Events (SSE) Endpoint

```
POST https://api.googleadsagent.ai/v1/agent/sse
```

For clients that prefer HTTP-based streaming.

**Request:**

```bash
curl -X POST https://api.googleadsagent.ai/v1/agent/sse \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -d '{
    "message": "Audit my Google Ads account",
    "session_id": "session_abc123",
    "account_id": "123-456-7890"
  }'
```

**Response stream:**

```
event: thinking
data: {"content": "Loading Audit Engine skill..."}

event: tool_call
data: {"tool": "pull_google_ads_data", "params": {"entity_type": "campaigns"}}

event: tool_result
data: {"call_id": "tc_001", "result": {"campaigns": [...]}}

event: response
data: {"content": "## Account Audit Report\n\n...", "done": false}

event: response
data: {"content": "### Recommendations\n\n...", "done": true}
```

### REST Endpoint (Non-Streaming)

```
POST https://api.googleadsagent.ai/v1/agent/chat
```

For simple request-response interactions without streaming.

**Request:**

```python
import requests

response = requests.post(
    'https://api.googleadsagent.ai/v1/agent/chat',
    headers={
        'Authorization': f'Bearer {access_token}',
        'Content-Type': 'application/json'
    },
    json={
        'message': 'What is my top performing campaign this month?',
        'session_id': 'session_abc123',
        'account_id': '123-456-7890'
    }
)

result = response.json()
print(result['response'])
print(result['metadata']['skills_used'])
print(result['metadata']['models_used'])
```

**Response:**

```json
{
  "response": "Your top performing campaign this month is...",
  "session_id": "session_abc123",
  "metadata": {
    "skills_used": ["performance-reporter"],
    "models_used": ["claude-sonnet-4-20250514"],
    "tool_calls": 2,
    "duration_ms": 3420,
    "tokens": {
      "input": 4200,
      "output": 1850
    }
  }
}
```

---

## MCP Server

The Buddy™ Agent's MCP (Model Context Protocol) server exposes tools that enable AI agents to interact with Google Ads accounts and external data sources.

### Server Configuration

```json
{
  "mcpServers": {
    "googleadsagent": {
      "url": "https://mcp.googleadsagent.ai/v1",
      "transport": "streamable-http",
      "auth": {
        "type": "oauth2",
        "client_id": "YOUR_CLIENT_ID",
        "scopes": ["ads.read", "ads.write", "web.scan"]
      }
    }
  }
}
```

---

## Tool Calling Schema

### pull_google_ads_data

Query Google Ads account data including campaigns, ad groups, keywords, ads, and performance metrics.

**Schema:**

```json
{
  "name": "pull_google_ads_data",
  "description": "Pull data from Google Ads API. Supports campaigns, ad groups, keywords, ads, and metrics.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "account_id": {
        "type": "string",
        "description": "Google Ads account ID (format: XXX-XXX-XXXX)"
      },
      "entity_type": {
        "type": "string",
        "enum": ["campaigns", "ad_groups", "keywords", "ads", "search_terms", "audiences"],
        "description": "Type of entity to query"
      },
      "metrics": {
        "type": "array",
        "items": { "type": "string" },
        "description": "Metrics to retrieve (e.g., clicks, impressions, cost, conversions, ctr, cpc)"
      },
      "date_range": {
        "type": "object",
        "properties": {
          "start": { "type": "string", "format": "date" },
          "end": { "type": "string", "format": "date" }
        }
      },
      "filters": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "field": { "type": "string" },
            "operator": { "type": "string", "enum": ["=", "!=", ">", "<", ">=", "<=", "IN", "LIKE"] },
            "value": { "type": "string" }
          }
        }
      },
      "limit": {
        "type": "integer",
        "default": 100,
        "description": "Maximum number of results"
      }
    },
    "required": ["account_id", "entity_type"]
  }
}
```

**Example — Get top campaigns by cost:**

```javascript
const result = await mcpClient.callTool('pull_google_ads_data', {
  account_id: '123-456-7890',
  entity_type: 'campaigns',
  metrics: ['cost', 'conversions', 'ctr', 'roas'],
  date_range: {
    start: '2026-03-01',
    end: '2026-03-31'
  },
  filters: [
    { field: 'status', operator: '=', value: 'ENABLED' }
  ],
  limit: 10
});
```

### scan_webpage

Analyze a web page for content, performance, accessibility, and ad relevance.

**Schema:**

```json
{
  "name": "scan_webpage",
  "description": "Scan and analyze a webpage for content, performance, and ad relevance.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "url": {
        "type": "string",
        "format": "uri",
        "description": "URL of the page to scan"
      },
      "analysis_type": {
        "type": "string",
        "enum": ["content", "performance", "accessibility", "ad_relevance", "full"],
        "default": "full",
        "description": "Type of analysis to perform"
      },
      "compare_to": {
        "type": "string",
        "description": "Optional ad copy or keyword to compare against for relevance scoring"
      }
    },
    "required": ["url"]
  }
}
```

**Example — Analyze landing page relevance:**

```python
result = mcp_client.call_tool('scan_webpage', {
    'url': 'https://example.com/product',
    'analysis_type': 'ad_relevance',
    'compare_to': 'premium running shoes free shipping'
})
```

### search_web

Perform web searches for competitive research and market analysis.

**Schema:**

```json
{
  "name": "search_web",
  "description": "Search the web for competitive intelligence and market research.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "Search query"
      },
      "num_results": {
        "type": "integer",
        "default": 10,
        "description": "Number of results to return"
      },
      "region": {
        "type": "string",
        "description": "Geographic region for localized results (ISO 3166-1 alpha-2)"
      }
    },
    "required": ["query"]
  }
}
```

---

## Authentication

Agent Skills™ uses OAuth 2.0 for authentication with the googleadsagent.ai™ API.

### OAuth 2.0 Authorization Code Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client App
    participant A as Auth Server
    participant B as Buddy™ API

    U->>C: Initiate Login
    C->>A: GET /authorize?client_id=...&scope=ads.read+ads.write
    A->>U: Show Consent Screen
    U->>A: Grant Access
    A->>C: Redirect with authorization_code
    C->>A: POST /token (code + client_secret)
    A->>C: access_token + refresh_token
    C->>B: API Request + Bearer token
    B->>C: Response
```

**Token endpoint:**

```bash
curl -X POST https://auth.googleadsagent.ai/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=AUTH_CODE" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "redirect_uri=https://yourapp.com/callback"
```

**Available scopes:**

| Scope | Description |
|-------|-------------|
| `ads.read` | Read Google Ads account data |
| `ads.write` | Modify campaigns, keywords, bids |
| `web.scan` | Scan web pages for analysis |
| `agent.chat` | Access Buddy™ Agent chat |
| `agent.history` | Read conversation history |

---

## Rate Limits & Quotas

| Tier | Requests/min | Concurrent Sessions | Tool Calls/session | Price |
|------|-------------|---------------------|--------------------|-------|
| **Free** | 10 | 1 | 50 | $0 |
| **Pro** | 60 | 5 | 500 | $49/mo |
| **Enterprise** | 300 | 25 | Unlimited | Custom |

**Rate limit headers:**

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1712764800
X-RateLimit-RetryAfter: 30
```

**Rate limit error response:**

```json
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Rate limit exceeded. Retry after 30 seconds.",
    "retryable": true,
    "retry_after": 30
  }
}
```

> For architecture details, see [Architecture](Architecture). For skill format, see [Architecture — Skill Format Specification](Architecture#skill-format-specification).
