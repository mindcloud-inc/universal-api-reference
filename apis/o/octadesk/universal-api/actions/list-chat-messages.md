# Octadesk: List Chat Messages

Retrieves messages from an Octadesk chat.

```
POST https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-chat-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Octadesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-chat-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "07706fb7-54dd-4eb7-88b6-5b8a7bdc1a3e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-chat-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "07706fb7-54dd-4eb7-88b6-5b8a7bdc1a3e"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Chat ID from Octadesk. Example: `07706fb7-54dd-4eb7-88b6-5b8a7bdc1a3e`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "chatId": "string",
      "id": "string",
      "readAt": "2026-05-07T12:00:00.000Z",
      "sentBy": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "status": "string",
      "time": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string |  |
| `chatId` | string |  |
| `id` | string |  |
| `readAt` | date |  |
| `sentBy.email` | string |  |
| `sentBy.id` | string |  |
| `sentBy.name` | string |  |
| `sentBy.type` | string |  |
| `status` | string |  |
| `time` | date |  |
| `type` | string |  |

## Native endpoint

Through the native Octadesk API, this operation is `GET /chat/:id/messages` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chat-messages.md) for the provider-specific parameters and requirements.

