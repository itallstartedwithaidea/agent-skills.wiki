[English](Google-Ads-Skills) | [Français](Google-Ads-Skills-fr) | [Español](Google-Ads-Skills-es) | [中文](Google-Ads-Skills-zh) | [Nederlands](Google-Ads-Skills-nl) | [Русский](Google-Ads-Skills-ru) | **[한국어](Google-Ads-Skills-ko)**

---

# Google Ads 스킬 — AI 기반 캠페인 관리

> AI 에이전트를 활용하여 Google Ads 캠페인을 관리, 최적화, 분석하기 위한 12가지 전문 스킬입니다.

[![Audit Engine](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/audit-engine.png)](Skills-Catalog-ko)

## 개요

Google Ads 스킬은 Agent Skills™의 핵심을 구성합니다. 각 스킬은 Google Ads 캠페인 관리의 특정 측면을 자동화하고 최적화하도록 설계되었습니다.

```mermaid
graph LR
    A[Google Ads Account] --> B[Audit Engine]
    B --> C{Analysis}
    C --> D[Campaign Architect]
    C --> E[Bid Optimizer]
    C --> F[Audience Sculptor]
    D --> G[Optimized Campaign]
    E --> G
    F --> G
```

## 스킬 상세 설명

### Campaign Architect
비즈니스 목표에 기반하여 완전한 캠페인 구조를 설계하고 구축합니다.

**기능:**
- 목표 기반 캠페인 구조 생성
- 광고 그룹 및 키워드 조직
- 입찰 전략 추천
- 캠페인별 예산 배분

### Bid Optimizer
성과 데이터와 목표를 기반으로 한 자동화된 입찰 전략입니다.

**지원 전략:**
- 타겟 CPA (획득당 비용)
- 타겟 ROAS (광고 투자 수익률)
- 전환 극대화
- 클릭 극대화

### Audience Sculptor
Google Ads를 위한 고급 오디언스 세분화 및 타겟팅입니다.

**기능:**
- 맞춤 오디언스 구축
- 유사 오디언스 생성
- 리마케팅 목록 관리
- 인구통계 타겟팅 최적화

### Audit Engine
우선순위화된 추천이 포함된 전체 계정 감사입니다.

**감사 영역:**
- 계정 구조 및 조직
- 키워드 품질 및 관련성
- 광고 효과
- 예산 배분 및 효율성
- 전환 추적 및 기여 분석

## 사용법

```bash
# 감사 시작
buddy run audit-engine --account-id=123-456-7890

# 캠페인 최적화
buddy run bid-optimizer --campaign-id=98765 --target=CPA --value=25
```

## 관련 페이지

- 📚 [스킬 카탈로그](Skills-Catalog-ko) — 모든 카테고리
- 🧠 [Claude Mythos](Claude-Mythos-ko) — 고급 기법
- 🏗️ [아키텍처](Architecture-ko) — 기술 세부 사항

---

*[홈으로 돌아가기](Home-ko)*
