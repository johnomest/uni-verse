---
name: goost-tools
description: "Правила ручных инструментов goost-tools: структура tools/, запуск, данные и тесты. Загружай при работе с tools/."
metadata:
  opencode/autoinvoke: true
---

# Ручные инструменты

Область `tools/`. CLI-скрипты по областям: каталоги, аналитика, обложки, файлы, пакеты, публикации, платформы.

## Назначение и границы

- Инструмент запускается человеком или LaunchAgent, а не импортируется ботом напрямую.
- Одна папка — одна область; общий код для области живёт рядом, а не в корне `tools/`.
- Сетевой или файловый побочный эффект — осознанный и явный, с понятным сообщением при отказе.

## Компоненты

- `tools/accounting/`, `tools/analytics/`, `tools/believe/`, `tools/browser/`, `tools/catalog/`, `tools/covers/`, `tools/documentation_site/`, `tools/file-management/`, `tools/manager_assistant/`, `tools/marketing/`, `tools/pack/`, `tools/playlist_cards/`, `tools/promo/`, `tools/publishing/`, `tools/telegram/`.
- `tools/browser/_browser/` — поддержка BandLink, обложек, лаунчера Chrome; не ручная точка входа.
- `tools/catalog/data/` — локальные CSV/XLSX, Git их не отслеживает.

## Инварианты

- Запуск — `.venv/bin/python`, не системный.
- Входные и выходные данные не коммитить: `tools/catalog/data/`, `outputs/`, `tmp/`, `.runtime/`.
- Секреты — `.secrets` и окружение; `.env` и локальные варианты в Git не попадают.
- Новый инструмент не дублирует `services/`: транспорт, документы и Telegram вызываются из сервисов.
- Побочные файлы — только в своей области или `outputs/`, не в корне репозитория.

## Тесты

- Общий набор: `.venv/bin/python -m pytest tests -q`.
- Вложенные: `tools/file-management/tests` — отдельно по пути; `ae-packs/tests` — своим runbook.
- Сеть и браузер — фейками; реальный прогон — Validation.

## Размер

- Новый инструмент — отдельный файл с `--help` и понятными аргументами.
- Ориентир: файл до 800 строк, функция до 100.

## Поиск по коду

- `ast-index symbol`, `usages`, `outline`, `explore` по `tools/<область>`.
- После смены ветки — `ast-index update`.
