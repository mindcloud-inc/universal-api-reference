# Cliengo: List Conversation Messages



```
POST https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/list-conversation-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cliengo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/list-conversation-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/list-conversation-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | yes | Identifier of the Cliengo conversation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "id": "string",
      "message": {},
      "response_options": [
        {}
      ],
      "sendAt": "2026-05-07T12:00:00.000Z",
      "sender": {},
      "sentAt": "2026-05-07T12:00:00.000Z",
      "tags": [
        "string"
      ],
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
| `id` | string |  |
| `message` | object |  |
| `response_options` | array<object> |  |
| `sendAt` | date |  |
| `sender` | object |  |
| `sentAt` | date |  |
| `tags` | array<string> |  |
| `type` | string |  |

## Native endpoint

Through the native Cliengo API, this operation is `GET /conversations/:conversationId/messages` (base URL `https://api.cliengo.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-messages.md) for the provider-specific parameters and requirements.

