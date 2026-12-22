# EasyPost: Get Shipment Label

Retrieves a label for a shipment from EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-shipment-label/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-shipment-label/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-shipment-label/run', {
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
| `id` | string | yes | EasyPost Shipment ID, beginning with shp_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "labelEpl2Url": "https://example.com",
      "labelFileType": "string",
      "labelPdfUrl": "https://example.com",
      "labelUrl": "https://example.com",
      "labelZplUrl": "https://example.com",
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `labelEpl2Url` | string |  |
| `labelFileType` | string |  |
| `labelPdfUrl` | string |  |
| `labelUrl` | string |  |
| `labelZplUrl` | string |  |
| `object` | string |  |

## Native endpoint

Through the native EasyPost API, this operation is `GET /shipments/:id/label` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipment-label.md) for the provider-specific parameters and requirements.

