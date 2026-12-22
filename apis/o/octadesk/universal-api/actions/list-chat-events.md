# Octadesk: List Chat Events

Retrieves events from an Octadesk chat.

```
POST https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-chat-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Octadesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-chat-events/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-chat-events/run', {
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
      "data": "string",
      "time": "2026-05-07T12:00:00.000Z",
      "type": "string",
      "user": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string |  |
| `time` | date |  |
| `type` | string |  |
| `user.email` | string |  |
| `user.id` | string |  |
| `user.name` | string |  |

## Native endpoint

Through the native Octadesk API, this operation is `GET /chat/:id/events` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chat-events.md) for the provider-specific parameters and requirements.

