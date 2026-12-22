# Watbot: List Contacts

Retrieves contacts from Watbot.

```
POST https://connect.mindcloud.co/v2/universal/apps/watbot/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Watbot `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/watbot/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/watbot/actions/list-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | number | no | Фильтр по дате создания контакта в формате Unix Time. |
| `dateTo` | number | no | Фильтр по дате создания контакта в формате Unix Time. |
| `botId` | number | no | ID бота. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "bot_id": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "id": 1,
      "messenger": "string",
      "name": "Ava Chen",
      "phone": "string",
      "telegram_id": "string",
      "telegram_username": "Ava Chen",
      "utm": {},
      "viber_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Адрес контакта. |
| `bot_id` | number | ID бота контакта. |
| `created_at` | date | Дата создания контакта. |
| `email` | string | Email контакта. |
| `id` | number | ID контакта. |
| `messenger` | string | Мессенджер контакта. |
| `name` | string | Имя контакта. |
| `phone` | string | Телефон контакта. |
| `telegram_id` | string | ID пользователя в Telegram. |
| `telegram_username` | string | Username пользователя в Telegram. |
| `utm` | object | UTM-метки контакта. |
| `viber_id` | string | ID пользователя в Viber. |

## Native endpoint

Through the native Watbot API, this operation is `GET /getContacts` (base URL `https://watbot.ru/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

