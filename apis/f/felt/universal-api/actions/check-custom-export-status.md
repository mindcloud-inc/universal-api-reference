# Felt: Check Custom Export Status

Retrieves custom layer export status from Felt.

```
POST https://connect.mindcloud.co/v2/universal/apps/felt/actions/check-custom-export-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Felt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/felt/actions/check-custom-export-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mapId": "string",
    "layerId": "string",
    "exportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/felt/actions/check-custom-export-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mapId": "string",
      "layerId": "string",
      "exportId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mapId` | string | yes | The ID of the map where the layer is located. |
| `layerId` | string | yes | The ID of the layer to export. |
| `exportId` | string | yes | The ID of the custom export request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "download_url": "https://example.com",
      "export_id": "string",
      "filters": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `download_url` | string | Download URL for the completed custom export. |
| `export_id` | string | The ID of the custom export request. |
| `filters` | array<object> | Filters used for the export request. |
| `status` | string | Processing status of the export request. |

## Native endpoint

Through the native Felt API, this operation is `GET /maps/:mapId/layers/:layerId/custom_exports/:exportId` (base URL `https://felt.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-custom-export-status.md) for the provider-specific parameters and requirements.

