# Chatforma: List Open Dialog Users

Retrieves users with open dialogs from Chatforma.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/list-open-dialog-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatforma `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/list-open-dialog-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/list-open-dialog-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": 1
    },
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
| `botId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botId": 1,
      "chatId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "firstName": "Ava",
      "id": 1,
      "lastMessageCreatedAt": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "message": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botId` | number |  |
| `chatId` | string |  |
| `createdAt` | date |  |
| `deletedAt` | date |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastMessageCreatedAt` | date |  |
| `lastName` | string |  |
| `message` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Chatforma API, this operation is `GET /bots/:botId/dialogs/users` (base URL `https://api.pro.chatforma.com/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-open-dialog-users.md) for the provider-specific parameters and requirements.

