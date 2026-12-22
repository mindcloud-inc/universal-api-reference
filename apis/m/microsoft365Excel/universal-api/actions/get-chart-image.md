# Microsoft 365 Excel: Get Chart Image

Retrieves a chart image from Microsoft 365 Excel.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/get-chart-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Excel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/get-chart-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driveItemId": "string",
    "worksheetName": "RuntimeVerify",
    "chartName": "Chart 1",
    "width": "640",
    "height": "480",
    "fittingMode": "Fit"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/get-chart-image/run', {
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
      "chartName": "Chart 1",
      "width": "640",
      "height": "480",
      "fittingMode": "Fit"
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
| `chartName` | string | yes | Example: `Chart 1`. |
| `width` | number | yes | Default: `640`. |
| `height` | number | yes | Default: `480`. |
| `fittingMode` | string | yes | Default: `Fit`. Example: `Fit`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Base64-encoded chart image string. |

## Native endpoint

Through the native Microsoft 365 Excel API, this operation is `GET /v1.0/me/drive/items/{{driveItemId}}/workbook/worksheets('{{worksheetName}}')/charts('{{chartName}}')/image(width={{width}},height={{height}},fittingMode='{{fittingMode}}')` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-chart-image.md) for the provider-specific parameters and requirements.

