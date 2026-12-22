# STEL Order: List Product Warehouses

Retrieves a list of product warehouses from STEL Order.

```
POST https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-product-warehouses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STEL Order `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-product-warehouses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-product-warehouses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "deleted": true,
      "item-id": 1,
      "item-path": "string",
      "minimum-stock": 1,
      "real-stock": 1,
      "virtual-stock": 1,
      "warehouse-id": 1,
      "warehouse-path": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `item-id` | number |  |
| `item-path` | string |  |
| `minimum-stock` | number |  |
| `real-stock` | number |  |
| `virtual-stock` | number |  |
| `warehouse-id` | number |  |
| `warehouse-path` | string |  |

## Native endpoint

Through the native STEL Order API, this operation is `GET /productWarehouses` (base URL `https://app.stelorder.com/app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-product-warehouses.md) for the provider-specific parameters and requirements.

