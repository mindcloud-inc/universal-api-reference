# Extensiv 3PL Warehouse: Get Purchase Order

Retrieves a purchase order from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-purchase-order
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-purchase-order?connectionId=$CONNECTION_ID&purchaseOrderId=1" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "purchaseOrderId": "1"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-purchase-order?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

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
| `id` | number | Purchase order identifier. |
| `poNumber` | string | Purchase order number. |
| `purchaseOrderId` | number | Extensiv purchase order identifier. |
| `status` | string | Purchase order status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /inventory/pos/:PO_id` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-purchase-order.md) for the provider-specific parameters and requirements.

