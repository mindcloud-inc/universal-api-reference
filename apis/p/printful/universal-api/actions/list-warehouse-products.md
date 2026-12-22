# Printful: List Warehouse Products

Retrieves warehouse products from your Printful account.

```
POST https://connect.mindcloud.co/v2/universal/apps/printful/actions/list-warehouse-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Printful `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printful/actions/list-warehouse-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printful/actions/list-warehouse-products/run', {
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
      "id": 1,
      "name": "Ava Chen",
      "quantity": 1,
      "variant_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `name` | string |  |
| `quantity` | number |  |
| `variant_id` | number |  |

## Native endpoint

Through the native Printful API, this operation is `GET /warehouse/products` (base URL `https://api.printful.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-warehouse-products.md) for the provider-specific parameters and requirements.

