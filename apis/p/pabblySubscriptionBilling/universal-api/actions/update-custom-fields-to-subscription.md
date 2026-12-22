# Pabbly Subscription Billing: Update Custom Fields to Subscription



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/update-custom-fields-to-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/update-custom-fields-to-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/update-custom-fields-to-subscription/run', {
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
      "plan": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "currencyCode": "string",
        "currencySymbol": "string",
        "customPaymentTerm": 1,
        "failedPaymentGateway": "string",
        "failedPaymentGatewayArray": [
          "string"
        ],
        "funnel": [
          "string"
        ],
        "id": "string",
        "isMetered": true,
        "metaData": {
          "tasks": "string",
          "workflows": "string"
        },
        "planActive": "string",
        "planCode": "string",
        "planName": "Ava Chen",
        "planType": "string",
        "price": 1,
        "productId": "string",
        "setupFeeType": "string",
        "trialType": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `plan.createdAt` | date |  |
| `plan.currencyCode` | string |  |
| `plan.currencySymbol` | string |  |
| `plan.customPaymentTerm` | number |  |
| `plan.failedPaymentGateway` | string |  |
| `plan.failedPaymentGatewayArray` | array<string> |  |
| `plan.funnel` | array<string> |  |
| `plan.id` | string |  |
| `plan.isMetered` | boolean |  |
| `plan.metaData.tasks` | string |  |
| `plan.metaData.workflows` | string |  |
| `plan.planActive` | string |  |
| `plan.planCode` | string |  |
| `plan.planName` | string |  |
| `plan.planType` | string |  |
| `plan.price` | number |  |
| `plan.productId` | string |  |
| `plan.setupFeeType` | string |  |
| `plan.trialType` | string |  |
| `plan.updatedAt` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `PUT /v1/subscription/custom-fields/:subscriptionId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-custom-fields-to-subscription.md) for the provider-specific parameters and requirements.

