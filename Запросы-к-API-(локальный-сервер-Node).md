## Общий вид запросов и ответов

### Запрос

Запросы и ответы с телом json-формате.

У всех запросов будет единая схема.

```http request
POST /api/*
Content-Type: application/json
```

**Список API-endpoints:**
- `/api/forum` - запросы к сущностям форума
- `/api/theme` - запросы к сущностям темы
- `/api/leaderboard` - запросы к сущностям лидерборда

Схема тела запроса.

```json
{
    "action": "",
    "data": {...}
}
```

- `action` - название метода (действия)
- `data` -  данные для запроса (зависит от того какой именно метод вызывается, может быть объектом, в том числе пустым `{}`).

### Ответ

Все ответы независимо от вызываемого метода имеют общие поля.\
Проверка успешности запроса:
- `http.code=200`

```json
{
    "reason": "...",
    "data": {...}
}
```
- `reason` - Текст ошибки. Если отсутствует, то запрос успешно выполнен. Если поле непустое, то ошибка (возможные значения ошибок зависят от конкретных запросов).
- `data` - данные ответа (блок зависит от того какой именно метод вызывается, может быть объектом, в том числе пустым `{}`, или массивом).

### Общие коды HTTP ответов (для всех методов)

- `200` - OK
- `400` - Bad request
- `401` - Unauthorized
- `500` - Unexpected error

## Список запросов

### Форум

#### Создание форума

**Запрос**
```json
{
    "action": "forum.create",
    "data": {
        "name": "Название форума"
    }
}
```
**Ответ**
```json
{
    "data": {
        "id": 1,
        "name": "Название форума",
        "user_id": 2,
        "created_at": 3434343434
    }
}
```
#### Переименование форума

**Запрос**
```json
{
    "action": "forum.rename",
    "data": {
        "id": 1,
        "name": "Название форума"
    }
}
```
**Ответ**
```json
{
    "data": {
        "id": 1,
        "name": "Название форума",
        "user_id": 2,
        "created_at": 3434343434
    }
}
```

#### Удаление форума

**Запрос**

```json
{
    "action": "forum.delete",
    "data": {
        "id": 1
    }
}
```
**Ответ**
```json
{
    "data": {
        "deleted": boolean
    }
}
```

#### Список форумов

Список форумов (сверху недавно созданные).

**Запрос**
```json
{
    "action": "forum.list",
    "data": {}
}
```
**Ответ**
```json
{
    "data": [
        {
            "id": 2,
            "name": "Название форума",
            "user_id": 1,
            "created_at": 111154564
        },
        {
            "id": 1,
            "name": "Название форума 2",
            "user_id": 10,
            "created_at": 111154004
        }
    ]
}
```

### Топики

#### Создание топика

**Запрос**
```json
{
    "action": "topic.create",
    "data": {
        "forum_id": 1,
        "name": "Название топика"
    }
}
```
**Ответ**
```json
{
    "data": {
        "id": 10,
        "name": "Название топика",
        "forum_id": 1,
        "user_id": 2,
        "created_at": 322323
    }
}
```

#### Переименование топика

**Запрос**
```json
{
    "action": "topic.rename",
    "data": {
        "id": 10,
        "name": "Название топика"
    }
}
```
**Ответ**
```json
{
    "data": {
        "id": 10,
        "name": "Название топика",
        "forum_id": 1,
        "user_id": 2,
        "created_at": 322323
    }
}
```

#### Удаление топика

**Запрос**

```json
{
    "action": "topic.delete",
    "data": {
        "id": 1
    }
}
```
**Ответ**
```json
{
    "deleted": boolan
}
```

#### Список топиков форума

Список топиков форума (сверху недавно обновлённые).

**Запрос**
```json
{
    "action": "topic.list",
    "data": {
        "forum_id": 1
    }
}
```
**Ответ**
```json
{
    "data": [
        {
            "id": 11,
            "name": "Название топика",
            "forum_id": 1,
            "user_id": 2,
            "created_at": 322323
        },
        {
            "id": 12,
            "name": "Название топика",
            "forum_id": 1,
            "user_id": 2,
            "created_at": 322323
        }
    ]
}
```

