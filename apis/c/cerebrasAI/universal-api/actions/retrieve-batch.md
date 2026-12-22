# Cerebras AI: Retrieve Batch

Retrieves a batch from Cerebras AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerebras AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelledAt": 1,
      "completedAt": 1,
      "completionWindow": "string",
      "createdAt": 1,
      "endpoint": "string",
      "errorFileId": "string",
      "id": "string",
      "inProgressAt": 1,
      "inputFileId": "string",
      "metadata": {},
      "object": "string",
      "outputFileId": "string",
      "requestCounts": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelledAt` | number |  |
| `completedAt` | number |  |
| `completionWindow` | string |  |
| `createdAt` | number |  |
| `endpoint` | string |  |
| `errorFileId` | string |  |
| `id` | string |  |
| `inProgressAt` | number |  |
| `inputFileId` | string |  |
| `metadata` | object |  |
| `object` | string |  |
| `outputFileId` | string |  |
| `requestCounts` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Cerebras AI API, this operation is `GET /v1/batches/:batchId` (base URL `https://api.cerebras.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-batch.md) for the provider-specific parameters and requirements.

