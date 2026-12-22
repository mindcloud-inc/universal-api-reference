# Universe: List Event Discount Codes

Retrieves discount codes for a specific Universe event.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-discount-codes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-discount-codes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListEventDiscountCodes($eventId: ID!, $searchQuery: String) {\n  eventDiscountCodes(listingId: $eventId, searchQuery: $searchQuery) {\n    nodes {\n      id\n      code\n      state\n      quantity\n      remaining\n      used\n      percent\n      fixed\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-event-discount-codes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListEventDiscountCodes($eventId: ID!, $searchQuery: String) {\n  eventDiscountCodes(listingId: $eventId, searchQuery: $searchQuery) {\n    nodes {\n      id\n      code\n      state\n      quantity\n      remaining\n      used\n      percent\n      fixed\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query or mutation document to execute. The default is an event discount-code example for this action. Default: `query ListEventDiscountCodes($eventId: ID!, $searchQuery: String) {\n  eventDiscountCodes(listingId: $eventId, searchQuery: $searchQuery) {\n    nodes {\n      id\n      code\n      state\n      quantity\n      remaining\n      used\n      percent\n      fixed\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables as a JSON object string for the default discount-code query. Default: `{"eventId":"EVENT_ID","searchQuery":""}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-discount-codes.md) for the provider-specific parameters and requirements.

