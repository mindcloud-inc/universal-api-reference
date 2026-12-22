# Voyage: List Batches

Retrieves batches for your Voyage organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/voyage/actions/list-batches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voyage `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voyage/actions/list-batches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voyage/actions/list-batches/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "cancelledAt": "string",
      "cancellingAt": "string",
      "completedAt": "string",
      "completionWindow": "string",
      "createdAt": "string",
      "endpoint": "string",
      "errorFileId": "string",
      "errors": {},
      "expectedCompletionAt": "string",
      "failedAt": "string",
      "finalizingAt": "string",
      "id": "string",
      "inProgressAt": "string",
      "inputFileId": "string",
      "metadata": {},
      "model": "string",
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
| `cancelledAt` | string | Timestamp when cancellation completed. |
| `cancellingAt` | string | Timestamp when cancellation started. |
| `completedAt` | string | Timestamp when processing completed. |
| `completionWindow` | string | Requested batch completion window. |
| `createdAt` | string | Batch creation timestamp. |
| `endpoint` | string | Target endpoint executed by the batch. |
| `errorFileId` | string | Error file ID when available. |
| `errors` | object | Batch-level error information when present. |
| `expectedCompletionAt` | string | Expected completion timestamp. |
| `failedAt` | string | Timestamp when processing failed. |
| `finalizingAt` | string | Timestamp when finalization started. |
| `id` | string | Voyage batch ID. |
| `inProgressAt` | string | Timestamp when processing started. |
| `inputFileId` | string | Input file ID used by the batch. |
| `metadata` | object | User-supplied metadata when present. |
| `model` | string | Model used for batch requests when present. |
| `object` | string | Object type for the batch. |
| `outputFileId` | string | Output file ID when available. |
| `requestCounts` | object | Request count summary for the batch. |
| `status` | string | Current batch status. |

## Native endpoint

Through the native Voyage API, this operation is `GET /v1/batches` (base URL `https://api.voyageai.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-batches.md) for the provider-specific parameters and requirements.

