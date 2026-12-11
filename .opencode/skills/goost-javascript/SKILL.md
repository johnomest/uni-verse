---
name: goost-javascript
description: "Правила JavaScript в goost-tools: Airtable, ExtendScript, браузер, расширение и Node-тесты. Загружай при написании или ревью .js/.mjs/.jsx."
metadata:
  opencode/autoinvoke: true
---

# JavaScript

Обязательные правила при написании и ревью JavaScript. В проекте несколько разных сред, и диалект задаёт среда, а не вкус.

## Среды

- **Airtable Automation** — `integrations/scripts/airtable/`. Современный JS: `const`, `async`, `??`. Входы через `input.config()`, таблицы и поля по id `tbl...`/`fld...`.
- **Adobe ExtendScript** — `.jsx` в `ae-packs/adobe/`, `integrations/scripts/photoshop`, `integrations/scripts/after-effects`. Это ES3: только `var` и `function`, без `const/let`, стрелок, шаблонных строк, `??` и `async`. Запускается только через Python-пайплайн под его блокировкой.
- **Браузер** — `tools/playlist_cards/web/`: IIFE, `'use strict'`, ES2015+. Рендер проверяется в браузере на этапе Validation, а не здесь.
- **Chrome extension** — `extensions/plane-celebrations/`: manifest v3, `minimum_chrome_version` 111, content scripts.
- **Node** — `tests/*.js`, `check.mjs`: `node:assert/strict`, `vm`, без внешних зависимостей.

## Язык

- Современный синтаксис только там, где его понимает среда. В ExtendScript он ломает скрипт молча.
- `==` не использовать; исключение — сравнение с `null`/`undefined` (`x == null`).
- Ошибки — `throw new Error("...")` с понятным текстом; не глотать `catch`.
- Токены и секреты в скрипты не писать; конфиг — через входы Airtable или `config.js`.
- `eval` не использовать; в ExtendScript вызов через `CSInterface.evalScript`.

## Совместимость и версии

- Airtable: `base.getTable`, `selectRecordsAsync`, `record.getCellValue`; id не менять без миграции.
- ExtendScript: цель — среда Adobe, а не Node; проверка — реальный запуск через пайплайн, не `node`.
- Расширение: manifest v3, права минимальные (`storage` по умолчанию).
- `package.json` — только runtime браузера, без bundler и сборки. Новая зависимость — только если без неё нельзя.

## Стиль

- Отступы, кавычки и точка с запятой — как в соседнем файле области; в одном файле не смешивать.
- Браузерный код оборачивать в IIFE с `'use strict'`.
- Публичные функции рендера и API выносить на `window` явно, а не случайной утечкой.

## Тесты

- Node-тесты запускать файлом: `node tests/test_airtable_ae_pagination.js`, `node tools/playlist_cards/web/check.mjs`.
- Внешние среды подменять через `vm` и фейковый контекст (`base`, `document`, `CSInterface`), а не реальными вызовами.
- Структурные проверки — `check.mjs`; фактическое поведение в браузере — Validation.

## Размер

- Ориентир для нового файла — до 800 строк, функции — до 100. Крупные существующие файлы не резать без отдельной задачи.

## Поиск по коду

- `ast-index symbol`, `usages`, `outline`; для ExtendScript и встроенных сниппетов — `rg`.
- После смены ветки — `ast-index update` один раз на задачу.
