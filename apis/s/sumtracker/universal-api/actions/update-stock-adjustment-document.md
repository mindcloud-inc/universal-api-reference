# Sumtracker: Update Stock Adjustment Document

Updates a stock adjustment document in Sumtracker.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/update-stock-adjustment-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumtracker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/update-stock-adjustment-document/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/update-stock-adjustment-document/run', {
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
| `adjustment_type` | string | no | Stock adjustment type. |
| `id` | string | yes | Stock adjustment document ID. |
| `notes` | string | no |  |
| `reason` | string | no |  |
| `warehouse_id` | number | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Sumtracker API returns.

## Native endpoint

Through the native Sumtracker API, this operation is `PUT /api/version/2025-03/stock/adjustment/documents/:id/` (base URL `https://inventory-api.sumtracker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-stock-adjustment-document.md) for the provider-specific parameters and requirements.

