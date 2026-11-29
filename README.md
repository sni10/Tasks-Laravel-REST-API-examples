# Tasks Laravel REST API

[![Release](https://img.shields.io/github/v/release/sni10/Tasks-Laravel-REST-API-examples?logo=github)](https://github.com/sni10/Tasks-Laravel-REST-API-examples/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/sni10/Tasks-Laravel-REST-API-examples/tests.yml?logo=githubactions&logoColor=white&label=tests)](https://github.com/sni10/Tasks-Laravel-REST-API-examples/actions/workflows/tests.yml)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

REST API на Laravel для спільної роботи із задачами: задачі, коментарі, команди та учасники. Автентифікація — Sanctum (access + refresh токени). Шари: контролер → сервіс → репозиторій за інтерфейсами з `app/Contracts`.

## API (`/api/v1`)

| Метод | Шлях | |
|---|---|---|
| POST | `/register`, `/login`, `/refresh` | токени |
| POST | `/logout` | 🔒 |
| GET / POST | `/tasks` | 🔒 список / створення |
| GET / PUT / DELETE | `/tasks/{task}` | 🔒 |
| GET / POST | `/tasks/{taskId}/comments` | 🔒 коментарі задачі |
| DELETE | `/comments/{id}` | 🔒 |
| GET / POST | `/teams` | 🔒 |
| GET / PUT / DELETE | `/teams/{team}` | 🔒 |
| POST / DELETE | `/teams/{team}/users[/{user}]` | 🔒 додати / прибрати учасника |

```http
POST /api/v1/login
{"email": "admin@admin.com", "password": "content123"}

→ {"access_token": "...", "refresh_token": "...", "token_type": "Bearer"}
```

## Запуск

```bash
cp .env.example .env.test
docker compose --env-file .env.test -f docker-compose.yml -f docker/config-envs/test/docker-compose.override.yml up -d --build
docker compose --env-file .env.test exec php php artisan migrate:fresh --env=test
docker compose --env-file .env.test exec php vendor/bin/phpunit   # unit + feature
```

API — `http://localhost:8000`. Сервіси: nginx, php-fpm, MySQL 8, Redis. Prod: `.env.prod` і `docker compose up -d --build`.

Тести на PR у `dev`, реліз `vX.Y.Z` — автоматично при мержі `stage` → `main`.
