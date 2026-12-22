# ReplyCX: Send Text Reply To Conversation



```
POST https://connect.mindcloud.co/v2/universal/apps/replyCX/actions/send-text-reply-to-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ReplyCX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/replyCX/actions/send-text-reply-to-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": "string",
    "user.by": "string",
    "message.data.body": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/replyCX/actions/send-text-reply-to-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": "string",
      "user.by": "string",
      "message.data.body": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | yes |  |
| `user.by` | string | yes | Email of the ReplyCX user sending the agent reply. |
| `message.data.body` | string | yes | Live ReplyCX contract for text replies. The public docs currently show `message.text`, but runtime accepts `message.data.body`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ReplyCX API returns.

## Native endpoint

Through the native ReplyCX API, this operation is `POST /api/v1/conversation/:conversation_id/messages` (base URL `https://api.reply.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-text-reply-to-conversation.md) for the provider-specific parameters and requirements.

