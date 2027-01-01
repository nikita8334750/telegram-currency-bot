![Конвертер валют](docs/cover.svg)

# Конвертер валют

Telegram-бот для пересчёта валют и уведомлений об изменении курсов с резервными источниками данных.

[Исходный код](app/main.py) · [Скачать ZIP](https://github.com/nikita8334750/telegram-currency-bot/archive/refs/heads/main.zip) · [Каталог проектов](https://github.com/nikita8334750/project-lab)

[![CI](https://github.com/nikita8334750/telegram-currency-bot/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nikita8334750/telegram-currency-bot/actions/workflows/ci.yml) · [MIT](LICENSE) · [Релизы](https://github.com/nikita8334750/telegram-currency-bot/releases)

## Как это работает

```mermaid
flowchart LR
    A["Запрос"] --> B["снимок курсов в Redis"] --> C["пересчёт"] --> D["ответ"]
```

Для проверки отправьте `/convert 100 USD EUR`. Результат зависит от курса в последнем снимке. Состояние источников видно по команде `/status`.

## Что можно спросить у бота

| Команда | Результат |
| --- | --- |
| `/rate EUR USD` | Курс выбранной пары |
| `/convert 100 USD EUR` | Пересчёт суммы |
| `/watch USD EUR 2%` | Подписка на изменение курса |
| `/watchlist` | Активные уведомления |
| `/status` | Состояние источников данных |

## Локальный запуск

Создайте файл `.env` рядом с [docker-compose.yml](docker-compose.yml). Заполните значения своими данными и оставьте файл локально.

```dotenv
BOT_TOKEN=
PROVIDER_URL=
RATES_API_KEY=
ENABLE_HISTORY=false
```

Токен выдаёт [BotFather](https://t.me/BotFather). Для `PROVIDER_URL` укажите реальный адрес источника. [Основной адаптер](app/providers/near_real_time.py) передаёт параметр `base` и токен Bearer, а в ответе ожидает объект `rates` и поле `as_of` или `date`. Адрес на example.com в конфигурации служит примером.

```bash
docker compose up --build
```

Redis хранит снимки курсов. Для истории задайте `ENABLE_HISTORY=true` и `POSTGRES_DSN`, затем запустите `docker compose --profile history up --build`. Стандартная конфигурация рассчитана на локальную разработку.

## Дополнительные материалы

[Тесты](tests) · [Выбор поставщика](app/services/provider_manager.py) · [Переменные окружения](app/config.py)

Ветка [experiments/analytics](https://github.com/nikita8334750/telegram-currency-bot/tree/experiments/analytics) содержит экспериментальные модули аналитики, [docs/modules](https://github.com/nikita8334750/telegram-currency-bot/tree/docs/modules) — подробные описания компонентов. В [legacy/initial](https://github.com/nikita8334750/telegram-currency-bot/tree/legacy/initial) сохранена ранняя версия с синтаксической ошибкой в `handlers.py`. Для запуска используйте `main`.
