# Sumtracker: Update Stock Adjustment Document Line

Updates a stock adjustment document line in Sumtracker.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/update-stock-adjustment-document-line/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumtracker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/update-stock-adjustment-document-line/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "document_id": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/update-stock-adjustment-document-line/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "document_id": "string",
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
| `document_id` | string | yes | Stock adjustment document ID. |
| `id` | string | yes | Stock adjustment document line ID. |
| `product` | number | no |  |
| `quantity` | number | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Sumtracker API returns.

## Native endpoint

Through the native Sumtracker API, this operation is `PUT /api/version/2025-03/stock/adjustment/documents/:document_id/lines/:id/` (base URL `https://inventory-api.sumtracker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-stock-adjustment-document-line.md) for the provider-specific parameters and requirements.

