# Extensiv 3PL Warehouse: List Orders

Retrieves orders from Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-orders/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rql` | string | no | Optional Extensiv RQL expression for server-side filtering. |
| `detail` | string | no | Optional order detail level. |
| `itemDetail` | string | no | Optional order item detail level. |
| `markForListId` | number | no | Optional mark-for list identifier. |
| `skuList` | string | no | Optional comma-separated SKU list. |
| `skuContains` | string | no | Optional SKU substring filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerId": 1,
      "externalId": "string",
      "orderId": 1,
      "referenceNum": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerId` | number | Customer identifier. |
| `externalId` | string | External order identifier. |
| `orderId` | number | Extensiv order identifier. |
| `referenceNum` | string | Order reference number. |
| `status` | string | Order status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /orders` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

