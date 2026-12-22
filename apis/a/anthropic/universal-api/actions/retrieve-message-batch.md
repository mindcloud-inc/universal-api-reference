# Anthropic: Retrieve Message Batch

Retrieves a message batch from Anthropic.

```
POST https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/retrieve-message-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anthropic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/retrieve-message-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageBatchId": "msgbatch_123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/retrieve-message-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageBatchId": "msgbatch_123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageBatchId` | string | yes | The Message Batch ID. Example: `msgbatch_123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archivedAt": "string",
      "cancelInitiatedAt": "string",
      "createdAt": "string",
      "endedAt": "string",
      "expiresAt": "string",
      "id": "string",
      "processingStatus": "string",
      "requestCounts": {},
      "resultsUrl": "https://example.com",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archivedAt` | string |  |
| `cancelInitiatedAt` | string |  |
| `createdAt` | string |  |
| `endedAt` | string |  |
| `expiresAt` | string |  |
| `id` | string |  |
| `processingStatus` | string |  |
| `requestCounts` | object |  |
| `resultsUrl` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Anthropic API, this operation is `GET /v1/messages/batches/:message_batch_id` (base URL `https://api.anthropic.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-message-batch.md) for the provider-specific parameters and requirements.

