# BigCommerce: Update Product Metafield



```
POST https://connect.mindcloud.co/v2/universal/apps/bigcommerce/actions/update-product-metafield/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigcommerce/actions/update-product-metafield/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string",
    "key": "string",
    "value": "string",
    "namespace": "Ava Chen",
    "permissionSet": "string",
    "metafieldId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigcommerce/actions/update-product-metafield/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string",
      "key": "string",
      "value": "string",
      "namespace": "Ava Chen",
      "permissionSet": "string",
      "metafieldId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes |  |
| `key` | string | yes |  |
| `value` | string | yes |  |
| `namespace` | string | yes |  |
| `permissionSet` | list<string> | yes |  |
| `description` | string | no |  |
| `metafieldId` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BigCommerce API returns.

## Native endpoint

Through the native BigCommerce API, this operation is `PUT /v3/catalog/products/:productId/metafields/:metafieldId` (base URL `https://api.bigcommerce.com/stores/{{credentials.storeHash}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product-metafield.md) for the provider-specific parameters and requirements.

