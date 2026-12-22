# JVZoo: Get Recurring Payment Status

Retrieves recurring payment status from JVZoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/get-recurring-payment-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JVZoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/get-recurring-payment-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "preKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/get-recurring-payment-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "preKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `preKey` | string | yes | The key used for the recurring payment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "contactEmail": "ava@example.com",
      "created": "2026-05-07T12:00:00.000Z",
      "currentPayments": 1,
      "currentPaymentsAmount": "string",
      "hasPaymentTrial": true,
      "id": 1,
      "ip": "string",
      "lastDate": "2026-05-07T12:00:00.000Z",
      "maxAmountPerPayment": "string",
      "maxNumberOfPayments": 1,
      "maxTotalOfAllPayments": "string",
      "nextDate": "2026-05-07T12:00:00.000Z",
      "nextPayment": "string",
      "paymentCount": 1,
      "paymentFirstPayout": "string",
      "paymentPeriod": 1,
      "paymentTrialPayout": "string",
      "paymentTrialPeriod": 1,
      "paymentTrialPrice": "string",
      "payout": "string",
      "paypalEmail": "ava@example.com",
      "preKey": "string",
      "price": "string",
      "productId": 1,
      "referrer": "string",
      "senderEmail": "ava@example.com",
      "status": "string",
      "tid": "string",
      "vtid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Recurring payment code when available. |
| `contactEmail` | string | Contact email address. |
| `created` | date | When the recurring payment was created. |
| `currentPayments` | number | Number of payments made so far. |
| `currentPaymentsAmount` | string | Current payments total amount. |
| `hasPaymentTrial` | boolean | Whether a trial payment exists. |
| `id` | number | Recurring payment ID. |
| `ip` | string | IP address associated with the payment. |
| `lastDate` | date | Last payment date. |
| `maxAmountPerPayment` | string | Maximum amount per payment. |
| `maxNumberOfPayments` | number | Maximum number of payments. |
| `maxTotalOfAllPayments` | string | Maximum total value of all payments. |
| `nextDate` | date | Next payment date. |
| `nextPayment` | string | Next payment amount. |
| `paymentCount` | number | Payment count. |
| `paymentFirstPayout` | string | First payout amount. |
| `paymentPeriod` | number | Payment period value. |
| `paymentTrialPayout` | string | Trial payout amount. |
| `paymentTrialPeriod` | number | Trial payment period. |
| `paymentTrialPrice` | string | Trial payment price. |
| `payout` | string | Recurring payout value. |
| `paypalEmail` | string | PayPal email address. |
| `preKey` | string | Recurring payment preKey. |
| `price` | string | Recurring payment price. |
| `productId` | number | Product ID. |
| `referrer` | string | Referrer URL. |
| `senderEmail` | string | Sender email address. |
| `status` | string | Recurring payment status. |
| `tid` | string | Transaction ID when available. |
| `vtid` | string | Vendor transaction ID when available. |

## Native endpoint

Through the native JVZoo API, this operation is `GET /recurring_payment/:preKey` (base URL `https://api.jvzoo.com/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recurring-payment-status.md) for the provider-specific parameters and requirements.

