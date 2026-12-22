# Universe: Get Order Item

Retrieves a specific order item from Universe.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-order-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-order-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query GetOrderItem($orderItemId: ID!) {\n  orderItem(id: $orderItemId) {\n    id\n    name\n    state\n    checkInState\n    qrCode\n    firstName\n    lastName\n    order {\n      id\n      ref\n      state\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-order-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query GetOrderItem($orderItemId: ID!) {\n  orderItem(id: $orderItemId) {\n    id\n    name\n    state\n    checkInState\n    qrCode\n    firstName\n    lastName\n    order {\n      id\n      ref\n      state\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query or mutation document to execute. The default is an order item detail example for this action. Default: `query GetOrderItem($orderItemId: ID!) {\n  orderItem(id: $orderItemId) {\n    id\n    name\n    state\n    checkInState\n    qrCode\n    firstName\n    lastName\n    order {\n      id\n      ref\n      state\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables as a JSON object string for the default order item query. Default: `{"orderItemId":"ORDER_ITEM_ID"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-item.md) for the provider-specific parameters and requirements.

