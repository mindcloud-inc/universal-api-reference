# ChatBot: Get Chat

Retrieves chat details from ChatBot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-chat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-chat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": "69bae986561b5000074c3ab8"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-chat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": "69bae986561b5000074c3ab8"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | string | yes | The required ChatBot chat ID from the request path. Example: `69bae986561b5000074c3ab8`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "finished": true,
      "id": "string",
      "messages": [
        {}
      ],
      "source": "string",
      "storyId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object |  |
| `createdAt` | date |  |
| `finished` | boolean |  |
| `id` | string |  |
| `messages` | array<object> |  |
| `source` | string |  |
| `storyId` | string |  |
| `updatedAt` | date |  |
| `user` | object |  |

## Native endpoint

Through the native ChatBot API, this operation is `GET /v2/chats/:chatId` (base URL `https://api.chatbot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-chat.md) for the provider-specific parameters and requirements.

