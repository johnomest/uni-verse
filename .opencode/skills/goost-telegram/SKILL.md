---
name: goost-telegram
description: "Правила Telegram-бота goost-tools: aiogram, роутеры, jobs, доступ и инварианты. Загружай при правке services/telegram/."
metadata:
  opencode/autoinvoke: true
---

# Telegram-бот

Область `services/telegram/`. Бот на aiogram: коды площадок, обложки, документы, задачи Plane, запуск скриптов. Точка входа — `python -m services.telegram`.

## Назначение и границы

- Бот принимает ссылки `album` и `track` и возвращает коды, обложки и статусы.
- Опасные команды — только личный чат или чат из `TELEGRAM_COMMAND_CHAT_IDS`.
- Долгие операции идут jobs, а не внутри обработчика.

## Компоненты

- `app.py` — `Dispatcher`, регистрация роутеров и меню команд.
- `services/telegram/bot_app/routers/` — обработчики по командам.
- `services.py`, `script_runner.py` — запуск внешних скриптов и доменные операции.
- `storage.py`, `locking.py` — SQLite-состояние и блокировки ресурсов.
- `redaction.py`, `errors.py`, `error_handling.py` — скрытие секретов и разбор ошибок.
- `formatting.py` — тексты ответов и allowlist доменов для ссылок.
- `plane.py`, `plane_monitor.py`, `recurring_handlers.py` — интеграция с Plane.
- `knowledge.py`, `assistant_context.py`, `deepseek.py` — ответы по проекту.

## Инварианты

- Обработка ссылок — только для пользователей из allowlist.
- BandLink принимается только с `band.link`, `bnd.lc`, `muz.lc`, `blgr.lc`; alias — один сегмент `[A-Za-z0-9_-]`.
- Одновременно не более одной job на группу ресурсов.
- Уведомление отправляется только после сохранения статуса `succeeded`.
- Секреты и токены не попадают в ответы и логи: использовать `redaction.py`.
- Новый домен в тексте — только через `formatting.py`, не строкой в обработчике.

## Тесты

- Модульные: `.venv/bin/python -m pytest tests -q` (файлы `test_telegram_*`, `test_job_runner.py`).
- Внешние API — фейками, без реальной отправки.
- Поведение бота на живой сессии — Validation, не unit-тест.

## Размер

- Новый роутер — отдельный файл; обработчик не смешивать с доменной логикой.
- Ориентир: файл до 800 строк, функция до 100.

## Поиск по коду

- `ast-index symbol`, `usages`, `callers`, `outline` по `services/telegram`.
- После смены ветки — `ast-index update`.
