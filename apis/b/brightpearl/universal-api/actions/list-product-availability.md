# Brightpearl: List Product Availability



```
POST https://connect.mindcloud.co/v2/universal/apps/brightpearl/actions/list-product-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brightpearl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brightpearl/actions/list-product-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productIds": "100-120,130"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brightpearl/actions/list-product-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productIds": "100-120,130"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productIds` | string | yes | A single ID, comma-separated IDs, or ranges. Example: `100-120,130`. |
| `includeOptional` | list<string> | no | One of: `allocatedOrders`, `allocatedTransfers`, `breakDownByLocation`, `onOrder`. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allocatedToOrders": {},
      "allocatedToTransfers": {},
      "id": 1,
      "total": {
        "allocated": 1,
        "inStock": 1,
        "inTransit": 1,
        "onHand": 1,
        "onOrder": {
          "shipped": 1,
          "total": 1
        }
      },
      "warehouses": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allocatedToOrders` | object |  |
| `allocatedToTransfers` | object |  |
| `id` | number |  |
| `total` | object |  |
| `total.allocated` | number |  |
| `total.inStock` | number |  |
| `total.inTransit` | number |  |
| `total.onHand` | number |  |
| `total.onOrder` | object |  |
| `total.onOrder.shipped` | number |  |
| `total.onOrder.total` | number |  |
| `warehouses` | object |  |

## Native endpoint

Through the native Brightpearl API, this operation is `GET /warehouse-service/product-availability/:productIds` (base URL `https://{{credentials.apiDomain}}/public-api/{{credentials.account}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-product-availability.md) for the provider-specific parameters and requirements.

