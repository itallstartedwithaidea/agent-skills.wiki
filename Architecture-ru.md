[English](Architecture) | [Français](Architecture-fr) | [Español](Architecture-es) | [中文](Architecture-zh) | [Nederlands](Architecture-nl) | **[Русский](Architecture-ru)** | [한국어](Architecture-ko)

---

# Архитектура — Как Работает Agent Skills™

> Техническое описание архитектуры, формата навыков и системных компонентов Agent Skills™.

## Архитектура Системы

![Архитектура Buddy Agent](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

### Обзор Компонентов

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

## Жизненный Цикл Агента

![Жизненный цикл агента](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/agent-lifecycle.png)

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

## Спецификация Формата Навыков

Каждый навык следует формату `SKILL.md`:

```markdown
# Название навыка

> Однострочное описание

## Когда использовать
Триггеры и сценарии использования

## Инструкции
Пошаговые инструкции для агента

## Примеры
Конкретные примеры ввода и вывода
```

### Обязательные Разделы

| Раздел | Назначение | Обязателен |
|--------|------------|------------|
| Заголовок (H1) | Название навыка | ✅ |
| Описание | Однострочный обзор | ✅ |
| Когда использовать | Условия активации | ✅ |
| Инструкции | Основная логика | ✅ |
| Примеры | Демонстрация использования | Рекомендуется |

## Мультимодельная Маршрутизация

![Мультимодельная маршрутизация](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

Маршрутизатор моделей автоматически выбирает лучшую модель на основе:

- **Сложность** — Простые задачи направляются к быстрым моделям, сложные — к мощным
- **Стоимость** — Оптимизация затрат на API для каждой задачи
- **Задержка** — Требования пользователя к скорости
- **Возможности** — Выбор модели на основе требуемых функций

## Архитектура MCP-сервера

MCP-сервер предоставляет навыки как инструменты через Model Context Protocol:

```typescript
interface SkillTool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
  execute(input: unknown): Promise<SkillResult>;
}
```

## Связанные Страницы

- 📖 [Справочник API](API-Reference-ru) — Полная документация API
- 📚 [Каталог навыков](Skills-Catalog-ru) — Все навыки
- 🤝 [Вклад в проект](Contributing-ru) — Добавление своих навыков

---

*Вернуться на [Главную](Home-ru)*
