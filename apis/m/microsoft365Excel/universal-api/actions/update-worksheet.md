# Microsoft 365 Excel: Update Worksheet

Updates a worksheet in a Microsoft 365 Excel workbook.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/update-worksheet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Excel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/update-worksheet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driveItemId": "string",
    "worksheetName": "RuntimeVerify"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/update-worksheet/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "driveItemId": "string",
      "worksheetName": "RuntimeVerify"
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
| `name` | string | no | Example: `RuntimeVerifyRenamed`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `visibility` | string | no | Example: `Visible`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "position": 1,
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `name` | string |  |
| `position` | number |  |
| `visibility` | string |  |

## Native endpoint

Through the native Microsoft 365 Excel API, this operation is `PATCH /v1.0/me/drive/items/{{driveItemId}}/workbook/worksheets('{{worksheetName}}')` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-worksheet.md) for the provider-specific parameters and requirements.

