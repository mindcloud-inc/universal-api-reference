# Copperx: Deactivate Product

Deactivates an existing product in Copperx.

```
POST https://connect.mindcloud.co/v2/universal/apps/copperx/actions/deactivate-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Copperx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/copperx/actions/deactivate-product/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/copperx/actions/deactivate-product/run', {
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
| `id` | string | yes | Product ID path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "defaultPrice": {},
      "defaultPriceId": "string",
      "description": "string",
      "id": "string",
      "images": [
        {}
      ],
      "isActive": true,
      "metadata": {},
      "name": "Ava Chen",
      "unitLabel": "string",
      "updatedAt": "string",
      "url": "https://example.com",
      "visibility": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `defaultPrice` | object |  |
| `defaultPriceId` | string |  |
| `description` | string |  |
| `id` | string |  |
| `images` | array<object> |  |
| `isActive` | boolean |  |
| `metadata` | object |  |
| `name` | string |  |
| `unitLabel` | string |  |
| `updatedAt` | string |  |
| `url` | string |  |
| `visibility` | number |  |

## Native endpoint

Through the native Copperx API, this operation is `POST /products/{id}/deactivate` (base URL `https://api.copperx.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/deactivate-product.md) for the provider-specific parameters and requirements.

