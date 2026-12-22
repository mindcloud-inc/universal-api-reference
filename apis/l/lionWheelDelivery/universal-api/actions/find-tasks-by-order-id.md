# LionWheel Delivery: Find Tasks by Order ID

Finds tasks in LionWheel Delivery by order ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/lionWheelDelivery/actions/find-tasks-by-order-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LionWheel Delivery `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lionWheelDelivery/actions/find-tasks-by-order-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lionWheelDelivery/actions/find-tasks-by-order-id/run', {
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
| `orderId` | string | yes | The external order ID to search for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tasks": [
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
| `tasks` | array<object> | Tasks matching the external order ID. |

## Native endpoint

Through the native LionWheel Delivery API, this operation is `GET /tasks/by_order_id/:order_id` (base URL `https://test.lionwheel.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-tasks-by-order-id.md) for the provider-specific parameters and requirements.

