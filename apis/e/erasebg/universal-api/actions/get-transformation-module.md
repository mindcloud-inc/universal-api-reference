# Erase.bg: Get Transformation Module

Retrieves a transformation module from Erase.bg.

```
POST https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-transformation-module/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Erase.bg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-transformation-module/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-transformation-module/run', {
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
| `identifier` | string | yes | Transformation module identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credentials": [
        {}
      ],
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
| `credentials` | array<object> |  |
| `credits` | number |  |
| `description` | string |  |
| `enabled` | boolean |  |
| `identifier` | string |  |
| `isBulkSupported` | boolean |  |
| `name` | string |  |
| `operations` | array<object> |  |

## Native endpoint

Through the native Erase.bg API, this operation is `GET /service/platform/assets/v1.0/playground/plugins/:identifier` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transformation-module.md) for the provider-specific parameters and requirements.

