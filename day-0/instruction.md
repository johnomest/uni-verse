# День 0 — что сделать до старта

Цель простая: к 21 декабря у тебя всё готово, чтобы сразу начать придумывать и собирать.

## 1. Проверь агента

Открой папку челленджа в своём агенте (opencode, Claude Code, Codex — что уже стоит). Напиши «привет» — должен ответить.

Нет агента — поставь [opencode](https://opencode.ai) и выбери бесплатную модель (например, big pickle).

## 2. Поставь git

Введи в терминале `git --version`. Если ругается:

- macOS: `xcode-select --install`
- Windows: [git-scm.com/download/win](https://git-scm.com/download/win)

## 3. Поставь gh и войди

Проверь `gh --version`. Если нет:

- macOS: `brew install gh` ([Homebrew](https://brew.sh))
- Windows: [cli.github.com](https://cli.github.com)

Потом `gh auth login` → GitHub.com → HTTPS. И `gh auth refresh -s repo`, чтобы агент мог создавать репозитории.

## 4. Заведи GitHub

Аккаунт на [github.com/signup](https://github.com/signup), включи двухфакторную аутентификацию. Логин и пароль запиши — они понадобятся.

## 5. Сделай пробный запуск

Открой `challenge-starter/index.html` двойным кликом. Скажи агенту: «прочитай AGENTS.md и поменяй заголовок на мой». Заголовок поменялся — всё работает.

---

Застрял — пиши в чат, не сиди один. **20 декабря** — catch-up: приходишь с проблемой, уходишь с рабочим окружением. Дедлайн — 21 декабря.
