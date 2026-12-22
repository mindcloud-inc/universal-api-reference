# EasyPost: Buy Order

Purchases an existing order in EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/buy-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/buy-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "carrier": "string",
    "id": "string",
    "service": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/buy-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "carrier": "string",
      "id": "string",
      "service": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `carrier` | string | yes | Carrier to use when buying the order, such as FedEx. |
| `id` | string | yes | EasyPost Order ID, beginning with order_. |
| `service` | string | yes | Carrier service to use when buying the order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "isReturn": true,
      "messages": [
        {}
      ],
      "mode": "string",
      "object": "string",
      "rates": [
        {}
      ],
      "reference": "string",
      "shipments": [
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
| `id` | string |  |
| `isReturn` | boolean |  |
| `messages` | array<object> |  |
| `mode` | string |  |
| `object` | string |  |
| `rates` | array<object> |  |
| `reference` | string |  |
| `shipments` | array<object> |  |

## Native endpoint

Through the native EasyPost API, this operation is `POST /orders/:id/buy` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/buy-order.md) for the provider-specific parameters and requirements.

