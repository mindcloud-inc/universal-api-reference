# Microsoft 365 Excel: Get Range

Retrieves a worksheet range from Microsoft 365 Excel.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/get-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Excel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/get-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driveItemId": "string",
    "worksheetName": "RuntimeVerify",
    "startCell": "A1",
    "endCell": "B2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/get-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "driveItemId": "string",
      "worksheetName": "RuntimeVerify",
      "startCell": "A1",
      "endCell": "B2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `driveItemId` | string | yes |  |
| `worksheetName` | string | yes | Example: `RuntimeVerify`. |
| `startCell` | string | yes | Example: `A1`. |
| `endCell` | string | yes | Example: `B2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "addressLocal": "string",
      "columnCount": 1,
      "rowCount": 1,
      "values": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `addressLocal` | string |  |
| `columnCount` | number |  |
| `rowCount` | number |  |
| `values` | array<object> |  |

## Native endpoint

Through the native Microsoft 365 Excel API, this operation is `GET /v1.0/me/drive/items/{{driveItemId}}/workbook/worksheets('{{worksheetName}}')/range(address='{{startCell}}\:{{endCell}}')` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-range.md) for the provider-specific parameters and requirements.

