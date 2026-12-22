# Billwerkplus: Cancel Subscription

Cancels a subscription in Billwerkplus.

```
POST https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/cancel-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billwerkplus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/cancel-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "handle": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/cancel-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "handle": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `handle` | string | yes | Subscription handle. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activated": "string",
      "cancelledAmount": 1,
      "cancelledDate": "string",
      "cancelledInvoices": 1,
      "created": "string",
      "currency": "string",
      "customer": "string",
      "dunningAmount": 1,
      "dunningInvoices": 1,
      "expires": "string",
      "failedAmount": 1,
      "failedInvoices": 1,
      "firstPeriodStart": "string",
      "graceDuration": 1,
      "handle": "string",
      "hasStarted": true,
      "hostedPageLinks": {
        "paymentInfo": "https://example.com"
      },
      "inTrial": true,
      "isCancelled": true,
      "nextPeriodStart": "string",
      "paymentMethodAdded": true,
      "pendingAdditionalCostAmount": 1,
      "pendingAdditionalCosts": 1,
      "pendingAmount": 1,
      "pendingCreditAmount": 1,
      "pendingCredits": 1,
      "pendingInvoices": 1,
      "plan": "string",
      "planVersion": 1,
      "quantity": 1,
      "refundedAmount": 1,
      "renewalCount": 1,
      "renewing": true,
      "settledAmount": 1,
      "settledInvoices": 1,
      "startDate": "string",
      "state": "string",
      "test": true,
      "timezone": "string",
      "transferredAdditionalCostAmount": 1,
      "transferredAdditionalCosts": 1,
      "transferredCreditAmount": 1,
      "transferredCredits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activated` | string |  |
| `cancelledAmount` | number |  |
| `cancelledDate` | string |  |
| `cancelledInvoices` | number |  |
| `created` | string |  |
| `currency` | string |  |
| `customer` | string |  |
| `dunningAmount` | number |  |
| `dunningInvoices` | number |  |
| `expires` | string |  |
| `failedAmount` | number |  |
| `failedInvoices` | number |  |
| `firstPeriodStart` | string |  |
| `graceDuration` | number |  |
| `handle` | string |  |
| `hasStarted` | boolean |  |
| `hostedPageLinks.paymentInfo` | string |  |
| `inTrial` | boolean |  |
| `isCancelled` | boolean |  |
| `nextPeriodStart` | string |  |
| `paymentMethodAdded` | boolean |  |
| `pendingAdditionalCostAmount` | number |  |
| `pendingAdditionalCosts` | number |  |
| `pendingAmount` | number |  |
| `pendingCreditAmount` | number |  |
| `pendingCredits` | number |  |
| `pendingInvoices` | number |  |
| `plan` | string |  |
| `planVersion` | number |  |
| `quantity` | number |  |
| `refundedAmount` | number |  |
| `renewalCount` | number |  |
| `renewing` | boolean |  |
| `settledAmount` | number |  |
| `settledInvoices` | number |  |
| `startDate` | string |  |
| `state` | string |  |
| `test` | boolean |  |
| `timezone` | string |  |
| `transferredAdditionalCostAmount` | number |  |
| `transferredAdditionalCosts` | number |  |
| `transferredCreditAmount` | number |  |
| `transferredCredits` | number |  |

## Native endpoint

Through the native Billwerkplus API, this operation is `POST /subscription/:handle/cancel` (base URL `https://api.frisbii.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-subscription.md) for the provider-specific parameters and requirements.

