[English](Google-Ads-Skills) | [Français](Google-Ads-Skills-fr) | [Español](Google-Ads-Skills-es) | [中文](Google-Ads-Skills-zh) | [Nederlands](Google-Ads-Skills-nl) | **[Русский](Google-Ads-Skills-ru)** | [한국어](Google-Ads-Skills-ko)

---

# Навыки Google Ads — Управление Кампаниями с ИИ

> 12 специализированных навыков для управления, оптимизации и анализа рекламных кампаний Google Ads с помощью ИИ-агентов.

[![Audit Engine](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/audit-engine.png)](Skills-Catalog-ru)

## Обзор

Навыки Google Ads составляют основу Agent Skills™. Каждый навык предназначен для автоматизации и оптимизации конкретного аспекта управления кампаниями Google Ads.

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

## Подробное Описание Навыков

### Campaign Architect
Проектирование и построение полных структур кампаний на основе бизнес-целей.

**Возможности:**
- Генерация структуры кампании на основе целей
- Организация групп объявлений и ключевых слов
- Рекомендации по стратегиям ставок
- Распределение бюджета по кампаниям

### Bid Optimizer
Автоматизированные стратегии ставок на основе данных о производительности и целей.

**Поддерживаемые стратегии:**
- Целевая CPA (стоимость привлечения)
- Целевой ROAS (рентабельность рекламных расходов)
- Максимум конверсий
- Максимум кликов

### Audience Sculptor
Продвинутая сегментация и таргетинг аудитории для Google Ads.

**Функции:**
- Создание пользовательских аудиторий
- Генерация похожих аудиторий
- Управление списками ремаркетинга
- Оптимизация демографического таргетинга

### Audit Engine
Полный аудит аккаунта с приоритизированными рекомендациями.

**Области аудита:**
- Структура и организация аккаунта
- Качество и релевантность ключевых слов
- Эффективность объявлений
- Распределение и эффективность бюджета
- Отслеживание конверсий и атрибуция

## Использование

```bash
# Запустить аудит
buddy run audit-engine --account-id=123-456-7890

# Оптимизировать кампанию
buddy run bid-optimizer --campaign-id=98765 --target=CPA --value=25
```

## Связанные Страницы

- 📚 [Каталог навыков](Skills-Catalog-ru) — Все категории
- 🧠 [Claude Mythos](Claude-Mythos-ru) — Продвинутые техники
- 🏗️ [Архитектура](Architecture-ru) — Технические детали

---

*Вернуться на [Главную](Home-ru)*
