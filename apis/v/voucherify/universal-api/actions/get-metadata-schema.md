# Voucherify: Get Metadata Schema

Retrieves a metadata schema from Voucherify.

```
POST https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-metadata-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voucherify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-metadata-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "relatedObject": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-metadata-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "relatedObject": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `relatedObject` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowDefinedOnly": true,
      "createdAt": "string",
      "id": "string",
      "object": "string",
      "properties": {},
      "relatedObject": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowDefinedOnly` | boolean |  |
| `createdAt` | string |  |
| `id` | string |  |
| `object` | string |  |
| `properties` | object |  |
| `relatedObject` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Voucherify API, this operation is `GET /metadata-schemas/:relatedObject` (base URL `https://us1.api.voucherify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-metadata-schema.md) for the provider-specific parameters and requirements.

