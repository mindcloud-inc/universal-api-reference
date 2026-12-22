# Shipday: Assign Order to Driver

Assigns an existing order to a driver in Shipday.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipday/actions/assign-order-to-driver/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipday/actions/assign-order-to-driver/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "44865172",
    "carrierId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipday/actions/assign-order-to-driver/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "44865172",
      "carrierId": 1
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
| `carrierId` | number | yes | Shipday carrier ID used in the request path. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
| `response` | string | Provider message returned after assignment. |
| `success` | boolean | Whether the order assignment succeeded. |

## Native endpoint

Through the native Shipday API, this operation is `PUT /orders/assign/:orderId/:carrierId` (base URL `https://api.shipday.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/assign-order-to-driver.md) for the provider-specific parameters and requirements.