### Сообщения

#### Создание сообщения

Если хотим создать в корне топика, то передаём `"parent_message_id": 0`, а если нужно создать как ответ на другое сообщение, то передаём номер родительского сообщения `"parent_message_id": 10`.

**Запрос**
```json
{
    "action": "message.create",
    "data": {
        "topic_id": 5,
        "parent_message_id": 10,
        "text": "Текст сообщения"
    }
}
```
**Ответ**
```json
{
    "data": {
        "id": 1,
        "user_id": 2,
        "text": "Текст сообщения",
        "topic_id": 5,
        "parent_message_id": 10,
        "created_at": 232323232,
    }
}
```

#### Изменение сообщения

**Запрос**
```json
{
    "action": "message.edit",
    "data": {
        "id": 1,
        "text": "Текст сообщения"
    }
}
```
**Ответ**
```json
{
    "data": {
        "id": 1,
        "user_id": 2,
        "text": "Текст сообщения",
        "topic_id": 10,
        "parent_message_id": 0,
        "created_at": 232323232,
    }
}
```

#### Удаление сообщения

**Запрос**

```json
{
    "action": "message.delete",
    "data": {
        "id": 1
    }
}
```
**Ответ**
```json
{
    "deleted": boolean
}
```

#### Список сообщений топика

Список сообщений топика (сверху старые).
Чтобы получить список сообщений из корня топика, нужно выполнить запрос с параметром `"parent_message_id": 0`.
Если текущий пользователь ставил реакцию, то она будет в поле `"user_reaction"`, однако если реакции нет, то поле будет `null`.

**Запрос**
```json
{
    "action": "message.list",
    "data": {
        "topic_id": 1,
        "parent_message_id": 1
    }
}
```
**Ответ**
```json
{
  "data": [
    {
      "id": 10,
      "user_id": 1,
      "text": "Текст сообщения",
      "topic_id": 2,
      "parent_message_id": 3,
      "created_at": 232323232,
      "user": {
        "id": 1,
        "login": "john_doe",
        "display_name": "John Doe",
        "avatar": "https://example.com/avatar.png"
      },
      "reactions": [
        {
          "reaction_id": 1,
          "count": 5
        },
        {
          "reaction_id": 2,
          "count": 3
        }
      ],
      "user_reaction": {
          "message_id": 10,
          "user_id": 1,
          "reaction_id": 2
        }
    }
  ]
}
```

### Реакции

#### Установить или изменить реакцию на сообщение

**Запрос**
```json
{
    "action": "reaction.set",
    "data": {
        "message_id": 5,
        "reaction_id": 2
    }
}
```
**Ответ**
```json
{
    "data": {
        "message_id": 5,
        "user_id": 20,
        "reaction_id": 2,
    }
}
```

#### Убрать реакцию с сообщения

**Запрос**
```json
{
    "action": "reaction.delete",
    "data": {
        "message_id": 1
    }
}
```
**Ответ**
```json
{
    "deleted": boolean
}
```

### Лидерборд

#### Добавить запись в лидерборд

**Запрос**
```json
{
    "action": "leaderboard.set",
    "data": {
        "isWinner": boolean
    }
}
```
**Ответ**
```json
{
    "action": "leaderboard.set",
    "data": {
        "id": 21,
        "user_id": 333891,
        "games": 1,
        "wins": 1
    }
}
```

#### Получиить лидерборд

Все поля в data необязательные, для запроса можно отправить data = {}, тогда будут применяться по-умолчанию:
"order": "wins", "limit": 10, "offset" : 0

**Запрос**
```json
{
    "action": "leaderboard.list",
    "data": {
        "order": "wins" или "games",
        "limit": 0,
        "offset" : 0
    }
}
```
**Ответ**
```json
{
    "action": "leaderboard.list",
    "data": [
        {
            "id": 21,
            "user_id": 333891,
            "wins": 10,
            "games": 10
        },
        {
            "id": 22,
            "user_id": 3313321,
            "wins": 5,
            "games": 10
        },
        {
            "id": 20,
            "user_id": 6534,
            "wins": 2,
            "games": 10
        }
    ]
}
```