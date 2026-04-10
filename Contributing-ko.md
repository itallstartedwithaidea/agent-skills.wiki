[English](Contributing) | [Français](Contributing-fr) | [Español](Contributing-es) | [中文](Contributing-zh) | [Nederlands](Contributing-nl) | [Русский](Contributing-ru) | **[한국어](Contributing-ko)**

---

# Agent Skills™에 기여하기

> 버그 보고부터 새로운 스킬 제작까지 Agent Skills™ 프로젝트에 기여하는 방법을 알아보세요.

## 기여 방법

커뮤니티의 기여를 환영합니다! 다음과 같은 방법으로 도움을 주실 수 있습니다:

### 1. 새 스킬 만들기

```mermaid
graph LR
    A[Fork Repository] --> B[Create Branch]
    B --> C[Write SKILL.md]
    C --> D[Add Tests]
    D --> E[Open Pull Request]
    E --> F[Code Review]
    F --> G[Merged!]
```

**단계:**

1. GitHub에서 저장소를 포크합니다
2. 피처 브랜치를 만듭니다: `git checkout -b skill/my-new-skill`
3. [스킬 형식](Architecture-ko#스킬-형식-사양)에 따라 `SKILL.md`를 작성합니다
4. `tests/` 폴더에 테스트를 추가합니다
5. Pull Request를 오픈합니다

### 2. 버그 보고

다음 정보와 함께 [GitHub Issue](https://github.com/itallstartedwithaidea/agent-skills/issues)를 열어주세요:
- 문제 설명
- 재현 단계
- 예상 동작 vs 실제 동작
- 환경 정보

### 3. 문서 개선

문서 개선은 언제나 환영합니다:
- 오탈자 수정
- 예제 추가
- 번역 개선
- 불명확한 섹션 명확화

## 스킬 가이드라인

| 기준 | 요구 사항 |
|------|-----------|
| 형식 | 모든 필수 섹션을 포함한 유효한 `SKILL.md` |
| 품질 | 전문적으로 작성된 명확한 지침 |
| 테스트 | 최소 3개의 테스트 케이스 |
| 문서 | 설명, 예제 및 사용 시나리오 |
| 고유성 | 기존 스킬과 중복되지 않을 것 |

## 코드 스타일

- 모든 소스 코드는 TypeScript 사용
- ESLint 및 Prettier 설정 준수
- 커밋 메시지는 Conventional Commits 형식: `feat:`, `fix:`, `docs:`

## 행동 강령

모든 기여자가 행동 강령을 준수할 것을 기대합니다. 모든 사람을 존중하고 포용적인 환경을 만들어 주세요.

## 관련 페이지

- 🏗️ [아키텍처](Architecture-ko) — 스킬 형식
- ❓ [FAQ](FAQ-ko) — 자주 묻는 질문
- 🗺️ [로드맵](Roadmap-ko) — 향후 계획

---

*[홈으로 돌아가기](Home-ko)*
