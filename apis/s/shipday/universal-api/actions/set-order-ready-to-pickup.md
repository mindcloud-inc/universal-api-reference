# Shipday: Set Order Ready to Pickup

Marks an existing order ready for pickup in Shipday.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipday/actions/set-order-ready-to-pickup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipday/actions/set-order-ready-to-pickup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "44865172",
    "readyToPickup": "true"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipday/actions/set-order-ready-to-pickup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "44865172",
      "readyToPickup": "true"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | number | yes | Shipday order ID used in the request path. Example: `44865172`. |
| `readyToPickup` | boolean | yes | Pickup-ready status sent in the request body. Example: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Shipday API returns.

## Native endpoint

Through the native Shipday API, this operation is `PUT /orders/:orderId/meta` (base URL `https://api.shipday.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-order-ready-to-pickup.md) for the provider-specific parameters and requirements.

