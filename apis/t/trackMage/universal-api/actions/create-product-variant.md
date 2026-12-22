# TrackMage: Create Product Variant

Creates a new product variant in TrackMage.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackMage/actions/create-product-variant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrackMage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackMage/actions/create-product-variant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "team": "string",
    "sku": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackMage/actions/create-product-variant/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "team": "string",
      "sku": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `team` | string | yes | The team reference to which the product variant belongs. |
| `sku` | string | yes | The SKU of product variant. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageUrl` | string | no | The URL of product variant image in the ecommerce store. |
| `product` | string | no | The [product](/docs/Product/product.html) reference to which the product variant belongs. |
| `price` | string | no | The price of product variant in the store currency. Default value is **0** |
| `externalSourceIntegration` | string | no | The workflow reference to integration for ecommerce store. |
| `externalSourceSyncId` | string | no | The id of the shipment in ecommerce store (WooCommerce, Shopify, etc.). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externalSourceIntegration": "string",
      "externalSourceSyncId": "string",
      "id": "string",
      "imageUrl": "https://example.com",
      "price": "string",
      "product": "string",
      "sku": "string",
      "team": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externalSourceIntegration` | string |  |
| `externalSourceSyncId` | string |  |
| `id` | string |  |
| `imageUrl` | string |  |
| `price` | string |  |
| `product` | string |  |
| `sku` | string |  |
| `team` | string |  |

## Native endpoint

Through the native TrackMage API, this operation is `POST /product_variants` (base URL `https://api.trackmage.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-product-variant.md) for the provider-specific parameters and requirements.

