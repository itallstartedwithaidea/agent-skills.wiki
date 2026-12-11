[English](Getting-Started) | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | **[Русский](Getting-Started-ru)** | [한국어](Getting-Started-ko)

---

# Начало работы

## Требования

ИИ-агент, который читает файлы `SKILL.md`, например Claude Code, Cursor, Codex или Gemini CLI. Для способа с `npx` нужен также Node.js 18 или новее.

## Установка

### Claude Code

Добавьте этот репозиторий как marketplace и установите нужные наборы:

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

`ai-agent-engineering-skills`, `mythos-skills`, `software-dev-skills`, `security-skills`, или всё сразу: `all-skills`.

### Cursor, Codex, Gemini CLI и другие

Выполните команду в своём проекте. Она спросит, какие навыки и для каких агентов установить:

```bash
npx skills add itallstartedwithaidea/agent-skills
```

### Вручную

Скопируйте папки прямо в папку навыков вашего агента, на один уровень вложенности:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/*/* ~/.claude/skills/
```

## Проверка

Откройте новую сессию и попросите:

> Проверь мой аккаунт Google Ads и перечисли напрасные расходы.

## Обновление

```bash
npx skills update
```

```
/plugin marketplace update googleadsagent-skills
```

## Если навык не используется

Убедитесь, что каждый навык лежит в `<папка>/<имя>/SKILL.md`, и откройте новую сессию. Можно также назвать навык в запросе.

[Каталог навыков](Skills-Catalog-ru) · [Навыки Google Ads](Google-Ads-Skills-ru)
