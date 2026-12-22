# GoAffPro: List Pending Payouts

Retrieves pending affiliate payouts from GoAffPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-pending-payouts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoAffPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-pending-payouts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-pending-payouts/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `affiliateId` | string | no | Only return pending payout amounts for this affiliate ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliateId": 1,
      "amount": 1,
      "amountAfterTax": 1,
      "amounts": {
        "mlmReward": 1,
        "paid": 1,
        "salesCommission": 1
      },
      "email": "ava@example.com",
      "name": "Ava Chen",
      "paidOut": 1,
      "pending": 1,
      "refCode": "string",
      "taxAmount": 1,
      "total": 1,
      "totalEarned": 1,
      "totalPaid": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliateId` | number | Affiliate ID for the pending payout. |
| `amount` | number | Amount available to pay. |
| `amountAfterTax` | number | Amount after tax. |
| `amounts.mlmReward` | number | MLM reward amount. |
| `amounts.paid` | number | Paid amount. |
| `amounts.salesCommission` | number | Sales commission amount. |
| `email` | string | Affiliate email address. |
| `name` | string | Affiliate name. |
| `paidOut` | number | Amount already paid out. |
| `pending` | number | Pending amount. |
| `refCode` | string | Affiliate referral code. |
| `taxAmount` | number | Tax amount. |
| `total` | number | Total pending payout amount. |
| `totalEarned` | number | Total earned amount. |
| `totalPaid` | number | Total paid amount. |

## Native endpoint

Through the native GoAffPro API, this operation is `GET /admin/payments/pending` (base URL `https://api.goaffpro.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pending-payouts.md) for the provider-specific parameters and requirements.

