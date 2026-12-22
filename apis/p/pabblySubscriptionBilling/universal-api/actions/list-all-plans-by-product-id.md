# Pabbly Subscription Billing: List All Plans By Product ID



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-plans-by-product-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-plans-by-product-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-plans-by-product-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingCycle": 1,
      "billingCycleNum": 1,
      "billingPeriod": 1,
      "billingPeriodNum": 1,
      "checkoutPage": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "planActive": true,
      "planCode": "string",
      "planDescription": "string",
      "planName": "Ava Chen",
      "price": 1,
      "productId": "string",
      "setupFee": 1,
      "trialPeriod": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingCycle` | number |  |
| `billingCycleNum` | number |  |
| `billingPeriod` | number |  |
| `billingPeriodNum` | number |  |
| `checkoutPage` | number |  |
| `createdAt` | date |  |
| `id` | string |  |
| `planActive` | boolean |  |
| `planCode` | string |  |
| `planDescription` | string |  |
| `planName` | string |  |
| `price` | number |  |
| `productId` | string |  |
| `setupFee` | number |  |
| `trialPeriod` | number |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `GET /v1/plans/:productId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-all-plans-by-product-id.md) for the provider-specific parameters and requirements.

