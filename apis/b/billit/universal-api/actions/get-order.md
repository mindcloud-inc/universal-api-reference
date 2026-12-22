# Billit: Get Order

Retrieves a Billit order by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderID` | number | yes | Billit OrderID returned when the invoice or order was created. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Customer": {},
      "IsSent": true,
      "OrderID": 1,
      "OrderLines": [
        {}
      ],
      "OrderNumber": "string",
      "OrderStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Customer` | object | Customer party linked to the order. |
| `IsSent` | boolean | Whether the Billit order is marked as sent/exported. |
| `OrderID` | number | Billit order identifier. |
| `OrderLines` | array<object> | Order lines on the Billit order. |
| `OrderNumber` | string | Human-readable Billit order number. |
| `OrderStatus` | string | Current Billit order status. |

## Native endpoint

Through the native Billit API, this operation is `GET /v1/orders/:orderID` (base URL `https://api.sandbox.billit.be`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order.md) for the provider-specific parameters and requirements.

