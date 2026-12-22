# Fiddle: List Purchase Orders

Retrieves purchase order records from Fiddle.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-purchase-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiddle `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-purchase-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-purchase-orders/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `supplierId` | string | no | Supplier ID filter |
| `status` | string | no | Status filter |

## Response

```json
{
  "success": true,
  "data": [
    {
      "purchaseOrders": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `purchaseOrders[]` | array<object> |  |
| `purchaseOrders[].createdAt` | date |  |
| `purchaseOrders[].id` | string |  |
| `purchaseOrders[].notes` | string |  |
| `purchaseOrders[].purchaseOrderNumber` | string |  |
| `purchaseOrders[].status` | string |  |
| `purchaseOrders[].supplier` | object |  |
| `purchaseOrders[].supplier.id` | string |  |
| `purchaseOrders[].supplier.name` | string |  |
| `purchaseOrders[].supplierId` | string |  |
| `purchaseOrders[].updatedAt` | date |  |

## Native endpoint

Through the native Fiddle API, this operation is `GET /purchase-orders` (base URL `https://fiddle.io/rest/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-purchase-orders.md) for the provider-specific parameters and requirements.

