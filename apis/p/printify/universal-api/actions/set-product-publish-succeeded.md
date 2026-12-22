# Printify: Set Product Publish Succeeded

Marks a product publish as succeeded in Printify.

```
POST https://connect.mindcloud.co/v2/universal/apps/printify/actions/set-product-publish-succeeded/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Printify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printify/actions/set-product-publish-succeeded/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "product_id": "69d9640a80a288b139051dcc",
    "shop_id": "27141936",
    "external": {
      "id": "external-product-69d9640a80a288b139051dcc",
      "handle": "https://example.com/products/69d9640a80a288b139051dcc"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printify/actions/set-product-publish-succeeded/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "product_id": "69d9640a80a288b139051dcc",
      "shop_id": "27141936",
      "external": {"id":"external-product-69d9640a80a288b139051dcc","handle":"https://example.com/products/69d9640a80a288b139051dcc"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | string | yes | Printify product id. Default: `69d9640a80a288b139051dcc`. |
| `shop_id` | number | yes | Printify shop id. Default: `27141936`. |
| `external` | object | yes | External sales-channel product reference object with id and handle. Default: `{"id":"external-product-69d9640a80a288b139051dcc","handle":"https://example.com/products/69d9640a80a288b139051dcc"}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |

## Native endpoint

Through the native Printify API, this operation is `POST /shops/:shop_id/products/:product_id/publishing_succeeded.json` (base URL `https://api.printify.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-product-publish-succeeded.md) for the provider-specific parameters and requirements.

