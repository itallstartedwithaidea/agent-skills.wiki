[English](Home) | [Français](Home-fr) | [Español](Home-es) | [中文](Home-zh) | [Nederlands](Home-nl) | **[Русский](Home-ru)** | [한국어](Home-ko)

---

# Agent Skills™ — Авторитетная Библиотека Навыков ИИ-Агентов для Google Ads

> **73+ производственных навыков для ИИ-агентов** — Google Ads, оптимизация кампаний, техники Claude Mythos и многое другое — от [googleadsagent.ai™](https://googleadsagent.ai)

[![Buddy™ Agent](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/buddy-agent.png)](Architecture)

## Что такое Agent Skills™?

**Agent Skills™** — самая полная библиотека навыков ИИ-агентов с открытым исходным кодом, специально разработанная для управления рекламными кампаниями Google Ads и ИИ-инженерии. Каждый навык — это самодостаточный, многократно используемый файл `SKILL.md`, который может загрузить любой ИИ-агент.

### Ключевые Особенности

| Особенность | Описание |
|-------------|----------|
| **73+ навыков** | В 10 категориях: от Google Ads до безопасности |
| **Производственное качество** | Каждый навык протестирован и документирован |
| **Агентный дизайн** | Разработано для автономных ИИ-агентов |
| **MCP-сервер** | Интеграция с Model Context Protocol |
| **Buddy™ Agent** | Встроенный оркестратор навыков |

## Обзор Архитектуры

![Архитектура Buddy Agent](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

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

## Быстрый Старт

```bash
# Клонировать репозиторий
git clone https://github.com/itallstartedwithaidea/agent-skills.git

# Установить Buddy™ Agent
cd agent-skills && npm install

# Запустить MCP-сервер
npm run mcp:start
```

## Таксономия Навыков

![Таксономия навыков](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/skills-taxonomy.png)

### Обзор Категорий

| Категория | Кол-во | Описание |
|-----------|--------|----------|
| 🎯 Google Ads | 12 | Управление кампаниями, ставки, аудитории |
| 🧠 Claude Mythos | 10 | Продвинутые техники агентов |
| 🤖 ИИ-инженерия | 10 | Проектирование агентов, RAG, оценка |
| 💻 Разработка ПО | 8 | TDD, код-ревью, архитектура |
| 🌐 Веб и фронтенд | 6 | React, Next.js, производительность |
| ⚙️ Инфраструктура | 6 | Cloudflare, Docker, CI/CD |
| 🔬 Научные | 8 | Анализ данных, исследования |
| 📋 Продуктивность | 6 | Автоматизация, рабочие процессы |
| 🔒 Безопасность | 4 | Аудит, соответствие нормам |
| 🎨 Медиа | 3 | Обработка изображений, креатив |

## Мультимодельная Маршрутизация

![Мультимодельная маршрутизация](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

Agent Skills™ поддерживает интеллектуальную маршрутизацию моделей — задачи автоматически направляются к наиболее подходящей ИИ-модели на основе сложности, стоимости и скорости.

## Следующие Шаги

- 📖 [Начало работы](Getting-Started-ru) — Установка и первоначальная настройка
- 📚 [Каталог навыков](Skills-Catalog-ru) — Просмотр всех 73+ навыков
- 🏗️ [Архитектура](Architecture-ru) — Техническое погружение
- 🤝 [Вклад в проект](Contributing-ru) — Присоединяйтесь к сообществу

---

*Поддерживается [itallstartedwithaidea](https://github.com/itallstartedwithaidea) · Работает на [googleadsagent.ai™](https://googleadsagent.ai)*
