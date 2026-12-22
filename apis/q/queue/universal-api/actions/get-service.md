# Queue: Get Service

Retrieves a service from Queue.

```
POST https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-service/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Queue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serviceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `serviceId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "addon": true,
      "cancelAtPeriodEnd": true,
      "checkoutLink": "https://example.com",
      "couponId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "defaultPrice": "string",
      "description": "string",
      "disablePause": true,
      "disableQuantity": true,
      "id": "string",
      "limitPausing": 1,
      "minimumMonths": 1,
      "position": 1,
      "previewImage": "string",
      "requirePaymentMethod": true,
      "servicePrices": [
        {}
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `addon` | boolean |  |
| `cancelAtPeriodEnd` | boolean |  |
| `checkoutLink` | string |  |
| `couponId` | string |  |
| `createdAt` | date |  |
| `defaultPrice` | string |  |
| `description` | string |  |
| `disablePause` | boolean |  |
| `disableQuantity` | boolean |  |
| `id` | string |  |
| `limitPausing` | number |  |
| `minimumMonths` | number |  |
| `position` | number |  |
| `previewImage` | string |  |
| `requirePaymentMethod` | boolean |  |
| `servicePrices` | array<object> |  |
| `title` | string |  |

## Native endpoint

Through the native Queue API, this operation is `GET services/:service_id` (base URL `https://app.usequeue.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-service.md) for the provider-specific parameters and requirements.

