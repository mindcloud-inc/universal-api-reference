# PayWhirl: Update Subscription

Updates an existing subscription in PayWhirl.

```
POST https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/update-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PayWhirl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/update-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/update-subscription/run', {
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
      "cancelAtPeriodEnd": 1,
      "createdAt": "string",
      "currentPeriodEnd": 1,
      "currentPeriodStart": 1,
      "customerId": 1,
      "deletedAt": "string",
      "id": 1,
      "installmentPlan": 1,
      "installmentsLeft": 1,
      "planId": 1,
      "quantity": 1,
      "trialEnd": 1,
      "trialStart": 1,
      "updatedAt": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelAtPeriodEnd` | number |  |
| `createdAt` | string |  |
| `currentPeriodEnd` | number |  |
| `currentPeriodStart` | number |  |
| `customerId` | number |  |
| `deletedAt` | string |  |
| `id` | number |  |
| `installmentPlan` | number |  |
| `installmentsLeft` | number |  |
| `planId` | number |  |
| `quantity` | number |  |
| `trialEnd` | number |  |
| `trialStart` | number |  |
| `updatedAt` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native PayWhirl API, this operation is `POST /update/subscription` (base URL `https://api.paywhirl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subscription.md) for the provider-specific parameters and requirements.

