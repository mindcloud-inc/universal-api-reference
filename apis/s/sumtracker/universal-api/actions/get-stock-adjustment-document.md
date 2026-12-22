# Sumtracker: Get Stock Adjustment Document

Retrieves a stock adjustment document from Sumtracker.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/get-stock-adjustment-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumtracker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/get-stock-adjustment-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/get-stock-adjustment-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Stock adjustment document ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "number": "string",
      "adjustmentType": "string",
      "actionPerformed": "string",
      "isComplete": true,
      "isTaskInProgress": true,
      "created": "2026-05-07T12:00:00.000Z",
      "updated": "2026-05-07T12:00:00.000Z",
      "totalQuantity": 1,
      "notes": "string",
      "id": 1,
      "warehouseId": 1,
      "reason": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `number` | string |  |
| `adjustmentType` | string |  |
| `actionPerformed` | string |  |
| `isComplete` | boolean |  |
| `isTaskInProgress` | boolean |  |
| `created` | date |  |
| `updated` | date |  |
| `totalQuantity` | number |  |
| `notes` | string |  |
| `id` | number |  |
| `warehouseId` | number |  |
| `reason` | string |  |

## Native endpoint

Through the native Sumtracker API, this operation is `GET /api/version/2025-03/stock/adjustment/documents/:id/` (base URL `https://inventory-api.sumtracker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stock-adjustment-document.md) for the provider-specific parameters and requirements.

