# Chatling: List Conversation Messages

Retrieves conversation messages from Chatling.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatling/actions/list-conversation-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatling/actions/list-conversation-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatbotId": "string",
    "conversationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatling/actions/list-conversation-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatbotId": "string",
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
| `chatbotId` | string | yes | The chatbot ID. |
| `conversationId` | string | yes | The conversation ID. |
| `sort` | string | no | The sort order for the conversation messages list. Default: `date_desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "data": {},
      "id": "string",
      "isAiKbResponse": true,
      "role": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | The date and time when the message was created. |
| `data` | object | Additional data associated with the message. |
| `id` | string | The unique identifier of the message. |
| `isAiKbResponse` | boolean | Whether the message is AI generated and uses the knowledge base. |
| `role` | string | The role of the sender of the message. |
| `text` | string | The text content of the message. |

## Native endpoint

Through the native Chatling API, this operation is `GET /chatbots/:chatbotId/conversations/:conversationId/messages` (base URL `https://api.chatling.ai/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-messages.md) for the provider-specific parameters and requirements.

