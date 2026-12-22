# Extensiv 3PL Warehouse: Deallocate Order

Deallocates an order in Extensiv 3PL Warehouse.

```
PUT https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/deallocate-order
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X PUT "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/deallocate-order" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "$CONNECTION_ID",
  "orderId": 1
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/deallocate-order', {
  method: 'PUT',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    "orderId": 1
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as JSON body fields ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | number | yes | Extensiv order identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "orderId": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider status message. |
| `orderId` | number | Deallocated order identifier. |
| `status` | string | Deallocation status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `PUT /orders/{order_id}/deallocator` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/deallocate-order.md) for the provider-specific parameters and requirements.

