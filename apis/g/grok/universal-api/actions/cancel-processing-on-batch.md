# Grok: Cancel Processing on Batch

Cancels processing on an existing Grok batch.

```
POST https://connect.mindcloud.co/v2/universal/apps/grok/actions/cancel-processing-on-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grok/actions/cancel-processing-on-batch/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grok/actions/cancel-processing-on-batch/run', {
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
| `batchId` | string | yes | Batch identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchId": "string",
      "state": {
        "numCancelled": 1,
        "numSuccess": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchId` | string | Batch identifier. |
| `state` | object | Current batch state and counters after cancellation. |
| `state.numCancelled` | number | Number of requests that were cancelled. |
| `state.numSuccess` | number | Number of requests that completed successfully. |

## Native endpoint

Through the native Grok API, this operation is `POST /v1/batches/:batch_id:cancel` (base URL `https://api.x.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-processing-on-batch.md) for the provider-specific parameters and requirements.

