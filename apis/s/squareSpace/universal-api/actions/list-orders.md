# SquareSpace: List Orders

Retrieves orders from Squarespace.

```
POST https://connect.mindcloud.co/v2/universal/apps/squareSpace/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SquareSpace `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/squareSpace/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/squareSpace/actions/list-orders/run', {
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
| `customerId` | string | no | Filter orders by customer profile ID. |
| `fulfillmentStatus` | list<string> | no | Filter orders by fulfillment status. One of: `CANCELED`, `FULFILLED`, `PENDING`. |
| `modifiedAfter` | date | no | Return orders modified after this datetime. |
| `modifiedBefore` | date | no | Return orders modified before this datetime. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "result": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object | Pagination metadata including next cursor. |
| `result` | array<object> | Order rows returned by Retrieve All Orders. |

## Native endpoint

Through the native SquareSpace API, this operation is `GET /1.0/commerce/orders` (base URL `https://api.squarespace.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

