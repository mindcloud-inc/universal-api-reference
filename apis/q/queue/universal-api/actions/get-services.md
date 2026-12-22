# Queue: Get Services

Retrieves services from Queue.

```
POST https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Queue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-services/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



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

Through the native Queue API, this operation is `GET services` (base URL `https://app.usequeue.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-services.md) for the provider-specific parameters and requirements.

