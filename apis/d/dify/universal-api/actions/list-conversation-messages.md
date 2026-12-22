# Dify: List Conversation Messages

Retrieves conversation messages from Dify.

```
POST https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-conversation-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-conversation-messages/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-conversation-messages/run', {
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
| `conversationId` | string | yes | Conversation ID to list messages for. |
| `user` | string | no | User identifier. |
| `firstId` | string | no | Cursor for loading older messages. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentThoughts": [
        {}
      ],
      "answer": "string",
      "conversationId": "string",
      "createdAt": 1,
      "error": "string",
      "feedback": {},
      "id": "string",
      "inputs": {},
      "messageFiles": [
        {}
      ],
      "parentMessageId": "string",
      "query": "string",
      "retrieverResources": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentThoughts` | array<object> |  |
| `answer` | string |  |
| `conversationId` | string |  |
| `createdAt` | number |  |
| `error` | string |  |
| `feedback` | object |  |
| `id` | string |  |
| `inputs` | object |  |
| `messageFiles` | array<object> |  |
| `parentMessageId` | string |  |
| `query` | string |  |
| `retrieverResources` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native Dify API, this operation is `GET /messages` (base URL `https://api.dify.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-messages.md) for the provider-specific parameters and requirements.

