# Grok: List Batches

Retrieves a list of batches from Grok.

```
POST https://connect.mindcloud.co/v2/universal/apps/grok/actions/list-batches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grok/actions/list-batches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grok/actions/list-batches/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "batches": [
        {
          "batchId": "string",
          "createTime": "string",
          "name": "Ava Chen",
          "state": {
            "numCancelled": 1,
            "numError": 1,
            "numPending": 1,
            "numRequests": 1,
            "numSuccess": 1
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batches` | array<object> | Batches visible to the current account. |
| `batches[].batchId` | string | Batch identifier. |
| `batches[].createTime` | string | Timestamp when the batch was created. |
| `batches[].name` | string | Batch name. |
| `batches[].state` | object | Current batch state and counters. |
| `batches[].state.numCancelled` | number | Number of requests that were cancelled. |
| `batches[].state.numError` | number | Number of requests that failed. |
| `batches[].state.numPending` | number | Number of requests still pending. |
| `batches[].state.numRequests` | number | Total number of requests in the batch. |
| `batches[].state.numSuccess` | number | Number of requests that completed successfully. |

## Native endpoint

Through the native Grok API, this operation is `GET /v1/batches` (base URL `https://api.x.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-batches.md) for the provider-specific parameters and requirements.

