# Extensiv 3PL Warehouse: Update Purchase Order

Updates an existing purchase order in Extensiv 3PL Warehouse.

```
PUT https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/update-purchase-order
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X PUT "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/update-purchase-order" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "$CONNECTION_ID",
  "purchaseOrderId": 1
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/update-purchase-order', {
  method: 'PUT',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    "purchaseOrderId": 1
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as JSON body fields ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchaseOrderId` | number | yes | Extensiv purchase order identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerId": 1,
      "id": 1,
      "poNumber": "string",
      "purchaseOrderId": 1,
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
| `id` | number | Updated purchase order identifier. |
| `poNumber` | string | Purchase order number. |
| `purchaseOrderId` | number | Extensiv purchase order identifier. |
| `status` | string | Purchase order status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `PUT /inventory/pos/{PO_id}` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-purchase-order.md) for the provider-specific parameters and requirements.

