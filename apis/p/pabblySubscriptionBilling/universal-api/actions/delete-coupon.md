# Pabbly Subscription Billing: Delete Coupon



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/delete-coupon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/delete-coupon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/delete-coupon/run', {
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
      "applyTo": "string",
      "associatePlans": "string",
      "couponCode": "string",
      "couponName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "discount": 1,
      "discountType": "string",
      "id": "string",
      "maximumRedemption": 1,
      "plansArray": [
        "string"
      ],
      "productId": "string",
      "redemptionCycle": 1,
      "redemptionType": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "usedRedemption": 1,
      "validUpto": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applyTo` | string |  |
| `associatePlans` | string |  |
| `couponCode` | string |  |
| `couponName` | string |  |
| `createdAt` | date |  |
| `discount` | number |  |
| `discountType` | string |  |
| `id` | string |  |
| `maximumRedemption` | number |  |
| `plansArray` | array<string> |  |
| `productId` | string |  |
| `redemptionCycle` | number |  |
| `redemptionType` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `usedRedemption` | number |  |
| `validUpto` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `DELETE /v1/coupons/:couponId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-coupon.md) for the provider-specific parameters and requirements.

