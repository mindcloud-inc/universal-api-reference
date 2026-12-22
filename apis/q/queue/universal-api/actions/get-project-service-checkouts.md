# Queue: Get Project Service Checkouts

Retrieves service checkouts for a Queue project.

```
POST https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-project-service-checkouts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Queue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-project-service-checkouts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-project-service-checkouts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addonsPurchased": true,
      "archive": true,
      "cancelDate": "2026-05-07T12:00:00.000Z",
      "checkoutSessionId": "string",
      "completed": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "daysLeft": 1,
      "default": true,
      "disablePause": true,
      "id": "string",
      "monthsSinceCreation": 1,
      "paused": true,
      "pauseDate": "2026-05-07T12:00:00.000Z",
      "paypalSingleChargeData": {},
      "paypalSubscriptionData": {},
      "qty": 1,
      "retentionCouponUsed": true,
      "service": {},
      "servicePrice": {},
      "stripePaymentIntentId": "string",
      "stripeSubscriptionId": "string",
      "unsubscribedFeedback": "string",
      "unsubscribeReason": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addonsPurchased` | boolean |  |
| `archive` | boolean |  |
| `cancelDate` | date |  |
| `checkoutSessionId` | string |  |
| `completed` | boolean |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `daysLeft` | number |  |
| `default` | boolean |  |
| `disablePause` | boolean |  |
| `id` | string |  |
| `monthsSinceCreation` | number |  |
| `paused` | boolean |  |
| `pauseDate` | date |  |
| `paypalSingleChargeData` | object |  |
| `paypalSubscriptionData` | object |  |
| `qty` | number |  |
| `retentionCouponUsed` | boolean |  |
| `service` | object |  |
| `servicePrice` | object |  |
| `stripePaymentIntentId` | string |  |
| `stripeSubscriptionId` | string |  |
| `unsubscribedFeedback` | string |  |
| `unsubscribeReason` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Queue API, this operation is `GET projects/:project_id/service_checkouts` (base URL `https://app.usequeue.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-service-checkouts.md) for the provider-specific parameters and requirements.

