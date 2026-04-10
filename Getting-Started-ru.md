[English](Getting-Started) | [Français](Getting-Started-fr) | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | **[Русский](Getting-Started-ru)** | [한국어](Getting-Started-ko)

---

# Начало Работы с Agent Skills™

> Узнайте, как установить, настроить и запустить первые навыки ИИ-агента.

## Требования

| Требование | Версия | Назначение |
|------------|--------|------------|
| Node.js | ≥ 18.0 | Среда выполнения |
| npm/pnpm | ≥ 9.0 | Менеджер пакетов |
| Git | ≥ 2.40 | Контроль версий |
| API-ключ ИИ-провайдера | — | Claude, OpenAI или Gemini |

## Установка

```bash
# Шаг 1: Клонировать репозиторий
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills

# Шаг 2: Установить зависимости
npm install

# Шаг 3: Настроить переменные окружения
cp .env.example .env
# Отредактируйте .env, указав ваши API-ключи
```

## Быстрый Старт

### Вариант А: Как MCP-сервер

```bash
npm run mcp:start
```

Добавьте в ваш `mcp_config.json`:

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

### Вариант Б: Прямое использование в Cursor

Скопируйте нужные файлы `SKILL.md` в папку `.cursor/skills/`:

```bash
cp skills/google-ads/*.md ~/.cursor/skills/
```

## Загрузка Первого Навыка

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant A as ИИ-агент
    participant S as Загрузчик навыков
    participant SK as SKILL.md

    U->>A: "Оптимизируй мою кампанию Google Ads"
    A->>S: loadSkill("google-ads-optimizer")
    S->>SK: Чтение SKILL.md
    SK-->>A: Инструкции + контекст
    A-->>U: Оптимизированный план кампании
```

## Структура Проекта

```
agent-skills/
├── skills/           # Все файлы SKILL.md
│   ├── google-ads/   # Навыки Google Ads (12)
│   ├── claude-mythos/# Техники Claude Mythos (10)
│   └── ...           # Остальные категории
├── src/              # Исходный код
│   ├── mcp-server.ts # Реализация MCP-сервера
│   └── buddy/        # Buddy™ Agent
├── tests/            # Тестовые файлы
└── docs/             # Документация
```

## Следующие Шаги

- 📚 [Каталог навыков](Skills-Catalog-ru) — Все доступные навыки
- 🏗️ [Архитектура](Architecture-ru) — Как это работает
- 📖 [Справочник API](API-Reference-ru) — Полная документация API

---

*Вернуться на [Главную](Home-ru)*
