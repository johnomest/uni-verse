---
name: goost-airtable
description: "Правила Airtable в goost-tools: зеркала автоматизаций, build, транспорт и лимиты. Загружай при работе с integrations/scripts/airtable/."
metadata:
  opencode/autoinvoke: true
---

# Airtable

Область `integrations/scripts/airtable/` и транспорт `services/airtable_transport.py`. Автоматизации хранятся как JS-зеркало конфигурации, а не только в облаке.

## Назначение и границы

- `integrations/scripts/airtable/goost-music/` — автоматизации основной базы; `integrations/scripts/airtable/marketing/` — маркетинг.
- База и схема — источник истины для полей; экспорт автоматизаций — источник для JS.
- Схема и доки — `documentation/airtable/`.

## Компоненты

- `*.js` — код шага `customScript`; в верхнем комментарии триггер, параметры и входы.
- `*.automation.json` — полная конфигурация; в `inputs.script` ссылка `{"$file": "имя.js"}`.
- `build.py` — сборка аргументов `update_automation` и проверка полноты (`--check`).
- `inventory.json`, `migration-receipt.json` — учёт и итог миграций.
- `services/airtable_transport.py` — общий HTTP-транспорт.

## Инварианты

- Правка `*.js` и `*.automation.json` — вместе; одно без другого расходится с облаком.
- После изменения триггера обновить поясняющий комментарий с названиями полей.
- Перед `update_automation` перечитать автоматизацию через `get_automation` и сравнить с локальной.
- `update_automation` заменяет весь черновик: payload проверять целиком.
- Id таблиц `tbl...` и полей `fld...` не менять без миграции.
- Транспорт: 4 запроса/с, 3 попытки, `Retry-After` для 429, таймауты 5/30 с. Не писать свой HTTP-клиент.
- Частичный успех не считается успехом: ошибки видны, код не 0.

## Тесты

- `python integrations/scripts/airtable/build.py --check` — полнота зеркала.
- `node --test tests/test_campaign_candidate.js` и другие `tests/test_*.js` — логика JS-шагов.
- Реальная публикация автоматизации — вручную через MCP и сверка после, не из теста.

## Размер

- Один файл — одна автоматизация; общий код не копировать между шагами.
- Ориентир: файл до 800 строк.

## Поиск по коду

- `rg` по `integrations/scripts/airtable` для id полей и триггеров.
- `ast-index` для Python-сборщика и транспорта.
