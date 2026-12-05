# Collection Organizer API Documentation

**Лабораторная работа № 6:** тестирование API с Postman  
**Студент:** Комлев Александр Алексеевич  
**Проект:** Органайзер коллекций (книги, винил, фильмы, игры)  
**Репозиторий:** https://github.com/Moonakan/smart-todo-srs

## Назначение

Создан учебный контракт REST API для добавления, просмотра, редактирования и удаления предметов коллекции, получения категорий и демонстрации авторизации. В Postman настроены сохранённые примеры ответов (Examples), JavaScript-тесты и Mock Server.

**Важное ограничение:** текущее веб-приложение на HTML/CSS/JavaScript сохраняет реальные предметы в `localStorage` браузера. Настоящего HTTP backend и входа по логину пока нет. Поэтому Postman Mock Server здесь имитирует будущее API и позволяет протестировать **заранее подготовленные ответы**, не изменяя данные в браузерном приложении. SQLite-схема из ЛР4 также пока не подключена к этому mock.

## Mock Server URL

**URL:** `[https://YOUR-MOCK-ID.mock.pstmn.io](https://b0b0ff3f-5caa-46df-994f-a71758ccada3.mock.pstmn.io)`

После создания Mock Server в своём аккаунте Postman **обязательно замените этот пример своим реальным URL**. В импортированном Environment переменная `base_url` должна содержать тот же адрес (без `/` в конце).

## Postman файлы

- [Коллекция запросов и тестов](../../postman/Collection_Organizer_API.postman_collection.json)
- [Окружение с переменными](../../postman/Collection_Organizer_Mock.postman_environment.json)

Коллекция содержит 3 папки, **6 основных запросов и 13 сохранённых Examples**.

### Переменные окружения

| Переменная | Назначение |
| --- | --- |
| `base_url` | URL Mock Server |
| `auth_token` | Учебный токен из успешного Login |
| `user_id` | ID пользователя из ответа Login |
| `item_id` | ID предмета из списка |
| `created_item_id` | ID из ответа Create Item |

Скрипты Postman автоматически сохраняют `auth_token`, `user_id`, `item_id` и `created_item_id` в окружение после соответствующих успешных ответов. Токен вымышленный и не даёт доступа к реальным системам.

## Endpoints

| Папка | Метод | Endpoint | Назначение |
| --- | --- | --- | --- |
| Authentication | `POST` | `/auth/login` | Учебный вход пользователя |
| Items Management | `GET` | `/items?status=in_collection` | Просмотр предметов коллекции |
| Items Management | `POST` | `/items` | Создание предмета |
| Items Management | `PATCH` | `/items/1` | Изменение предмета и статуса |
| Items Management | `DELETE` | `/items/2` | Удаление предмета |
| Categories | `GET` | `/categories?archived=false` | Просмотр категорий |

В демонстрационном API `status=in_collection` соответствует статусу «В коллекции» в текущем интерфейсе. Дополнительно предусмотрены статусы «Хочу приобрести». Категории: `book`, `vinyl`, `movie`, `game`.

## Примеры запросов

### POST /auth/login

Запрос:

```json
{
  "username": "alexander",
  "password": "demo123"
}
```

Успешный ответ `200 OK`:

```json
{
  "token": "mock_token_for_lab6_only",
  "user_id": 1,
  "username": "alexander",
  "message": "Login successful"
}
```

Ошибочный ответ `401 Unauthorized`: `{"error":"Invalid credentials","code":"AUTH_ERROR"}`.

### GET /items?status=in_collection

Успешный ответ `200 OK` содержит `items` (массив предметов с `id`, `name`, `category`, `creator`, `year`, `status`, `notes`) и `total`. Дополнительный Example показывает пустой список `{"items":[],"total":0}`.

### POST /items

Запрос:

```json
{
  "name": "Ведьмак 3",
  "category": "game",
  "creator": "CD Projekt RED",
  "year": "2015",
  "notes": "Любимая игра",
  "status": "Хочу приобрести"
}
```

Подготовлены исходы:

- `201 Created` — предмет создан, ответ содержит `item_id`, `message` и `item`;
- `400 Bad Request` — отсутствует обязательное название;
- `409 Conflict` — предмет с таким названием уже есть (учебный сценарий проверки дубликата).

### PATCH /items/1

Запрос:

```json
{
  "status": "Хочу приобрести",
  "notes": "Планирую купить новое издание"
}
```

- `200 OK` — данные обновлены;
- `404 Not Found` — предмет не найден.

### DELETE /items/2

