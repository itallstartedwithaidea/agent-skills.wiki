[English](Getting-Started) | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | **[한국어](Getting-Started-ko)**

---

# Agent Skills™ 시작하기

> Agent Skills™를 설치하고 구성하며 첫 번째 AI 에이전트 스킬을 실행하는 방법을 알아보세요.

## 사전 요구 사항

| 요구 사항 | 버전 | 용도 |
|-----------|------|------|
| Node.js | ≥ 18.0 | 런타임 환경 |
| npm/pnpm | ≥ 9.0 | 패키지 관리 |
| Git | ≥ 2.40 | 버전 관리 |
| AI 제공자 API 키 | — | Claude, OpenAI 또는 Gemini |

## 설치

```bash
# 1단계: 저장소 클론
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills

# 2단계: 의존성 설치
npm install

# 3단계: 환경 변수 설정
cp .env.example .env
# .env 파일을 편집하여 API 키를 입력하세요
```

## 빠른 시작

### 옵션 A: MCP 서버로 사용

```bash
npm run mcp:start
```

`mcp_config.json`에 다음을 추가하세요:

```json
{
  "mcpServers": {
    "agent-skills": {
      "command": "node",
      "args": ["./dist/mcp-server.js"]
    }
  }
}
```

### 옵션 B: Cursor에서 직접 사용

원하는 `SKILL.md` 파일을 `.cursor/skills/` 폴더에 복사하세요:

```bash
cp skills/google-ads/*.md ~/.cursor/skills/
```

## 첫 번째 스킬 로드

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as AI 에이전트
    participant S as 스킬 로더
    participant SK as SKILL.md

    U->>A: "내 Google Ads 캠페인 최적화해줘"
    A->>S: loadSkill("google-ads-optimizer")
    S->>SK: SKILL.md 읽기
    SK-->>A: 지침 + 컨텍스트
    A-->>U: 최적화된 캠페인 계획
```

## 프로젝트 구조

```
agent-skills/
├── skills/           # 모든 SKILL.md 파일
│   ├── google-ads/   # Google Ads 스킬 (12)
│   ├── claude-mythos/# Claude Mythos 기법 (10)
│   └── ...           # 기타 카테고리
├── src/              # 소스 코드
│   ├── mcp-server.ts # MCP 서버 구현
│   └── buddy/        # Buddy™ Agent
├── tests/            # 테스트 파일
└── docs/             # 문서
```

## 다음 단계

- 📚 [스킬 카탈로그](Skills-Catalog-ko) — 사용 가능한 모든 스킬 보기
- 🏗️ [아키텍처](Architecture-ko) — 작동 원리 이해
- 📖 [API 참조](API-Reference-ko) — 전체 API 문서

---

*[홈으로 돌아가기](Home-ko)*
