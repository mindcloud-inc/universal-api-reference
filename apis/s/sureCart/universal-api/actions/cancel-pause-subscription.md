# SureCart: Cancel/Pause Subscription



```
POST https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/cancel-pause-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SureCart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/cancel-pause-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "cc7985b7-6738-45e2-8910-146bc0582404"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/cancel-pause-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "cc7985b7-6738-45e2-8910-146bc0582404"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The subscription ID to cancel or pause. Example: `cc7985b7-6738-45e2-8910-146bc0582404`. |
| `cancelBehavior` | string | no | Optional cancellation strategy: immediate or pending. Example: `pending`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription.cancellationAct.comment` | string | no | Optional cancellation comment. Example: `Pausing from MindCloud test action`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelAtPeriodEnd": true,
      "createdAt": 1,
      "currency": "string",
      "currentCancellationAct": "string",
      "currentPeriod": "string",
      "currentPeriodEndAt": 1,
      "currentPeriodStartAt": 1,
      "customer": "string",
      "endBehavior": "string",
      "id": "string",
      "liveMode": true,
      "manualPayment": true,
      "metadata": {},
      "object": "string",
      "pendingUpdate": {},
      "portalUrl": "https://example.com",
      "price": "string",
      "purchase": "string",
      "quantity": 1,
      "status": "string",
      "subtotalAmount": 1,
      "taxEnabled": true,
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelAtPeriodEnd` | boolean |  |
| `createdAt` | number |  |
| `currency` | string |  |
| `currentCancellationAct` | string |  |
| `currentPeriod` | string |  |
| `currentPeriodEndAt` | number |  |
| `currentPeriodStartAt` | number |  |
| `customer` | string |  |
| `endBehavior` | string |  |
| `id` | string |  |
| `liveMode` | boolean |  |
| `manualPayment` | boolean |  |
| `metadata` | object |  |
| `object` | string |  |
| `pendingUpdate` | object |  |
| `portalUrl` | string |  |
| `price` | string |  |
| `purchase` | string |  |
| `quantity` | number |  |
| `status` | string |  |
| `subtotalAmount` | number |  |
| `taxEnabled` | boolean |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native SureCart API, this operation is `PATCH v1/subscriptions/:id/cancel` (base URL `https://api.surecart.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-pause-subscription.md) for the provider-specific parameters and requirements.

