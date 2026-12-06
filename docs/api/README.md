# SeriesTracker API Documentation

Документация к API приложения «Персональный сериал-трекер».

## Mock Server URL
`https://952740ee-e3d7-4db9-a4f8-2841c8dd90a8.mock.pstmn.io`

> Mock Server используется для тестирования без реального бэкенда.
> Возвращает заранее подготовленные ответы (Examples).

## Endpoints

### Authentication
- `POST /auth/login` — авторизация пользователя
  - Body: `{"username": "string", "password": "string"}`
  - Success: `200 OK` + `{token, user_id, username}`
  - Error: `401 Unauthorized`

### Series Management
- `GET /series` — получить все сериалы
  - Query: `?status=all|Запланировано|Смотрю|Просмотрено|Брошено`
  - Success: `200 OK` + `{series: [...]}`
- `POST /series` — создать сериал
  - Body: `{title, total_seasons, release_year, network_id}`
  - Success: `201 Created` + `{series_id, message}`
  - Error: `400 Bad Request` (нет title), `409 Conflict` (дубликат)
- `PATCH /series/:id` — обновить сериал
  - Success: `200 OK`, Error: `404 Not Found`
- `DELETE /series/:id` — удалить сериал
  - Success: `200 OK`, Error: `404 Not Found`
- `GET /series/search?q=...` — поиск по названию
  - Success: `200 OK` + `{series: [...]}`

### Status & Rating
- `PATCH /series/:id/status` — изменить статус просмотра
  - Body: `{status: "Запланировано" | "Смотрю" | "Просмотрено" | "Брошено"}`
  - Success: `200 OK`, Error: `400 Bad Request`
- `PATCH /series/:id/rating` — выставить рейтинг
  - Body: `{rating: 1..10}`
  - Success: `200 OK`, Error: `400 Bad Request` (вне диапазона)

### Genres
- `GET /genres` — получить список жанров
  - Success: `200 OK` + `{genres: [...]}`

## Examples

Все запросы в коллекции содержат Examples с успешными и ошибочными ответами
для тестирования Mock Server.

### Login
- `Success - Login` → `200 OK`
- `Error - Invalid credentials` → `401 Unauthorized`

### Get All Series
- `Success - With series` → `200 OK`
- `Success - Empty list` → `200 OK`

### Create Series
- `Success - Series created` → `201 Created`
- `Error - Title required` → `400 Bad Request`
- `Error - Duplicate title` → `409 Conflict`

### Set Rating
- `Success` → `200 OK`
- `Out of range` → `400 Bad Request`

## Файлы
- `postman/SeriesTracker API.postman_collection.json` — коллекция Postman
- `postman/SeriesTracker Local.postman_envrionment.json` — окружение

## Как запустить тесты
1. Импортируй коллекцию и окружение в Postman.
2. Выбери окружение `SeriesTracker Local`.
3. Открой любой запрос → **Send**.
4. Смотри результаты во вкладке **Test Results**.
