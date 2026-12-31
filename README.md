# Todo App

## Запуск

Требуются Go 1.26+, Make и запущенный Docker с Docker Compose.

В каталоге проекта выполните:

```bash
# Только если файла .env ещё нет
cp .env.example .env

# Запустить PostgreSQL
make env-up

# После запуска PostgreSQL применить миграции
make migrate-up

# Запустить приложение
make todoapp-run
```

## Проверка API

В другом терминале выполните:

```bash
curl -i http://localhost:8080/api/v1/users
```

## Остановка

Остановите приложение через `Ctrl+C`, затем остановите контейнер:

```bash
make env-down
```
