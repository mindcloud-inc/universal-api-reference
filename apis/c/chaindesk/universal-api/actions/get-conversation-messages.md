# Chaindesk: Get Conversation Messages

Retrieves messages from a Chaindesk conversation.

```
POST https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/get-conversation-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chaindesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/get-conversation-messages/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/get-conversation-messages/run', {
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
| `conversationId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentId": "string",
      "createdAt": "string",
      "eval": "string",
      "from": "string",
      "html": "string",
      "id": "string",
      "read": true,
      "sources": [
        "string"
      ],
      "text": "string",
      "updatedAt": "string",
      "usage": {
        "completionTokens": 1,
        "cost": 1,
        "promptTokens": 1,
        "totalTokens": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentId` | string |  |
| `createdAt` | string |  |
| `eval` | string |  |
| `from` | string |  |
| `html` | string |  |
| `id` | string |  |
| `read` | boolean |  |
| `sources` | array<string> |  |
| `text` | string |  |
| `updatedAt` | string |  |
| `usage` | object |  |
| `usage.completionTokens` | number |  |
| `usage.cost` | number |  |
| `usage.promptTokens` | number |  |
| `usage.totalTokens` | number |  |

## Native endpoint

Through the native Chaindesk API, this operation is `GET /conversations/:conversationId/messages` (base URL `https://app.chaindesk.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation-messages.md) for the provider-specific parameters and requirements.

