# Digistore24: Create Payment Plan

Creates a new payment plan in Digistore24.

```
POST https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/create-payment-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digistore24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/create-payment-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string",
    "data": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/create-payment-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string",
      "data": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | Product ID |
| `data` | object | yes | Payment plan properties object |
| `data.firstAmount` | number | no | Amount of first payment |
| `data.firstBillingInterval` | string | no | Interval between purchase and second payment |
| `data.currency` | string | no | Three-character currency code |
| `data.otherAmounts` | number | no | Amount for follow-up payments |
| `data.otherBillingIntervals` | string | no | Interval for follow-up payments |
| `data.numberOfInstallments` | number | no | Number of installments |
| `data.isActive` | boolean | no | Whether the payment plan is active |
| `data.cancelPolicy` | string | no | Minimum term policy |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Digistore24 API returns.

## Native endpoint

Through the native Digistore24 API, this operation is `POST /createPaymentplan` (base URL `https://www.digistore24.com/api/call`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-payment-plan.md) for the provider-specific parameters and requirements.

