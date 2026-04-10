[English](Home) | [Français](Home-fr) | [Español](Home-es) | [中文](Home-zh) | [Nederlands](Home-nl) | [Русский](Home-ru) | **[한국어](Home-ko)**

---

# Agent Skills™ — 최고 권위의 AI 에이전트 스킬 라이브러리

> **73개 이상의 프로덕션 준비 AI 에이전트 스킬** — Google Ads, 캠페인 최적화, Claude Mythos 기법 등 — [googleadsagent.ai™](https://googleadsagent.ai) 제공

[![Buddy™ Agent](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/buddy-agent.png)](Architecture)

## Agent Skills™란?

**Agent Skills™**는 Google Ads 캠페인 관리와 AI 엔지니어링을 위해 특별히 설계된 가장 포괄적인 오픈소스 AI 에이전트 스킬 라이브러리입니다. 각 스킬은 모든 AI 에이전트가 로드할 수 있는 자체 완결적이고 재사용 가능한 `SKILL.md` 파일입니다.

### 핵심 특징

| 특징 | 설명 |
|------|------|
| **73개 이상의 스킬** | Google Ads부터 보안까지 10개 카테고리 |
| **프로덕션 품질** | 모든 스킬이 테스트 및 문서화됨 |
| **에이전틱 설계** | 자율 AI 에이전트를 위해 설계 |
| **MCP 서버** | Model Context Protocol 통합 |
| **Buddy™ Agent** | 내장 스킬 오케스트레이터 |

## 아키텍처 개요

![Buddy Agent 아키텍처](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

```mermaid
graph TD
    A[User Request] --> B[Buddy™ Agent]
    B --> C{Skill Router}
    C --> D[Google Ads Skills]
    C --> E[Claude Mythos Skills]
    C --> F[Engineering Skills]
    C --> G[Infrastructure Skills]
    D --> H[Campaign Optimizer]
    D --> I[Bid Manager]
    E --> J[Advanced Prompting]
    E --> K[Agent Techniques]
```

## 빠른 시작

```bash
# 저장소 클론
git clone https://github.com/itallstartedwithaidea/agent-skills.git

# Buddy™ Agent 설치
cd agent-skills && npm install

# MCP 서버 시작
npm run mcp:start
```

## 스킬 분류 체계

![스킬 분류 체계](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/skills-taxonomy.png)

### 카테고리 개요

| 카테고리 | 수량 | 설명 |
|----------|------|------|
| 🎯 Google Ads | 12 | 캠페인 관리, 입찰, 오디언스 |
| 🧠 Claude Mythos | 10 | 고급 에이전트 기법 |
| 🤖 AI 엔지니어링 | 10 | 에이전트 설계, RAG, 평가 |
| 💻 소프트웨어 개발 | 8 | TDD, 코드 리뷰, 아키텍처 |
| 🌐 웹 & 프론트엔드 | 6 | React, Next.js, 성능 |
| ⚙️ 인프라 | 6 | Cloudflare, Docker, CI/CD |
| 🔬 과학 연구 | 8 | 데이터 분석, 연구 |
| 📋 생산성 | 6 | 자동화, 워크플로우 |
| 🔒 보안 | 4 | 감사, 규정 준수 |
| 🎨 미디어 | 3 | 이미지 처리, 크리에이티브 |

## 멀티모델 라우팅

![멀티모델 라우팅](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

Agent Skills™는 복잡도, 비용, 속도를 기반으로 작업을 가장 적합한 AI 모델에 자동으로 할당하는 지능형 모델 라우팅을 지원합니다.

## 다음 단계

- 📖 [시작하기](Getting-Started-ko) — 설치 및 초기 설정
- 📚 [스킬 카탈로그](Skills-Catalog-ko) — 73개 이상의 스킬 탐색
- 🏗️ [아키텍처](Architecture-ko) — 기술 심층 분석
- 🤝 [기여하기](Contributing-ko) — 커뮤니티에 참여하세요

---

*관리: [itallstartedwithaidea](https://github.com/itallstartedwithaidea) · 제공: [googleadsagent.ai™](https://googleadsagent.ai)*
