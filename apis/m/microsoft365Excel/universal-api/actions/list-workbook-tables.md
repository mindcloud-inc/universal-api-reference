# Microsoft 365 Excel: List Workbook Tables

Retrieves tables from a Microsoft 365 Excel workbook.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/list-workbook-tables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Excel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/list-workbook-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string",
    "driveItemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/list-workbook-tables/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "string",
      "driveItemId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | string | yes | SharePoint site ID for the workbook file. |
| `driveItemId` | string | yes | Drive item ID of the Excel workbook file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "showHeaders": true,
      "showTotals": true,
      "style": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Workbook table ID. |
| `name` | string | Workbook table name. |
| `showHeaders` | boolean | Whether the table displays header rows. |
| `showTotals` | boolean | Whether the table displays a totals row. |
| `style` | string | Workbook table style name. |

## Native endpoint

Through the native Microsoft 365 Excel API, this operation is `GET /v1.0/sites/:siteId/drive/items/:driveItemId/workbook/tables` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workbook-tables.md) for the provider-specific parameters and requirements.

