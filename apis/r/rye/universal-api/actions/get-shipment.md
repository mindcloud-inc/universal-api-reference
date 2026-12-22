# Rye: Get Shipment

Retrieves a shipment from Rye.

```
POST https://connect.mindcloud.co/v2/universal/apps/rye/actions/get-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rye `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rye/actions/get-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rye/actions/get-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The shipment id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkoutIntentId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "externalId": "string",
      "id": "string",
      "marketplaceOrderId": "string",
      "shippedAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "tracking": {},
      "trackingEvents": [
        {}
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkoutIntentId` | string |  |
| `createdAt` | date |  |
| `externalId` | string |  |
| `id` | string |  |
| `marketplaceOrderId` | string |  |
| `shippedAt` | date |  |
| `status` | string |  |
| `tracking` | object |  |
| `trackingEvents` | array<object> |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Rye API, this operation is `GET /api/v1/shipments/{id}` (base URL `https://staging.api.rye.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipment.md) for the provider-specific parameters and requirements.

