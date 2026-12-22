# Print.one Postcards: Get Batch CSV Import Details

Retrieves batch CSV import details from Print.one Postcards.

```
POST https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-batch-csv-import-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Print.one Postcards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-batch-csv-import-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "string",
    "csvId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-batch-csv-import-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": "string",
      "csvId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | string | yes | The batch ID. |
| `csvId` | string | yes | The CSV import ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchId": "string",
      "cancelledOrderCount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "estimatedOrderCount": 1,
      "failedOrderCount": 1,
      "friendlyStatus": "string",
      "id": "string",
      "isBillable": true,
      "mapping": {},
      "processedOrderCount": 1,
      "sendDate": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "totalOrderCount": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchId` | string |  |
| `cancelledOrderCount` | number |  |
| `createdAt` | date |  |
| `estimatedOrderCount` | number |  |
| `failedOrderCount` | number |  |
| `friendlyStatus` | string |  |
| `id` | string |  |
| `isBillable` | boolean |  |
| `mapping` | object |  |
| `processedOrderCount` | number |  |
| `sendDate` | date |  |
| `status` | string |  |
| `totalOrderCount` | number |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Print.one Postcards API, this operation is `GET /v2/batches/:batchId/orders/csv/:csvId` (base URL `https://api.print.one`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-csv-import-details.md) for the provider-specific parameters and requirements.

