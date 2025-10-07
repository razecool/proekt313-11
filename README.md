# Simple REST API (Flask + SQLite)

Простое REST API для CRUD-операций с таблицей `users`.

## Установка и запуск

1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/<your_username>/simple-api.git
   cd simple-api
   ```

2. Установите зависимости:
   ```bash
   pip install -r requirements.txt
   ```

3. Запустите сервер:
   ```bash
   python app.py
   ```

## Эндпоинты

| Метод | Маршрут | Описание |
|--------|----------|-----------|
| GET | `/users` | Получить всех пользователей |
| GET | `/users/<id>` | Получить пользователя по ID |
| POST | `/users` | Добавить пользователя |
| PUT | `/users/<id>` | Обновить пользователя |
| DELETE | `/users/<id>` | Удалить пользователя |

### Пример POST-запроса
```json
{
  "name": "Евгений",
  "email": "evgeny@example.com"
}
```
