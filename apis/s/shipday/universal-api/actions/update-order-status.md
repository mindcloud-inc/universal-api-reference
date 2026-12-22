# Shipday: Update Order Status

Updates an existing order status in Shipday.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipday/actions/update-order-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipday/actions/update-order-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "44865172",
    "status": "STARTED"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipday/actions/update-order-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "44865172",
      "status": "STARTED"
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
| `status` | string | yes | Delivery status value sent in the request body. Example: `STARTED`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "orderId": 1,
      "response": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `orderId` | number | Shipday order ID returned after the status update. |
| `response` | string | Shipday status-update confirmation message. |
| `success` | boolean | Whether the status update succeeded. |

## Native endpoint

Through the native Shipday API, this operation is `PUT /orders/:orderId/status` (base URL `https://api.shipday.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-order-status.md) for the provider-specific parameters and requirements.

