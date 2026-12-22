# Handwrite: Get Order

Retrieves an order from Handwrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/handwrite/actions/get-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Handwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handwrite/actions/get-order/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handwrite/actions/get-order/run', {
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
| `orderId` | string | yes | The Handwrite order ID returned by the send endpoint or visible in the Handwrite app. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "card": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "environment": "string",
      "from": {},
      "handwriting": "string",
      "message": "string",
      "meta": {},
      "origin": "string",
      "proofs": [
        {}
      ],
      "status": "string",
      "to": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | Handwrite order ID. |
| `card` | string | Selected stationery ID. |
| `createdAt` | date | Order creation timestamp. |
| `environment` | string | Handwrite environment for the order. |
| `from` | object | Sender object stored on the order. |
| `handwriting` | string | Selected handwriting ID. |
| `message` | string | Letter message text. |
| `meta` | object | Additional metadata returned by Handwrite. |
| `origin` | string | Order creation origin. |
| `proofs` | array<object> | Proof image records when available. |
| `status` | string | Order status such as processing, written, complete, problem, or cancelled. |
| `to` | object | Recipient object stored on the order. |

## Native endpoint

Through the native Handwrite API, this operation is `GET /order/:orderId` (base URL `https://api.handwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order.md) for the provider-specific parameters and requirements.

