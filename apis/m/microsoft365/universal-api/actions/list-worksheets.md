# Microsoft 365: List Worksheets

Retrieves worksheets from a Microsoft 365 workbook.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/list-worksheets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/list-worksheets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driveItemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/list-worksheets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `driveItemId` | string | yes | Drive item ID of the Excel workbook file. |
| `driveId` | string | no | For shared files, use parentReference.driveId from Get Shared Drive Item together with the item ID returned by that action. Omit for the signed-in user's OneDrive. Default: `me`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@odata": {
        "id": "string"
      },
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
| `@odata.id` | string |  |
| `id` | string |  |
| `name` | string |  |
| `position` | number |  |
| `visibility` | string |  |

## Native endpoint

Through the native Microsoft 365 API, this operation is `GET /v1.0/{{driveId.collection}}/{{driveId.resource}}/items/{{driveItemId}}/workbook/worksheets` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-worksheets.md) for the provider-specific parameters and requirements.

