---
name: goost-ae
description: "Правила AE-пайплайна goost-tools: Drive, AE/AME, финализация, локи. Загружай при работе с ae-packs/."
metadata:
  opencode/autoinvoke: true
---

# AE packs

Область `ae-packs/`. Пайплайн: Drive → импорт → Photoshop / YouTube covers → AE / FreqReact → AME → Drive.

## Назначение и границы

- Рабочие файлы и временные данные — в `Pipeline/`, вне репозитория.
- Python-код — в `ae-packs/`, Adobe JS/JSX — в `ae-packs/adobe/`, проверки — в `ae-packs/tests/`.
- Обычный запуск продолжает очередь с checkpoint, а не начинает заново.

## Компоненты

- `run.sh` — точка входа; `--list-only`, `--monitor-only`, `--watch`, `--stop`, `--finalize-only`.
- Слои пайплайна: `import_from_drive.py`, `pipeline_prepare.py`, `pipeline_checks.py`, `finalize.py`, `pack_delivery.py`, `cleanup_delivered.py`.
- Восстановление: `adobe_recovery.py`, `adobe_session.py`, `delivery_recovery.py`, `native_render_recovery.py`, `recovery_supervisor.py`.
- `ae-packs/adobe/` — ExtendScript и JS расширения; каждая генерация с постоянными Assets и Projects в Archive.

## Инварианты

- Остановка — на безопасном checkpoint, код выхода 130; Adobe остаётся запущенным.
- Повторный `--finalize-only` продолжает незавершённую финализацию, а не ломает её.
- AME получает до 20 AEP за сессию; перед следующей порцией — проверенные результаты и перезапуск простаивающего AME.
- MP4 удаляются только после свежей проверки Drive: id, имя, parent, MIME, MD5, размер.
- Ошибки архивирования не откатывают `Done` на Drive; повтор продолжает уборку.
- Хранение — 21 день после полной доставки; файл `KEEP` и ручные изменения защищают от удаления.
- Один runtime root и одна блокировка AE на прогон: второй писатель не запускается.

## Тесты

- `ae-packs/tests` — отдельный набор со своим runbook, запускать по путям.
- Логика JS/JSX — `node tests/test_*.js` с фейковым `CSInterface`.
- Полный прогон AE/AME — Validation, не unit-тест.

## Размер

- Новый шаг — отдельный модуль в `ae-packs/`, общие проверки не копировать.
- Ориентир: файл до 800 строк.

## Поиск по коду

- `ast-index symbol`, `usages`, `outline` по `ae-packs`.
- `rg` для id полей, имён шаблонов и строк ExtendScript.
