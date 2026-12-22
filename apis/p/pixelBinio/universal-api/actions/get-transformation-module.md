# PixelBin.io: Get Transformation Module

Retrieves a transformation module from PixelBin.io playground.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/get-transformation-module/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixelBin.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/get-transformation-module/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/get-transformation-module/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Transformation module identifier returned by List Transformation Modules. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credentials": {},
      "credits": 1,
      "description": "string",
      "enabled": true,
      "identifier": "string",
      "isBulkSupported": true,
      "name": "Ava Chen",
      "operations": [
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
| `credentials` | object | Credential requirements for the module. |
| `credits` | number | Credits consumed by the module. |
| `description` | string | Transformation module description. |
| `enabled` | boolean | Whether the module is enabled. |
| `identifier` | string | Transformation module identifier. |
| `isBulkSupported` | boolean | Whether the module supports bulk use. |
| `name` | string | Transformation module name. |
| `operations` | array<object> | Available module operations. |

## Native endpoint

Through the native PixelBin.io API, this operation is `GET /service/platform/assets/v1.0/playground/plugins/:identifier` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transformation-module.md) for the provider-specific parameters and requirements.

