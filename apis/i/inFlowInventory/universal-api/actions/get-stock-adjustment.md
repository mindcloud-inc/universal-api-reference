# inFlow Inventory: Get Stock Adjustment

Retrieves an existing stock adjustment from inFlow Inventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/get-stock-adjustment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a inFlow Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/get-stock-adjustment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stockAdjustmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/get-stock-adjustment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stockAdjustmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stockAdjustmentId` | string | yes | The unique identifier of the stock adjustment to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adjustmentNumber": "string",
      "adjustmentReasonId": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "isCancelled": true,
      "lastModifiedById": "string",
      "locationId": "string",
      "remarks": "string",
      "stockAdjustmentId": "string",
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adjustmentNumber` | string |  |
| `adjustmentReasonId` | string |  |
| `date` | date |  |
| `isCancelled` | boolean |  |
| `lastModifiedById` | string |  |
| `locationId` | string |  |
| `remarks` | string |  |
| `stockAdjustmentId` | string |  |
| `timestamp` | string |  |

## Native endpoint

Through the native inFlow Inventory API, this operation is `GET /stock-adjustments/:stockAdjustmentId` (base URL `https://cloudapi.inflowinventory.com/{{credentials.companyId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stock-adjustment.md) for the provider-specific parameters and requirements.

