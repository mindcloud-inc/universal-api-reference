# Grok: List Batch Requests

Retrieves a list of requests in a Grok batch.

```
POST https://connect.mindcloud.co/v2/universal/apps/grok/actions/list-batch-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grok/actions/list-batch-requests/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grok/actions/list-batch-requests/run', {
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
      "batchRequestMetadata": [
        {
          "batchRequestId": "string",
          "state": "string"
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
| `batchRequestMetadata` | array<object> | Metadata for requests currently attached to the batch. |
| `batchRequestMetadata[].batchRequestId` | string | Batch request identifier. |
| `batchRequestMetadata[].state` | string | Current lifecycle state for the batch request. |

## Native endpoint

Through the native Grok API, this operation is `GET /v1/batches/:batch_id/requests` (base URL `https://api.x.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-batch-requests.md) for the provider-specific parameters and requirements.

