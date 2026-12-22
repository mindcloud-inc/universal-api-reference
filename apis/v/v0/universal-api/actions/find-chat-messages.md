# v0: Find Chat Messages

Finds messages in a v0 chat.

```
POST https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-chat-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a v0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-chat-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-chat-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | string | yes | The ID of the chat whose messages to list. |
| `limit` | number | no | Specifies the maximum number of message records to return in a single response. |
| `cursor` | string | no | Base64 encoded cursor containing pagination data. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiUrl": "https://example.com",
      "authorId": "string",
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "object": "string",
      "parentId": "string",
      "role": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiUrl` | string |  |
| `authorId` | string |  |
| `content` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `object` | string |  |
| `parentId` | string |  |
| `role` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native v0 API, this operation is `GET /v1/chats/:chatId/messages` (base URL `https://api.v0.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-chat-messages.md) for the provider-specific parameters and requirements.

