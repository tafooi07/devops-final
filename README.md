# DevOps Final Project

## Описание

Node.js-приложение с Docker Compose, CI/CD и мониторингом через Prometheus и Grafana.

Проект выполнен как итоговая контрольная точка (КТ 4) по дисциплине «DevOps»: приложение упаковано в Docker-образ, вместе с ним через Docker Compose запускаются Prometheus и Grafana, GitHub Actions автоматически проверяет код и публикует образ в GitHub Container Registry (GHCR).

## Стек технологий

- Node.js 20
- Express
- prom-client
- Docker
- Docker Compose
- GitHub Actions
- GitHub Container Registry
- Prometheus
- Grafana

## Маршруты

- GET / — имя проекта (`DevOps Final Project`)
- GET /health — статус приложения (JSON `{"status":"ok"}`)
- GET /metrics — метрики Prometheus (prom-client)

## Структура проекта

```
devops-final/
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml        # workflow: jobs lint, test, build-and-push
│
├── app/
│   ├── src/
│   │   ├── app.js           # createApp() + маршруты /, /health, /metrics
│   │   └── server.js        # запуск сервера (app.listen)
│   ├── tests/
│   │   ├── app.test.js      # тесты маршрутов через Supertest
│   │   └── postgres.test.js # тест подключения к PostgreSQL
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── eslint.config.cjs
│   ├── package.json
│   └── package-lock.json
│
├── prometheus/
│   ├── Dockerfile           # официальный образ + встроенный prometheus.yml
│   └── prometheus.yml       # scrape-конфигурация (target app:3000)
│
├── evidence/                # скриншоты выполнения контрольной работы
├── docker-compose.yml       # сервисы app, prometheus, grafana
├── .gitignore
└── README.md
```

## Локальный запуск

1. Проверить конфигурацию Compose: `docker compose config --quiet`
2. Запустить стек: `docker compose up -d --build`
3. Открыть адреса:
   - приложение — http://localhost:3000
   - Prometheus — http://localhost:9090 (Targets: http://localhost:9090/targets)
   - Grafana — http://localhost:3001 (admin / admin)

Локальные проверки приложения (без Docker):

```bash
cd app
npm ci
npm run lint
npm test
```

## CI/CD

Workflow `.github/workflows/ci-cd.yml` (name: DevOps Final CI/CD) содержит ровно три jobs:

| Job | Когда запускается | Что выполняет |
|---|---|---|
| lint | push и pull_request в main/develop | Node.js 20, `npm ci`, ESLint |
| test | после успешного lint (needs: lint) | PostgreSQL 16-alpine (service, health check через pg_isready), `npm test` |
| build-and-push | только push в main после успешного test | сборка образа из ./app и публикация в GHCR |

Публикация выполняется только при push в main: job build-and-push собирает Docker-образ и публикует его в GHCR (`ghcr.io/<владелец>/devops-final`) с тегами `latest` и `sha-<хэш коммита>`. Авторизация — встроенный `GITHUB_TOKEN` с разрешением `packages: write`; отдельные токены и секреты в YAML не используются.

## Мониторинг

- Prometheus собирает метрики приложения по pull-модели: target `app` — `app:3000/metrics`, интервал опроса 15 с. Конфигурация встроена в образ `prometheus/Dockerfile` (без bind mount — для совместимости с Docker Desktop на Windows).
- Grafana подключена к источнику данных Prometheus по адресу `http://prometheus:9090` (внутренняя Docker-сеть, не localhost).
- Дашборд **DevOps Final Monitoring** содержит две панели:
  - `HTTP requests per second` — запрос `rate(http_requests_total[5m])`
  - `Node.js memory (MiB)` — запрос `process_resident_memory_bytes / 1024 / 1024`

Данные Prometheus и Grafana хранятся в именованных томах `prometheus_data` и `grafana_data`.

## Проверки

```bash
# Конфигурация Compose
docker compose config --quiet

# Состояние трёх контейнеров
docker compose ps

# Маршруты приложения
curl -i http://localhost:3000/
curl -i http://localhost:3000/health
curl -s http://localhost:3000/metrics | head

# Логи сервисов
docker compose logs --tail=50 app
docker compose logs --tail=50 prometheus
docker compose logs --tail=50 grafana

# Проверка цели в Prometheus
# http://localhost:9090/targets  → job "app", состояние UP
```

## Автор

Хозаев Абдухалим Узейрович, группа 3ИТР2.9.24, декабрь 2026
