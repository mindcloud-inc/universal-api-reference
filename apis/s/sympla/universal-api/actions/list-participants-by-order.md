# Sympla: List Participants By Order

Retrieves participants from Sympla for a specific order.

```
POST https://connect.mindcloud.co/v2/universal/apps/sympla/actions/list-participants-by-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sympla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sympla/actions/list-participants-by-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string",
    "orderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sympla/actions/list-participants-by-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string",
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
| `eventId` | string | yes | Unique identifier of the event. |
| `orderId` | string | yes | Unique identifier of the order within the event. |
| `fields` | string | no | Optional comma-separated response fields to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "pagination": {},
      "sort": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `pagination` | object |  |
| `sort` | object |  |

## Native endpoint

Through the native Sympla API, this operation is `GET /events/:eventId/orders/:orderId/participants` (base URL `https://api.sympla.com.br/public/v1.5.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-participants-by-order.md) for the provider-specific parameters and requirements.