- `200 OK` — предмет удалён;
- `404 Not Found` — предмет не найден.

### GET /categories?archived=false

Возвращает четыре категории: `book` (Книга), `vinyl` (Винил), `movie` (Фильм), `game` (Игра). Дополнительный Example с `archived=true` возвращает пустой массив архивных категорий.

## Сохранённые Examples

В **Headers** каждого запроса есть специальный заголовок `x-mock-response-name`, по которому Mock Server выбирает требуемый Example. Для проверки другого исхода поменяйте только его значение, нажмите **Send** и посмотрите **Test Results**.

| Запрос | Значение `x-mock-response-name` | Статус |
| --- | --- | --- |
| Login | `Login - Success` | 200 |
| Login | `Login - Invalid credentials` | 401 |
| Get All Items | `Items - With collection` | 200 |
| Get All Items | `Items - Empty collection` | 200 |
| Create Item | `Create - Success` | 201 |
| Create Item | `Create - Validation failed` | 400 |
| Create Item | `Create - Duplicate name` | 409 |
| Update Item | `Update - Success` | 200 |
| Update Item | `Update - Not found` | 404 |
| Delete Item | `Delete - Success` | 200 |
| Delete Item | `Delete - Not found` | 404 |
| Get Categories | `Categories - Active` | 200 |
| Get Categories | `Categories - Archived` | 200 |

Имена Examples **уникальны**, поэтому их можно однозначно выбирать по заголовку. В Postman API mock отвечает заранее заданными JSON-ответами, а не изменяет реальные объекты. Если проверить удаление и затем снова вызвать `GET /items`, список не изменится — это ожидаемое поведение mock.

## Автоматические тесты Postman

В каждом запросе откройте **Scripts → Post-response**. Там заранее записаны JavaScript-тесты через `pm.test()` и `pm.expect()`:

1. Проверяют, что выбран известный Example.
2. Сравнивают код ответа с ожидаемым (200, 201, 400, 401, 404, 409).
3. Проверяют, что ответ имеет формат JSON.
4. Для ошибок проверяют поля `error` и `code`.
5. Для Login проверяют `token` и `user_id`, затем сохраняют их в Environment.
6. Для Get All Items проверяют массив `items`, счётчик `total` и поля первого предмета.
7. Для Create Item проверяют числовой `item_id` и сохраняют его в Environment.
8. Для Update/Delete проверяют, что ответ содержит ID и сообщение об успешной операции.
9. Для Get Categories проверяют массив `categories` и его элементы.

После нажатия **Send** результаты доступны во вкладке **Test Results** в блоке ответа.

## Как создать и запустить Mock Server

1. Импортируйте оба JSON-файла в Postman.
2. Убедитесь, что коллекция содержит 3 папки, 6 запросов и их сохранённые Examples.
3. В боковой панели нажмите `+` → **Mock Server** → **Existing collection**.
4. Имя Mock Server: `Collection Organizer Mock Server`.
5. Выберите импортированную коллекцию, задержку `500 ms` (можно оставить без задержки).
6. Оставьте `Make mock server private` **выключенным** для учебного демонстрационного mock; не публикуйте реальных персональных данных или ключей.
7. При наличии опции включите `Save the mock server URL as a new environment variable`.
8. Нажмите **Deploy** и скопируйте выданный URL.
9. В импортированном Environment измените `base_url` на полученный адрес. Выберите это окружение справа сверху.
10. Откройте Login → **Send**, затем остальные запросы → **Send**; проверьте **Test Results**.

## Проверки и результат

Перед сдачей убедитесь, что:

- Postman Mock Server действительно развёрнут и у него есть рабочий URL.
- Запрос Login возвращает `200 OK` и проходит тесты.
- Get All Items возвращает JSON с `items`.
- Create Item возвращает `201 Created`.
- Update Item и Delete Item возвращают `200 OK`.
- Get Categories возвращает четыре категории.
- Ошибочные Examples проверены отдельно (`401`, `400`, `409`, `404`).
- После проверки экспортированы **актуальные** Postman Collection v2.1 и Environment JSON.
- Эти JSON загружены в папку `postman/` репозитория.

**Примечание:** этот файл — шаблон документации до запуска Mock Server. Не следует писать, что реальные сетевые тесты пройдены, пока запросы не были отправлены в своём Postman и результаты не показали Passed.

## Ссылки

- [Документация Postman по Mock Server](https://learning.postman.com/docs/design-apis/mock-apis/mock-servers/from-a-collection)
- [Импорт коллекций и окружений](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data/)
- [Скрипты для проверки API](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-scripts/)
