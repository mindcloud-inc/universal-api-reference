# Universe: List Event Orders

Retrieves orders for a specific Universe event.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListEventOrders($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    orders {\n      nodes {\n        id\n        ref\n        state\n        createdAt\n        updatedAt\n        validOrderItemsCount\n        orderItems {\n          nodes {\n            id\n            name\n            state\n            checkInState\n            qrCode\n          }\n        }\n      }\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListEventOrders($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    orders {\n      nodes {\n        id\n        ref\n        state\n        createdAt\n        updatedAt\n        validOrderItemsCount\n        orderItems {\n          nodes {\n            id\n            name\n            state\n            checkInState\n            qrCode\n          }\n        }\n      }\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query or mutation document to execute. The default is an event orders example for this action. Default: `query ListEventOrders($eventId: ID!) {\n  event(id: $eventId) {\n    id\n    title\n    orders {\n      nodes {\n        id\n        ref\n        state\n        createdAt\n        updatedAt\n        validOrderItemsCount\n        orderItems {\n          nodes {\n            id\n            name\n            state\n            checkInState\n            qrCode\n          }\n        }\n      }\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables as a JSON object string for the default orders query. Default: `{"eventId":"EVENT_ID"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-orders.md) for the provider-specific parameters and requirements.

