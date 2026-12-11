---
name: goost-launchd
description: "Правила LaunchAgent goost-tools: plist, установка, перезапуск, блокировки. Загружай при правке services/launchd/."
metadata:
  opencode/autoinvoke: true
---

# LaunchAgent

Область `services/launchd/`. Расписания и фоновые сервисы macOS: бот, аналитика, документы, AE, covers, cover-мониторинг.

## Назначение и границы

- Один plist — одна задача с меткой `com.goost.*` или `com.<домен>.*`.
- `plist` — конфигурация, а не код: логика живёт в Python-точке входа.
- Рабочий сервер — macOS. Windows-автозапуска нет.

## Компоненты

- `services/launchd/*.plist` — определения задач.
- `ProgramArguments` — `.venv/bin/python` и модуль, например `-m services.telegram`.
- `WorkingDirectory` — корень репозитория.
- `EnvironmentVariables` — `PATH`, `PYTHONIOENCODING=utf-8`, `PYTHONUNBUFFERED=1`.

## Инварианты

- `launchctl` и правка plist — только после явного разрешения пользователя с названием label.
- Установка: `launchctl bootout "gui/$(id -u)" <plist>`, затем `launchctl bootstrap "gui/$(id -u)" <plist>`.
- Проверка: `launchctl print "gui/$(id -u)/<Label>"`, перезапуск — `launchctl kickstart -k`.
- Один писатель на ресурс: задачи с общими файлами держат lock, а не надеются на расписание.
- Плановая остановка и продолжение — через checkpoint, а не с нуля.
- Секреты — из `.secrets/.env`, в plist не вписывать.

## Тесты

- `.venv/bin/python -m pytest tests -q` для точек входа и лаунчеров.
- Реальный запуск задачи — Validation через `launchctl print`, а не по факту «команда не упала».

## Размер

- Новый plist — минимальный набор ключей; общие переменные не копировать без нужды.

## Поиск по коду

- `rg 'com.goost' services/launchd` для меток, `ast-index` — для Python-точек входа.
