# Yotpo Loyalty & Referrals: Create Refund

Creates a refund in Yotpo Loyalty & Referrals.

```
POST https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/create-refund/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yotpo Loyalty & Referrals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/create-refund/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "string",
    "totalAmountCents": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/create-refund/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "string",
      "totalAmountCents": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | yes | The order identifier being refunded. |
| `totalAmountCents` | number | yes | The refund total in cents. |
| `id` | string | no | Unique identifier for the refund in your system. |
| `currency` | string | no | Refund currency code. Required when using multi-currency. |
| `items[].id` | string | no | Identifier of a refunded line item. Must match the item ID used when the order was created. |
| `items[].quantity` | number | no | Quantity refunded for the line item. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Yotpo Loyalty & Referrals API returns.

## Native endpoint

Through the native Yotpo Loyalty & Referrals API, this operation is `POST /api/v2/refunds` (base URL `https://loyalty.yotpo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-refund.md) for the provider-specific parameters and requirements.

