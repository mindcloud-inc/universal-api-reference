# Prodigi: Get Product Details

Retrieves details for a specific Prodigi product SKU.

```
POST https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-product-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prodigi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-product-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sku": "GLOBAL-CAN-10x10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-product-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sku": "GLOBAL-CAN-10x10"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | string | yes | Prodigi product SKU to retrieve. Example: `GLOBAL-CAN-10x10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "description": "string",
      "printAreas": {},
      "productDimensions": {},
      "sku": "string",
      "variants": [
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
| `attributes` | object | Available product attributes. |
| `description` | string | Product description. |
| `printAreas` | object | Available print areas. |
| `productDimensions` | object | Product dimensions. |
| `sku` | string | Product SKU. |
| `variants` | array<object> | Product variants. |

## Native endpoint

Through the native Prodigi API, this operation is `GET /products/[:sku]` (base URL `https://api.prodigi.com/v4.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-details.md) for the provider-specific parameters and requirements.

