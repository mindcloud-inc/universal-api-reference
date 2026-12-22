# Pabbly Subscription Billing: List All Coupons By Product



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-coupons-by-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-coupons-by-product/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-coupons-by-product/run', {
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
      "applyTo": "string",
      "associatePlans": "string",
      "couponCode": "string",
      "couponName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "discount": 1,
      "discountType": 1,
      "id": "string",
      "maximumRedemption": 1,
      "plansArray": [
        "string"
      ],
      "productId": "string",
      "redemptionCycle": 1,
      "redemptionType": 1,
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
| `discountType` | number |  |
| `id` | string |  |
| `maximumRedemption` | number |  |
| `plansArray[]` | string |  |
| `productId` | string |  |
| `redemptionCycle` | number |  |
| `redemptionType` | number |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `usedRedemption` | number |  |
| `validUpto` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `GET /v1/coupon/:productId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-all-coupons-by-product.md) for the provider-specific parameters and requirements.

