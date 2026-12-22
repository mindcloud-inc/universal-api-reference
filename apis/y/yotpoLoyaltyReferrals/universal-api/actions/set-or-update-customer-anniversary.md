# Yotpo Loyalty & Referrals: Set or Update Customer Anniversary

Updates a customer's anniversary in Yotpo Loyalty & Referrals.

```
POST https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/set-or-update-customer-anniversary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yotpo Loyalty & Referrals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/set-or-update-customer-anniversary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerEmail": "ava@example.com",
    "day": 1,
    "month": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/set-or-update-customer-anniversary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerEmail": "ava@example.com",
      "day": 1,
      "month": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerEmail` | string | yes | The customer's email address. |
| `day` | number | yes | The day of the month for the anniversary. |
| `month` | number | yes | The month of the year for the anniversary. |
| `year` | number | no | The optional year for the anniversary. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Yotpo Loyalty & Referrals API returns.

## Native endpoint

Through the native Yotpo Loyalty & Referrals API, this operation is `POST /api/v2/customer_anniversary` (base URL `https://loyalty.yotpo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-or-update-customer-anniversary.md) for the provider-specific parameters and requirements.

