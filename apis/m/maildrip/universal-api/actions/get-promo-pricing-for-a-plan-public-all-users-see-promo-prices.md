# Maildrip: Get promo pricing for a plan (public - all users see promo prices)



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-promo-pricing-for-a-plan-public-all-users-see-promo-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-promo-pricing-for-a-plan-public-all-users-see-promo-prices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "planId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-promo-pricing-for-a-plan-public-all-users-see-promo-prices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "planId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `planId` | string | yes | The plan ID to get pricing for |
| `currency` | string | no | Currency for pricing |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "discountedPrice": 1,
      "discountPercentage": 1,
      "hasPromo": true,
      "originalPrice": 1,
      "plan": {},
      "promoEndsAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `discountedPrice` | number |  |
| `discountPercentage` | number |  |
| `hasPromo` | boolean |  |
| `originalPrice` | number |  |
| `plan` | object |  |
| `promoEndsAt` | date |  |

## Native endpoint

Through the native Maildrip API, this operation is `GET /api/v1/promo/pricing` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-promo-pricing-for-a-plan-public-all-users-see-promo-prices.md) for the provider-specific parameters and requirements.

