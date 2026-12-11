# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the application
```bash
python run.py
```
Launches Dash application on http://localhost:8050. Port/debug mode configurable via `PORT` and `DEBUG` environment variables.

### Running tests
```bash
pytest                          # Run all tests
pytest tests/test_models.py     # Run specific test file
pytest -v                       # Verbose output
pytest --cov                    # With coverage report
```

### Code quality
```bash
black app/                      # Format code
flake8 app/                     # Lint code
```

**Flake8 priority**: F-category (errors) → E-category (PEP8) → W-category (warnings)

### Database operations
Database initialization happens automatically on app startup via `init_database()` in `app/models/database.py`.

SQLite database location: `data/finfocus.db` (created automatically)

## Architecture Overview

### Application Structure
**Multi-page Dash application** with modular component architecture:

- **`app/main.py`**: Dash app initialization, URL routing, page layout orchestration
- **`app/models/database.py`**: SQLAlchemy ORM models (User, Transaction, Goal, GoalContribution)
- **`app/components/`**: Reusable UI components (dashboard.py, nav_rail.py, calendar.py, goals.py, etc.)
- **`app/services/`**: Business logic and data processing — 17 сервисов (TransactionService, GoalService, CalendarService, RecurringService, DashboardService, AllocationService, RedistributionService, CategoryService, ReconciliationService, AnalyticsService, BudgetReservationService, CushionService, OnboardingService, WishlistService, PurchaseRecommendationService, MoneyLayersService, DashboardPanelService)
- **`app/assets/`**: Static files (CSS, images)

### Data Model
Core domain entities with SQLAlchemy ORM:

- **User**: Basic user profile with relationships to transactions and goals
- **Transaction**: Financial operations (income/expense/transfer) with date-based tracking
  - Supports recurring transactions (`is_recurring`, `recurring_period`)
- **Goal**: Savings targets with progress tracking and priority system
  - Calculated properties: `progress_percentage`, `is_completed`
- **GoalContribution**: Individual contributions toward goals

### Routing System
URL-based page routing in `app/main.py`:
- `/` or `/dashboard` → Дашборд-«щиток»: шапка «Свободно сегодня» + график полос + карточки-двери (навигация; полоски-меню на дашборде нет)
- `/calendar` → Кассовый календарь
- `/goals` → Цели накопления и финансовая подушка
- `/transactions` → Список операций
- `/analytics` → Аналитика по категориям

Routing handled by `display_page()` callback responding to URL pathname changes.

Навигация на не-дашборд экранах — полоска-меню 60px (`app/components/nav_rail.py`,
протокол 0031): чистая функция без колбэков, рендерится слот-колбэком
`render_nav_rail_slot`; на дашборде слот пуст, колонку схлопывает CSS `:empty`.
Прежний `sidebar.py` сохранён как файл-надгробие с константой
`ADDITIONAL_NAV_ITEMS` под будущие маршруты `/settings` и `/help`.

### UI Framework
**Dash + Bootstrap** stack:
- Dash Bootstrap Components (dbc) for layout/styling
- Plotly for interactive charts (stacked layers bars, donut charts)
- Bootstrap icons for UI elements
- Custom CSS for brand theming (green/white palette)

## Development Workflow

Порядок работы — протоколы (`/spec-prep` → … → `/protocol-cleanup`), ведение документов — глобальный `CLAUDE.md`; здесь только правила проекта.

### Code Standards
- **Python 3.12** with type annotations required
- **Docstrings in Russian** for functions/classes
- **No global variables**, no secrets in code
- **Minimal changes**: preserve behavior, review diffs before writing

### Git Workflow
- Branches: `feature/...`, `bugfix/...`, `hotfix/...`
- Commits: `type: short_description` (e.g., `feat: add user resolver`)

## 🔒 Безопасность

**НИКОГДА!** Не публиковать данные содержащие логины, пароли, ключи и токены никуда! Не отправлять в GIT либо любой другой сервер.

**Файлы в .gitignore**:
- `.env` - настройки окружения (DATABASE_URL, DEBUG, PORT)
- `*.log` - логи
- `__pycache__/`, `.pytest_cache/` - временные файлы

---

## Стандарты разработки 
- Ветки: feature/..., bugfix/..., hotfix/...  
- Коммиты: «тип: краткое_описание» (например, feat: add user resolver)  
- Секреты не хранить в коде. Не использовать глобальные переменные.  

---

## 🔧 Дополнительные ресурсы

### Документация проекта

| Файл | Назначение |
|------|-----------|
| `.obsidian-docs/ROADMAP.md` | План и открытые вопросы |
| `.obsidian-docs/knowledge-bank/` | Справочник по коду |
| `.obsidian-docs/adr/` | Architecture Decision Records |
| `.obsidian-docs/reports/epics/`, `reports/notes/feature_progress.md`, `reports/DELEGATION_GUIDE.md` | Архив старого порядка работы (эпики, батчи) — не ведётся |
