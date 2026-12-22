# 2Smart Cloud: Create firmware build



```
POST https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/create-vendor-firmware-builds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Smart Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/create-vendor-firmware-builds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "string",
    "product_version_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/create-vendor-firmware-builds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "string",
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
| `type` | string | yes | Type of a build |
| `product_version_id` | number | yes | ID of product version |
| `wifi_name` | string | no | Name (ssid) of users wifi AP |
| `wifi_password` | string | no | Password to users wifi AP |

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

Through the native 2Smart Cloud API, this operation is `POST /vendor/firmware-builds` (base URL `https://cloud.2smart.com/robot/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-vendor-firmware-builds.md) for the provider-specific parameters and requirements.

