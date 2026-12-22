# Middesk: Retrieve an order

Retrieves an order from your Middesk account.

```
POST https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Middesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": "string",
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
| `businessId` | string | yes | ID of the business that owns the order. |
| `id` | string | yes | ID of the order to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "businessId": "string",
      "completedAt": "string",
      "createdAt": "string",
      "id": "string",
      "monitoring": true,
      "object": "string",
      "package": "string",
      "product": "string",
      "requester": {},
      "status": "string",
      "subproducts": [
        "string"
      ],
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessId` | string |  |
| `completedAt` | string |  |
| `createdAt` | string |  |
| `id` | string |  |
| `monitoring` | boolean |  |
| `object` | string |  |
| `package` | string |  |
| `product` | string |  |
| `requester` | object |  |
| `status` | string |  |
| `subproducts` | array<string> |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Middesk API, this operation is `GET /businesses/:business_id/orders/:id` (base URL `https://api.middesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order.md) for the provider-specific parameters and requirements.

