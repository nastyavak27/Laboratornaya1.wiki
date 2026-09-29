# API проекта

## Авторизация

### POST /api/login
Вход пользователя.

**Тело запроса:**
```json
{
  "username": "user",
  "password": "12345"
}