[English](API-Reference) | [Français](API-Reference-fr) | [Español](API-Reference-es) | [中文](API-Reference-zh) | [Nederlands](API-Reference-nl) | [Русский](API-Reference-ru) | **[한국어](API-Reference-ko)**

---

# API 참조 — Buddy™ 에이전트 및 MCP 서버

> Buddy™ Agent, MCP 서버 및 CLI 인터페이스에 대한 전체 API 문서입니다.

## MCP 서버 API

### 스킬 조회

```typescript
// 모든 사용 가능한 스킬 목록
GET /skills
Response: {
  skills: Skill[];
  total: number;
  categories: string[];
}
```

### 스킬 실행

```typescript
// 특정 스킬 실행
POST /skills/:skillId/execute
Body: {
  input: Record<string, unknown>;
  options?: {
    model?: string;
    timeout?: number;
    verbose?: boolean;
  }
}
Response: {
  result: unknown;
  metadata: {
    skillId: string;
    duration: number;
    model: string;
    tokensUsed: number;
  }
}
```

### Buddy™ Agent API

```typescript
// Buddy Agent 초기화
const buddy = new BuddyAgent({
  apiKey: process.env.API_KEY,
  model: "claude-sonnet",
  skills: ["google-ads/*", "claude-mythos/*"],
});

// 작업 실행
const result = await buddy.run({
  task: "내 Google Ads 캠페인 최적화",
  context: { accountId: "123-456-7890" },
});
```

## CLI 명령어

| 명령어 | 설명 |
|--------|------|
| `buddy run <skill>` | 스킬 실행 |
| `buddy list` | 사용 가능한 스킬 표시 |
| `buddy search <query>` | 스킬 검색 |
| `buddy audit <account>` | Google Ads 계정 감사 |
| `buddy config` | 설정 관리 |
| `buddy mcp:start` | MCP 서버 시작 |

## 설정

```json
{
  "buddy": {
    "defaultModel": "claude-sonnet",
    "skillsPath": "./skills",
    "maxConcurrency": 5,
    "logging": {
      "level": "info",
      "output": "stdout"
    },
    "models": {
      "fast": "claude-haiku",
      "balanced": "claude-sonnet",
      "powerful": "claude-opus"
    }
  }
}
```

## 오류 처리

| 오류 코드 | 설명 | 해결 방법 |
|-----------|------|-----------|
| `SKILL_NOT_FOUND` | 스킬을 찾을 수 없음 | 이름 확인 |
| `AUTH_FAILED` | 인증 실패 | API 키 확인 |
| `RATE_LIMITED` | 속도 제한 초과 | 잠시 대기 |
| `EXECUTION_TIMEOUT` | 실행 시간 초과 | 타임아웃 증가 |

## 관련 페이지

- 🏗️ [아키텍처](Architecture-ko) — 시스템 설계
- 📖 [시작하기](Getting-Started-ko) — 설치
- ❓ [FAQ](FAQ-ko) — 자주 묻는 질문

---

*[홈으로 돌아가기](Home-ko)*
