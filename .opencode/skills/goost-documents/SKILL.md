---
name: goost-documents
description: "Правила генерации, подписания и архива документов goost-tools. Загружай при правке services/documents/."
metadata:
  opencode/autoinvoke: true
---

# Документы

Область `services/documents/`. Акты и договоры: генерация из Google Docs, подписание, статус, архив, перенос. Каждый глагол — отдельный CLI.

## Назначение и границы

- Цепочка: `generate_*` → `send_*` → `status_*` → `archive_*`; `move_act` переносит готовый акт.
- Источники — Google Docs/Drive, SignatureAPI, Airtable; локальные очереди — вью Airtable.
- Регенерация уже отправленного документа запрещена.

## Компоненты

- `generate_act.py`, `generate_contract.py`, `send_act.py`, `send_contract.py`, `status_act.py`, `status_contract.py`, `archive_act.py`, `archive_contract.py`.
- `services/documents/_documents/` — общая логика: `generation_common.py`, `signing.py`, `signature_api.py`, `participants.py`, `pending_send.py`, `act_documents.py`, `command_result.py`.
- `migrate_legacy_acts.py` — исторические акты; `move_act.py` — перенос готового акта на другой релиз.

## Инварианты

- Команда печатает JSON и `document_summary`; при `failed > 0` — `SystemExit(1)`. Частичное выполнение не даёт код 0.
- В сообщение попадают только контролируемые категории; сырые ответы провайдера и PII не выносятся.
- В одном документе от 1 до 10 подписантов, включая лейбл.
- Отправка идемпотентна: повтор не создаёт второй конверт.
- Данные меняются во время обработки — остановиться, а не продолжать частично.
- Секреты Google/SignatureAPI — только из окружения и `.secrets`, не из кода.

## Тесты

- `.venv/bin/python -m pytest tests -q` (`test_generate_contract.py`, `test_send_contract.py`, `test_release_participants.py`, `test_move_act.py`).
- Google и SignatureAPI — фейковыми транспортами; реальная отправка — Validation.

## Размер

- Новый глагол — свой файл-обёртка и общая логика в `services/documents/_documents/`.
- Ориентир: файл до 800 строк, функция до 100.

## Поиск по коду

- `ast-index symbol`, `usages`, `callers`, `outline` по `services/documents`.
- `rg` — для точных строк шаблонов и текстов документов.
