# Shopkit: Update Product Option

Updates an existing product option in Shopkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-product-option/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-product-option/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-product-option/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "barcode": "string",
      "id": 1,
      "id_variant_1": 1,
      "id_variant_2": 1,
      "image": {},
      "price": 1,
      "reference": "string",
      "stock": 1,
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `barcode` | string |  |
| `id` | number |  |
| `id_variant_1` | number |  |
| `id_variant_2` | number |  |
| `image` | object |  |
| `price` | number |  |
| `reference` | string |  |
| `stock` | number |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Shopkit API, this operation is `PUT /product/:id/option/:id_option` (base URL `https://api.shopk.it/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product-option.md) for the provider-specific parameters and requirements.

