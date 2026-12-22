# Chatnode: Get Chat History



```
POST https://connect.mindcloud.co/v2/universal/apps/chatnode/actions/get-chat-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatnode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatnode/actions/get-chat-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatnode/actions/get-chat-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | string | yes | The Chatnode agent id associated with the trained agent model. |
| `conversationSessionIds` | string | no | Conversation session ids to include in the raw JSON array request body documented by Chatnode. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "id": "string",
      "message": {
        "data": {
          "content": "string",
          "type": "string"
        },
        "type": "string"
      },
      "session_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string | Timestamp when the message was created. |
| `id` | string | Unique identifier for the chat message. |
| `message.data.content` | string | Message content returned by the chatbot. |
| `message.data.type` | string | Nested message data type. |
| `message.type` | string | Top-level message type. |
| `session_id` | string | Chat session identifier. |

## Native endpoint

Through the native Chatnode API, this operation is `POST get-chats/:botId` (base URL `https://api.public.chatnode.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-chat-history.md) for the provider-specific parameters and requirements.

