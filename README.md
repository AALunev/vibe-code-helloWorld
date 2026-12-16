# Vibe Code Hello World

Простая статическая страница «Hello, World!».

## Описание

Одна HTML-страница без зависимостей и сборки: заголовок «Hello, World!» по центру экрана на градиентном фоне (фиолетовый градиент `#667eea → #764ba2`).

## Структура проекта

```
hello_world/
├── index.html          # единственная страница
├── Dockerfile          # образ nginx для статики
├── docker-compose.yml  # запуск контейнера
├── .dockerignore
└── README.md
```

## Как запустить

Просто откройте `index.html` в браузере — двойным кликом или перетаскиванием в окно браузера.

Либо запустите локальный сервер:

```bash
# Python
python -m http.server 8000

# или Node.js
npx serve .
```

и откройте http://localhost:8000

### Через Docker

Собрать и запустить:

```bash
docker compose up -d --build
```

Или вручную:

```bash
docker build -t hello-world .
docker run -d -p 8000:80 --name hello-world hello-world
```

Страница будет доступна на http://localhost:8000

Остановить:

```bash
docker compose down
```

## Технологии

- HTML5
- CSS (flexbox-центрирование, градиентный фон)
- Docker + nginx (алпине-образ)

## Репозиторий

GitHub: https://github.com/AALunev/vibe-code-helloWorld