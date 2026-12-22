# B2B Wave: List Product Discounts

Retrieves product discounts from B2B Wave.

```
POST https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-product-discounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a B2B Wave `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-product-discounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-product-discounts/run', {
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
      "from_quantity": "string",
      "id": 1,
      "percentage": "string",
      "price": "string",
      "pricelist_id": 1,
      "product_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `from_quantity` | string |  |
| `id` | number |  |
| `percentage` | string |  |
| `price` | string |  |
| `pricelist_id` | number |  |
| `product_id` | number |  |

## Native endpoint

Through the native B2B Wave API, this operation is `GET /product_discounts` (base URL `{{credentials.storeUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-product-discounts.md) for the provider-specific parameters and requirements.

