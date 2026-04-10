[English](API-Reference) | [Français](API-Reference-fr) | [Español](API-Reference-es) | [中文](API-Reference-zh) | [Nederlands](API-Reference-nl) | **[Русский](API-Reference-ru)** | [한국어](API-Reference-ko)

---

# Справочник API — Buddy™ Агент и MCP Сервер

> Полная документация API для Buddy™ Agent, MCP-сервера и CLI-интерфейса.

## API MCP-сервера

### Получение Навыков

```typescript
// Список всех доступных навыков
GET /skills
Response: {
  skills: Skill[];
  total: number;
  categories: string[];
}
```

### Выполнение Навыка

```typescript
// Выполнить конкретный навык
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

### API Buddy™ Agent

```typescript
// Инициализация Buddy Agent
const buddy = new BuddyAgent({
  apiKey: process.env.API_KEY,
  model: "claude-sonnet",
  skills: ["google-ads/*", "claude-mythos/*"],
});

// Выполнение задачи
const result = await buddy.run({
  task: "Оптимизируй мою кампанию Google Ads",
  context: { accountId: "123-456-7890" },
});
```

## Команды CLI

| Команда | Описание |
|---------|----------|
| `buddy run <skill>` | Выполнить навык |
| `buddy list` | Показать доступные навыки |
| `buddy search <query>` | Поиск навыков |
| `buddy audit <account>` | Аудит аккаунта Google Ads |
| `buddy config` | Управление конфигурацией |
| `buddy mcp:start` | Запустить MCP-сервер |

## Конфигурация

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

## Обработка Ошибок

| Код ошибки | Описание | Решение |
|------------|----------|---------|
| `SKILL_NOT_FOUND` | Навык не найден | Проверьте название |
| `AUTH_FAILED` | Ошибка аутентификации | Проверьте API-ключ |
| `RATE_LIMITED` | Превышен лимит запросов | Подождите |
| `EXECUTION_TIMEOUT` | Превышено время выполнения | Увеличьте таймаут |

## Связанные Страницы

- 🏗️ [Архитектура](Architecture-ru) — Проектирование системы
- 📖 [Начало работы](Getting-Started-ru) — Установка
- ❓ [ЧаВо](FAQ-ru) — Часто задаваемые вопросы

---

*Вернуться на [Главную](Home-ru)*
