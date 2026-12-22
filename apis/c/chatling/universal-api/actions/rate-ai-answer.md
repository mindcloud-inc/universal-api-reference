# Chatling: Rate AI Answer

Rates an AI answer in Chatling.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatling/actions/rate-ai-answer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatling/actions/rate-ai-answer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatbotId": "string",
    "conversationId": "string",
    "messageId": "string",
    "rating": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatling/actions/rate-ai-answer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatbotId": "string",
      "conversationId": "string",
      "messageId": "string",
      "rating": "0"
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
| `messageId` | string | yes | The message ID. |
| `rating` | string | yes | The rating to apply: 0 remove, 1 helpful, -1 not helpful. Default: `0`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Chatling API returns.

## Native endpoint

Through the native Chatling API, this operation is `PATCH /chatbots/:chatbotId/conversations/:conversationId/messages/:messageId/rate-ai-answer` (base URL `https://api.chatling.ai/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rate-ai-answer.md) for the provider-specific parameters and requirements.

