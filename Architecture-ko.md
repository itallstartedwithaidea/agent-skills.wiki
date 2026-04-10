[English](Architecture) | [Français](Architecture-fr) | [Español](Architecture-es) | [中文](Architecture-zh) | [Nederlands](Architecture-nl) | [Русский](Architecture-ru) | **[한국어](Architecture-ko)**

---

# 아키텍처 — Agent Skills™의 작동 원리

> Agent Skills™의 아키텍처, 스킬 형식 및 시스템 구성 요소에 대한 기술적 개요입니다.

## 시스템 아키텍처

![Buddy Agent 아키텍처](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

### 구성 요소 개요

```mermaid
graph TB
    subgraph "Client Layer"
        A[Cursor IDE] --> B[MCP Protocol]
        C[CLI] --> B
        D[API Client] --> B
    end
    subgraph "Agent Layer"
        B --> E[Buddy™ Agent]
        E --> F[Skill Router]
        E --> G[Model Router]
        E --> H[Memory Manager]
    end
    subgraph "Skills Layer"
        F --> I[SKILL.md Files]
        I --> J[Google Ads Skills]
        I --> K[Claude Mythos Skills]
        I --> L[Engineering Skills]
    end
    subgraph "Infrastructure"
        G --> M[Claude API]
        G --> N[OpenAI API]
        G --> O[Gemini API]
    end
```

## 에이전트 생명주기

![에이전트 생명주기](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/agent-lifecycle.png)

```mermaid
stateDiagram-v2
    [*] --> Initialized: Agent Start
    Initialized --> SkillLoading: Request Received
    SkillLoading --> Planning: Skills Loaded
    Planning --> Executing: Plan Created
    Executing --> Validating: Task Complete
    Validating --> Executing: Needs Revision
    Validating --> Complete: Validated
    Complete --> [*]
```

## 스킬 형식 사양

각 스킬은 `SKILL.md` 형식을 따릅니다:

```markdown
# 스킬 이름

> 한 줄 설명

## 사용 시기
트리거 및 사용 시나리오

## 지침
에이전트를 위한 단계별 지침

## 예제
구체적인 입출력 예제
```

### 필수 섹션

| 섹션 | 목적 | 필수 |
|------|------|------|
| 제목 (H1) | 스킬 이름 | ✅ |
| 설명 | 한 줄 개요 | ✅ |
| 사용 시기 | 활성화 조건 | ✅ |
| 지침 | 핵심 로직 | ✅ |
| 예제 | 사용법 시연 | 권장 |

## 멀티모델 라우팅

![멀티모델 라우팅](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

모델 라우터는 다음을 기반으로 최적의 모델을 자동 선택합니다:

- **복잡도** — 단순한 작업은 빠른 모델로, 복잡한 작업은 강력한 모델로
- **비용** — 작업별 API 비용 최적화
- **지연 시간** — 사용자의 속도 요구 사항
- **기능** — 필요한 기능에 따른 모델 선택

## MCP 서버 아키텍처

MCP 서버는 Model Context Protocol을 통해 스킬을 도구로 노출합니다:

```typescript
interface SkillTool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
  execute(input: unknown): Promise<SkillResult>;
}
```

## 관련 페이지

- 📖 [API 참조](API-Reference-ko) — 전체 API 문서
- 📚 [스킬 카탈로그](Skills-Catalog-ko) — 모든 스킬
- 🤝 [기여하기](Contributing-ko) — 자체 스킬 추가

---

*[홈으로 돌아가기](Home-ko)*
