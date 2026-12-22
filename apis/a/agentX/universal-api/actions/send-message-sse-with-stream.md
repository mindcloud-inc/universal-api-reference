# AgentX: Send Message SSE With Stream

Sends a conversation message with SSE streaming in AgentX.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentX/actions/send-message-sse-with-stream/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AgentX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentX/actions/send-message-sse-with-stream/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": "string",
    "message": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentX/actions/send-message-sse-with-stream/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": "string",
      "message": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | yes | Conversation Id |
| `message` | string | yes | Message to send |
| `context` | number | no | Context for the message |
| `audio` | object | no | Audio metadata object with base64, duration, and optional url |
| `attachments[]` | array<object> | no | Attachment array with url, mimetype, filename, originalname, size, and createdAt |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AgentX API returns.

## Native endpoint

Through the native AgentX API, this operation is `POST /conversations/:id/jsonmessagesse` (base URL `https://api.agentx.so/api/v1/access`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-message-sse-with-stream.md) for the provider-specific parameters and requirements.

