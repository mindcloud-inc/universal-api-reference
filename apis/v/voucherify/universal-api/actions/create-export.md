# Voucherify: Create Export

Creates a new export in Voucherify.

```
POST https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/create-export/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voucherify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/create-export/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exportedObject": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/create-export/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "exportedObject": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exportedObject` | string | yes |  |
| `fields[]` | array<string> | no | Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": "string",
      "createdAt": "string",
      "exportedObject": "string",
      "id": "string",
      "keyId": "string",
      "object": "string",
      "parameters": {},
      "result": {},
      "status": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | string |  |
| `createdAt` | string |  |
| `exportedObject` | string |  |
| `id` | string |  |
| `keyId` | string |  |
| `object` | string |  |
| `parameters` | object |  |
| `result` | object |  |
| `status` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Voucherify API, this operation is `POST /exports` (base URL `https://us1.api.voucherify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-export.md) for the provider-specific parameters and requirements.

