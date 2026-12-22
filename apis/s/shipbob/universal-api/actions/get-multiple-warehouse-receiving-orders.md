# ShipBob: Get Multiple Warehouse Receiving Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/get-multiple-warehouse-receiving-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShipBob `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/get-multiple-warehouse-receiving-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/get-multiple-warehouse-receiving-orders/run', {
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
| `purchaseOrderNumbers` | string | no | Accepts multiple values as an array. |
| `statuses` | list | no | Accepts multiple values as an array. |
| `ids[]` | array<string> | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ShipBob API returns.

## Native endpoint

Through the native ShipBob API, this operation is `GET 2026-07/receiving` (base URL `https://{{credentials.apiSubdomain}}.shipbob.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-multiple-warehouse-receiving-orders.md) for the provider-specific parameters and requirements.

