# KSC Adapter (Тестировалось на KSCL 17.0.0.3992)

REST API-фасад и веб-консоль поверх **Kaspersky Security Center OpenAPI (KLOAPI)**.

Оборачивает RPC-протокол KSC в удобный JSON/REST API: массовая выгрузку, поиск по маске, агрегированную статистику защиты и
интеграционные возможности (webhook, CSV, экспорт).

> Стек: **Python 3.11+ · FastAPI · Pydantic v2 · httpx (async)**. Без внешних БД и сборки фронтенда.

---

## Что умеет

- **Инвентаризация** — список хостов/групп с версией агента и антивируса, состоянием защиты,
  свежестью АВ-баз и ОС; drill-down по хосту (события, продукты, всё остальное должно работать, но не работает).
- **Поиск по маске** — `t-test-*`, `*web*`, `?` по имени/FQDN.
- **Выгрузка** — все хосты в CSV (фоновая задача с прогрессом) или текущая страница.
- **События и инциденты** — события по хосту, список/создание инцидентов. (инциденты непонятные, как будто от агентов, но суть неясна)
- **Задачи** — список, создание, запуск/остановка/отмена, статистика и история. (не тестировал на запись. Берутся через запрос api, выгружаются некорректно, надо править)
- **Управление** — теги, лицензии, политики. (теги не работают, хотя должны, лицензии и политики ОК - но не несут функционала)
- **Отчёты** — асинхронная генерация + скачивание готового файла. (надо править, видны шаблоны отчётов, не несут функционала)
- **Дашборд безопасности** — серверная статистика KSC: защищено/без АВ, уязвимости, (должны работать)
  критические события, свежесть баз (графики), распределение ОС.
- **Надёжность** — таймауты, ретраи с backoff, circuit breaker (только на сетевые сбои),
  идемпотентность мутаций, единый формат ошибок.
- **Наблюдаемость** — JSON-логи, Prometheus-метрики, trace/request-id, `/healthz` + `/readyz`. (не тестировалось адекватно)
- **Безопасность** — API-ключ (Bearer), секреты только из env, non-root контейнер. (всё хранится в переменных)

## Веб-консоль

Отдельная страница, раздаётся самим сервисом (`/` → `/ui/`), без npm-сборки.

- **Обзор** — сводка защиты, графики ОС и свежести баз, метрики.
- **Инвентарь** — хосты (детально), группы, поиск/фильтры, экспорт CSV, drill-down.
- **События** — инциденты; события конкретного хоста через его карточку.
- **Задачи / Управление / Отчёты** — соответствующие разделы.

## Быстрый старт

```bash
# 1. Установить
pip install -e .

# 2. Конфигурация (переименуйте и заполните)
cp .env.example .env
#   API_KEY=<ваш ключ> (сгенерить обязательно)
#   KSC_HOST=<адрес KSC>
#   KSC_USER=<пользователь KSC>
#   KSC_PASSWORD=<пароль>

# 3. Запустить
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Откройте:
- `http://127.0.0.1:8000/` — веб-консоль
- `http://127.0.0.1:8000/docs` — Swagger UI
- `http://127.0.0.1:8000/api/v1/healthz` — liveness

## Конфигурация

Все настройки — через переменные окружения (см. [.env.example](.env.example)):

| Переменная | Назначение |
|---|---|
| `API_KEY` | ключ доступа к фасаду (Bearer) |
| `KSC_HOST` / `KSC_PORT` / `KSC_SCHEME` | адрес KSC (по умолчанию порт `13299`) |
| `KSC_AUTH_MODE` | `basic` / `token` / `web_token` / `gateway` / `ntlm` |
| `KSC_USER` / `KSC_PASSWORD` / `KSC_TOKEN` | учётные данные/токен |
| `KSC_VSERVER` | виртуальный сервер (мультитенантность) |
| `KSC_VERIFY_TLS` / `KSC_CA_BUNDLE` | проверка TLS |
| `KSC_TIMEOUT` / `KSC_MAX_RETRIES` / backoff / circuit | устойчивость |
| `IDEMPOTENCY_TTL` | TTL идемпотентности |
| `WEBHOOK_URLS` / `WEBHOOK_SECRET` | исходящие вебхуки |

## API (кратко)

Базовый путь `/api/v1`, аутентификация `Authorization: Bearer <API_KEY>`, мутации принимают
`Idempotency-Key`. Полная спецификация: [openapi.json](openapi.json) (также `/openapi.json`, `/docs`).

| Метод/путь | Назначение |
|---|---|
| `GET /inventory/hosts/detailed` | список хостов с версией АВ/агента, защитой, базами, ОС (`search`, `status`) |
| `GET /inventory/stats` | сводка: всего/защищено/без защиты + распределение ОС |
| `GET /inventory/security` | серверная статистика безопасности (уязвимости, критические события и т.д.) |
| `GET /inventory/hosts/{id}/events` · `/products` · `/software` · `/patches` | drill-down по хосту |
| `POST /inventory/exports` → `GET /inventory/exports/{job}/download` | выгрузка всех хостов в CSV |
| `GET /incidents` · `POST/PATCH/DELETE /incidents[/{id}]` | инциденты |
| `GET/POST /tasks` · `POST /tasks/{id}/run\|cancel` · `…/statistics` · `…/history` | задачи |
| `GET /management/licenses` · `/tag-rules` · `/policies` | лицензии/теги/политики |
| `POST /reports/{id}/generate` → `GET /reports/jobs/{id}/download` | отчёты |

## Архитектура

```
Consumers ─▶ API (FastAPI: controllers / DTO / auth / DI)
                  │  AppError / DTO
             Service (use-cases · idempotency · webhooks)
                  │                        │ outbound
             Adapter (mapping + error)    Integration (WebhookDispatcher HMAC)
                  │
             Vendor client (async httpx KLOAPI + retry / circuit breaker)
                  │ HTTPS RPC
        Kaspersky Security Center
```

Слои изолированы: контроллер не знает про vendor-протокол, wire-формат KLOAPI инкапсулирован
только в vendor-клиенте. Подробнее — в комментариях к коду.

## Тесты

```bash
python -m unittest discover -s tests -t . -v
# или, если установлен pytest:  pytest
```

- **unit** — wire-формат параметров, маппинг ошибок, идемпотентность, backoff/circuit breaker, поиск.
- **integration** — адаптеры и API против фейкового KSC (`httpx.MockTransport`).

## Docker

Не тестировалось

## Авторы

- **DeepSeek** (AI-ассистент) — соавтор и разработчик. Подробнее: [AUTHORS.md](AUTHORS.md).
