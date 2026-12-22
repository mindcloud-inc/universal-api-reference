# Emporix Commerce Engine: Update Order Status

Updates a sales order status in Emporix Commerce Engine.

```
POST https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/update-order-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emporix Commerce Engine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/update-order-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/update-order-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | yes | The unique ID of the sales order whose status should be updated. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Emporix Commerce Engine API returns.

## Native endpoint

Through the native Emporix Commerce Engine API, this operation is `POST /order-v2/{{credentials.tenantId}}/salesorders/:orderId/transitions` (base URL `https://api.emporix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-order-status.md) for the provider-specific parameters and requirements.

