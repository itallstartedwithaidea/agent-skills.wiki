[English](Getting-Started) | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | **[한국어](Getting-Started-ko)**

---

# 시작하기

## 요구 사항

Claude Code, Cursor, Codex, Gemini CLI처럼 `SKILL.md` 파일을 읽는 AI 에이전트가 필요합니다. `npx` 방식에는 Node.js 18 이상도 필요합니다.

## 설치

### Claude Code

이 저장소를 플러그인 마켓플레이스로 추가한 뒤 원하는 묶음을 설치하세요:

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

`ai-agent-engineering-skills`, `mythos-skills`, `software-dev-skills`, `security-skills`, 또는 전체: `all-skills`.

### Cursor, Codex, Gemini CLI 등

프로젝트에서 실행하세요. 설치할 스킬과 대상 에이전트를 묻습니다:

```bash
npx skills add itallstartedwithaidea/agent-skills
```

### 직접 복사

스킬 폴더를 에이전트의 스킬 폴더에 한 단계 깊이로 바로 복사하세요:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/*/* ~/.claude/skills/
```

## 사용해 보기

새 세션을 열고 요청하세요:

> 내 Google Ads 계정을 점검하고 낭비된 지출을 정리해 줘.

## 업데이트

```bash
npx skills update
```

```
/plugin marketplace update googleadsagent-skills
```

## 스킬이 사용되지 않을 때

각 스킬이 `<스킬 폴더>/<스킬 이름>/SKILL.md`에 있는지 확인하고 새 세션을 여세요. 요청에 스킬 이름을 직접 적어도 됩니다.

[스킬 카탈로그](Skills-Catalog-ko) · [Google Ads 스킬](Google-Ads-Skills-ko)
