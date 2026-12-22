# 2Smart Cloud: Delete firmware build



```
POST https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/delete-vendor-firmware-builds-by-id-delete/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Smart Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/delete-vendor-firmware-builds-by-id-delete/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "product_version_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/delete-vendor-firmware-builds-by-id-delete/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "product_version_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of entity |
| `product_version_id` | number | yes | ID of product version |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archive_url": "https://example.com",
      "binary_url": "https://example.com",
      "created": "string",
      "firmware_id": 1,
      "id": 1,
      "logs": "string",
      "params": "string",
      "parts": [
        {}
      ],
      "product_id": 1,
      "progress": 1,
      "status": "string",
      "type": "string",
      "updated": "string",
      "vendor_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archive_url` | string |  |
| `binary_url` | string |  |
| `created` | string |  |
| `firmware_id` | number |  |
| `id` | number |  |
| `logs` | string |  |
| `params` | string |  |
| `parts` | array<object> |  |
| `product_id` | number |  |
| `progress` | number |  |
| `status` | string |  |
| `type` | string |  |
| `updated` | string |  |
| `vendor_id` | number |  |

## Native endpoint

Through the native 2Smart Cloud API, this operation is `POST /vendor/firmware-builds/{id}/delete` (base URL `https://cloud.2smart.com/robot/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-vendor-firmware-builds-by-id-delete.md) for the provider-specific parameters and requirements.

