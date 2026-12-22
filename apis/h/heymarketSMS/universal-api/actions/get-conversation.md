# Heymarket SMS: Get Conversation



```
POST https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Heymarket SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | number | yes | Unique identifier of the conversation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assigned": 1,
      "blocked": true,
      "channel": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "email_noti": true,
      "id": 1,
      "inbox": 1,
      "local_id": "string",
      "muted": true,
      "read": 1,
      "replied": true,
      "status": "string",
      "super": 1,
      "target": "string",
      "unread": true,
      "unread_users": [
        1
      ],
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assigned` | number |  |
| `blocked` | boolean |  |
| `channel` | string |  |
| `created` | date |  |
| `email_noti` | boolean |  |
| `id` | number |  |
| `inbox` | number |  |
| `local_id` | string |  |
| `muted` | boolean |  |
| `read` | number |  |
| `replied` | boolean |  |
| `status` | string |  |
| `super` | number |  |
| `target` | string |  |
| `unread` | boolean |  |
| `unread_users` | array<number> |  |
| `updated` | date |  |

## Native endpoint

Through the native Heymarket SMS API, this operation is `GET /v1/conversations/:id` (base URL `https://api.heymarket.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation.md) for the provider-specific parameters and requirements.

