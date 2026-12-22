# ShopWired: List product choices

Retrieves choices for a product from ShopWired.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/list-product-choices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShopWired `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/list-product-choices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/list-product-choices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | number | yes | ID of the product. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "costPrice": 1,
      "customPrice": 1,
      "id": 1,
      "set": {
        "id": 1,
        "name": "Ava Chen"
      },
      "value": {
        "id": 1,
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `costPrice` | number |  |
| `customPrice` | number |  |
| `id` | number |  |
| `set.id` | number |  |
| `set.name` | string |  |
| `value.id` | number |  |
| `value.name` | string |  |

## Native endpoint

Through the native ShopWired API, this operation is `GET /products/{product_id}/choices` (base URL `https://api.ecommerceapi.uk/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-product-choices.md) for the provider-specific parameters and requirements.

