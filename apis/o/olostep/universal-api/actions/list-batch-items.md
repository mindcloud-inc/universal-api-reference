# Olostep: List Batch Items

Retrieves items from an Olostep batch.

```
POST https://connect.mindcloud.co/v2/universal/apps/olostep/actions/list-batch-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Olostep `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/olostep/actions/list-batch-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "batch_123"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/olostep/actions/list-batch-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": "batch_123"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | string | yes | The ID of the batch whose items you want to list. Example: `batch_123`. |
| `status` | string | no | Optional item status to retrieve from the batch. One of: `0`, `1`. Example: `completed`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "items": [
        {
          "customId": "string",
          "retrieveId": "string",
          "url": "https://example.com"
        }
      ],
      "itemsCount": 1,
      "object": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `items[].customId` | string |  |
| `items[].retrieveId` | string |  |
| `items[].url` | string |  |
| `itemsCount` | number |  |
| `object` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Olostep API, this operation is `GET /v1/batches/[:batch_id]/items` (base URL `https://api.olostep.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-batch-items.md) for the provider-specific parameters and requirements.

