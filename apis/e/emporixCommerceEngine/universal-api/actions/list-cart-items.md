# Emporix Commerce Engine: List Cart Items

Retrieves items in a cart from Emporix Commerce Engine.

```
POST https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/list-cart-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emporix Commerce Engine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/list-cart-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cartId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/list-cart-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cartId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cartId` | string | yes | The unique ID of the cart whose items should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calculatedPrice": {},
      "effectiveQuantity": 1,
      "id": "string",
      "itemYrn": "string",
      "metadata": {},
      "product": {},
      "quantity": 1,
      "totalTax": 1,
      "type": "string",
      "unitPrice": {},
      "yrn": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calculatedPrice` | object |  |
| `effectiveQuantity` | number |  |
| `id` | string |  |
| `itemYrn` | string |  |
| `metadata` | object |  |
| `product` | object |  |
| `quantity` | number |  |
| `totalTax` | number |  |
| `type` | string |  |
| `unitPrice` | object |  |
| `yrn` | string |  |

## Native endpoint

Through the native Emporix Commerce Engine API, this operation is `GET /cart/{{credentials.tenantId}}/carts/:cartId/items` (base URL `https://api.emporix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cart-items.md) for the provider-specific parameters and requirements.

