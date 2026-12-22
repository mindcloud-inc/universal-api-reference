# Universe: Check In Order Item

Checks in a specific Universe order item.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/check-in-order-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/check-in-order-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "mutation CheckInOrderItem($input: OrderItemCheckInInput!) {\n  orderItemCheckIn(input: $input) {\n    errors\n    orderItem {\n      id\n      checkInState\n      state\n      qrCode\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/check-in-order-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "mutation CheckInOrderItem($input: OrderItemCheckInInput!) {\n  orderItemCheckIn(input: $input) {\n    errors\n    orderItem {\n      id\n      checkInState\n      state\n      qrCode\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query or mutation document to execute. The default is an order-item check-in mutation for this action. Default: `mutation CheckInOrderItem($input: OrderItemCheckInInput!) {\n  orderItemCheckIn(input: $input) {\n    errors\n    orderItem {\n      id\n      checkInState\n      state\n      qrCode\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables as a JSON object string for the default check-in mutation. Default: `{"input":{"id":"ORDER_ITEM_ID"}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkInState": "string",
      "errors": [
        "string"
      ],
      "id": "string",
      "orderItem": {},
      "orderItemCheckIn": {},
      "qrCode": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkInState` | string | Check-in state. |
| `errors` | array<string> | Mutation errors if present. |
| `id` | string | Order item id. |
| `orderItem` | object | Updated order item ticket. |
| `orderItemCheckIn` | object | Check-in mutation result. |
| `qrCode` | string | Order item QR code. |
| `state` | string | Order item state. |

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-in-order-item.md) for the provider-specific parameters and requirements.

