# HelpCrunch: List Chat Messages

Retrieves messages from a chat in HelpCrunch.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpCrunch/actions/list-chat-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HelpCrunch `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpCrunch/actions/list-chat-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpCrunch/actions/list-chat-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": 1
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
| `chatId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agent": {},
      "broadcastType": "string",
      "chat": 1,
      "createdAt": "string",
      "edited": true,
      "from": "string",
      "id": 1,
      "read": true,
      "text": "string",
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agent` | object |  |
| `broadcastType` | string |  |
| `chat` | number |  |
| `createdAt` | string |  |
| `edited` | boolean |  |
| `from` | string |  |
| `id` | number |  |
| `read` | boolean |  |
| `text` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native HelpCrunch API, this operation is `GET /chats/:chatId/messages` (base URL `https://api.helpcrunch.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-chat-messages.md) for the provider-specific parameters and requirements.

