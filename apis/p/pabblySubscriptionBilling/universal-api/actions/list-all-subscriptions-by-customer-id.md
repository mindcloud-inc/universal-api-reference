# Pabbly Subscription Billing: List All Subscriptions By Customer Id



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-subscriptions-by-customer-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-subscriptions-by-customer-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-subscriptions-by-customer-id/run', {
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
| `billingCycle` | string | no | Supported value: onetime,lifetime,specific |
| `billingPeriod` | string | no | Supported value: w,m,y |
| `customerId` | string | no | Pabbly Customer ID. |
| `planId` | string | no | Uniquely identifies the plan. |
| `productId` | string | no | Uniquely identifies the product. |
| `status` | string | no | Supported subscription status such as live, pending, cancelled, expired, dunning, trial, nonrenewing, unpaid, or paused. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addons": [
        {
          "adjustedAmount": 1,
          "associatePlans": "string",
          "billingCycle": 1,
          "billingPeriod": 1,
          "categoryArray": [
            "string"
          ],
          "code": "string",
          "id": "string",
          "name": "Ava Chen",
          "plansArray": "string",
          "price": 1,
          "productId": "string",
          "quantity": 1,
          "userId": "string"
        }
      ],
      "currencySymbol": "string",
      "gatewayType": "string",
      "paymentMethod": "string",
      "paymentTerms": "string",
      "plan": {
        "billingCycle": 1,
        "billingCycleNum": 1,
        "billingPeriod": 1,
        "billingPeriodNum": 1,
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
        "updatedAt": "2026-05-07T12:00:00.000Z",
        "userId": "string"
      },
      "setupFee": 1,
      "taxable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addons[].adjustedAmount` | number |  |
| `addons[].associatePlans` | string |  |
| `addons[].billingCycle` | number |  |
| `addons[].billingPeriod` | number |  |
| `addons[].categoryArray[]` | string |  |
| `addons[].code` | string |  |
| `addons[].id` | string |  |
| `addons[].name` | string |  |
| `addons[].plansArray` | string |  |
| `addons[].price` | number |  |
| `addons[].productId` | string |  |
| `addons[].quantity` | number |  |
| `addons[].userId` | string |  |
| `currencySymbol` | string |  |
| `gatewayType` | string |  |
| `paymentMethod` | string |  |
| `paymentTerms` | string |  |
| `plan.billingCycle` | number |  |
| `plan.billingCycleNum` | number |  |
| `plan.billingPeriod` | number |  |
| `plan.billingPeriodNum` | number |  |
| `plan.createdAt` | date |  |
| `plan.id` | string |  |
| `plan.planActive` | boolean |  |
| `plan.planCode` | string |  |
| `plan.planDescription` | string |  |
| `plan.planName` | string |  |
| `plan.price` | number |  |
| `plan.productId` | string |  |
| `plan.setupFee` | number |  |
| `plan.trialPeriod` | number |  |
| `plan.updatedAt` | date |  |
| `plan.userId` | string |  |
| `setupFee` | number |  |
| `taxable` | boolean |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `GET /v1/subscriptions/:customerId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-all-subscriptions-by-customer-id.md) for the provider-specific parameters and requirements.

