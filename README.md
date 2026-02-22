# therapy-bot (Stub)

Минимальный Telegram-бот (stub) для multi-service Docker stack.
Нужен для демонстрации control-plane: запуск, рестарт, логи, отдельные env и SQLite per service.

## Назначение
- демонстрация простого бота в составе стека
- проверка управления через `admin-bot` (services/restart/logs)
- проверка volume-хранилища SQLite

## Минимальный функционал
- `/start` — отвечает сообщением `therapy-bot stub online ✅`
- пишет событие `/start` в SQLite

## SQLite хранилище
База данных хранится в volume и доступна в контейнере по пути:
- `/data/app.db`

## Переменные окружения
- `TELEGRAM_TOKEN` — токен Telegram-бота
- `OPENAI_API_KEY` — отдельный ключ OpenAI (требование этапа; в stub-е пока не используется функционально)
- `DB_PATH` — путь к SQLite (по умолчанию `/data/app.db`)

Пример:
```env
TELEGRAM_TOKEN=123456:ABC...
OPENAI_API_KEY=sk-...
DB_PATH=/data/app.db
Пример запуска через Docker Compose

Обычно запускается как часть общего docker-compose стека.

Пример фрагмента compose:

therapy-bot:
  container_name: therapy-bot
  build: /opt/bots-stack/repos/therapy-bot
  env_file:
    - /opt/bots-stack/env/therapy-bot.env
  volumes:
    - /opt/bots-stack/data/therapy:/data
  networks:
    - bots_net
  restart: unless-stopped
План дальнейшего развития

добавить команды кроме /start (MVP)

подключить OpenAI (реальный функционал)

хранить историю/сессии пользователя в SQLite

добавить health-check/метрики
