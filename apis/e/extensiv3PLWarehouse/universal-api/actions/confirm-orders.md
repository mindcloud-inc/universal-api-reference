# Extensiv 3PL Warehouse: Confirm Orders

Confirms orders in Extensiv 3PL Warehouse.

```
PUT https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/confirm-orders
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X PUT "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/confirm-orders" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "$CONNECTION_ID"
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/confirm-orders', {
  method: 'PUT',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId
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
| `id` | number | Batch confirmation result identifier. |
| `message` | string | Provider status message. |
| `orderId` | number | Confirmed order identifier. |
| `status` | string | Confirmation status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `POST /orders/confirmer` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/confirm-orders.md) for the provider-specific parameters and requirements.

