# Pabbly Subscription Billing: List Commissions



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-commissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-commissions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-commissions/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliateEmail": "ava@example.com",
      "affiliateId": "string",
      "clickId": "string",
      "commissionAmount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "customerEmail": "ava@example.com",
      "id": "string",
      "invoiceId": "string",
      "invoiceNumber": "string",
      "isPaid": "string",
      "isVoid": true,
      "payoutDate": "string",
      "planId": "string",
      "productName": "Ava Chen",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliateEmail` | string |  |
| `affiliateId` | string |  |
| `clickId` | string |  |
| `commissionAmount` | number |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `customerEmail` | string |  |
| `id` | string |  |
| `invoiceId` | string |  |
| `invoiceNumber` | string |  |
| `isPaid` | string |  |
| `isVoid` | boolean |  |
| `payoutDate` | string |  |
| `planId` | string |  |
| `productName` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `GET /v1/commissions` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-commissions.md) for the provider-specific parameters and requirements.

