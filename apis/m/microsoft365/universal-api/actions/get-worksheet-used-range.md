# Microsoft 365: Get Worksheet Used Range

Retrieves a worksheet's used range from Microsoft 365.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/get-worksheet-used-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/get-worksheet-used-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driveItemId": "01QQGNZQWRVBAJPBCNI5E2QBRQJ7UFXKNO",
    "worksheetName": "Emails_Raw"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/get-worksheet-used-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "driveItemId": "01QQGNZQWRVBAJPBCNI5E2QBRQJ7UFXKNO",
      "worksheetName": "Emails_Raw"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `driveItemId` | string | yes | Microsoft Graph drive item ID for the Excel workbook. Example: `01QQGNZQWRVBAJPBCNI5E2QBRQJ7UFXKNO`. |
| `worksheetName` | string | yes | Name of the worksheet to read. Example: `Emails_Raw`. |
| `driveId` | string | no | For shared files, use parentReference.driveId from Get Shared Drive Item together with the item ID returned by that action. Omit for the signed-in user's OneDrive. Default: `me`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "cellCount": 1,
      "columnCount": 1,
      "columnIndex": 1,
      "rowCount": 1,
      "rowIndex": 1,
      "text": [
        [
          "string"
        ]
      ],
      "values": [
        [
          "string"
        ]
      ],
      "valueTypes": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Workbook address of the used range. |
| `cellCount` | number | Number of cells in the used range. |
| `columnCount` | number | Number of columns in the used range. |
| `columnIndex` | number | Zero-based column index where the used range begins. |
| `rowCount` | number | Number of rows in the used range. |
| `rowIndex` | number | Zero-based row index where the used range begins. |
| `text` | array<array> | Two-dimensional array of formatted cell text. |
| `values` | array<array> | Two-dimensional array of cell values from the used range. |
| `valueTypes` | array<array> | Two-dimensional array of value types for cells in the used range. |

## Native endpoint

Through the native Microsoft 365 API, this operation is `GET /v1.0/{{driveId.collection}}/{{driveId.resource}}/items/{{driveItemId}}/workbook/worksheets('{{worksheetName}}')/usedRange()` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-worksheet-used-range.md) for the provider-specific parameters and requirements.

