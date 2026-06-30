# CI/CD Pipeline

Проект с простым Flask-приложением,
Dockerfile и GitHub Actions pipeline.

## Структура проекта

```text
ci-cd-pipeline/
├── app.py
├── Dockerfile
├── .dockerignore
├── README.md
├── requirements.txt
└── .github
    └── workflows
        └── ci.yml
```

## Что делает приложение

Приложение запускает web-сервер на Flask.

Есть два маршрута:

```text
/       главная страница
/health  проверка состояния приложения
```

Маршрут `/health` возвращает:

```json
{
    "status": "ok"
}
```

## Что делает CI pipeline

Pipeline запускается при `push` и `pull request` в ветку `main`.

Он выполняет такие шаги:

1. скачивает код из репозитория;
2. устанавливает Python;
3. устанавливает зависимости из `requirements.txt` в ветку `main`.
4. проверяет код через `flake8`;
5. собирает Docker image;
6. запускает Docker-контейнер;
7. проверяет endpoint `/health`.

## Запуск локально

Собрать Docker image:

```bash
docker run -d --name ci-cd-pipeline -p 5000:5000 ci-cd-pipeline
```

Проверить приложение:

```bash
curl http://localhost:5000/health
```

Остановаить контейнер:

```bash
docker stop ci-cd-pipeline
```

Удалить контейнер:

```bash
docker rm ci-cd-pipeline
```

## GitHub Actions

Файл workflow находится здесь:

```text
.github/workflows/ci.yml
```

После push на GitHub pipeline автоматически
запустится во вкладке `Actions`.