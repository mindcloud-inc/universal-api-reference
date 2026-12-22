# Zoho Cliq: Retrieve Chat Message

Retrieves a chat message from Zoho Cliq by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/retrieve-chat-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Cliq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/retrieve-chat-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": "string",
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/retrieve-chat-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": "string",
      "messageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | string | yes | The ID of the chat containing the message. |
| `messageId` | string | yes | The ID of the message to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": {},
      "id": "string",
      "is_pinned": true,
      "is_read": true,
      "revision": 1,
      "sender": {},
      "time": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | object | The message content payload. |
| `id` | string | The message identifier. |
| `is_pinned` | boolean | Whether the message is pinned. |
| `is_read` | boolean | Whether the message has been read. |
| `revision` | number | The message revision. |
| `sender` | object | The sender details. |
| `time` | number | The message time in milliseconds. |
| `type` | string | The message type. |

## Native endpoint

Through the native Zoho Cliq API, this operation is `GET /chats/:chatId/messages/:messageId` (base URL `https://cliq.zoho.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-chat-message.md) for the provider-specific parameters and requirements.

