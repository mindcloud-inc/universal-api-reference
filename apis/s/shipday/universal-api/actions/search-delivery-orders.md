# Shipday: Search Delivery Orders

Finds delivery orders in Shipday by query filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipday/actions/search-delivery-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipday/actions/search-delivery-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipday/actions/search-delivery-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startTime` | date | no | Start timestamp for the delivery-order query window. Example: `2020-01-01T00:00:00Z`. |
| `endTime` | date | no | End timestamp for the delivery-order query window. Example: `2021-04-11T23:59:59Z`. |
| `orderStatus` | string | no | Order-status filter applied to the query. Example: `ALREADY_DELIVERED`. |
| `startCursor` | number | no | Start cursor for the returned order range. Example: `1`. |
| `endCursor` | number | no | End cursor for the returned order range. Example: `3`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Shipday API returns.

## Native endpoint

Through the native Shipday API, this operation is `POST /orders/query` (base URL `https://api.shipday.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-delivery-orders.md) for the provider-specific parameters and requirements.

