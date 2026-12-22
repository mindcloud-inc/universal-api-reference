# Yotpo Loyalty & Referrals: Fetch VIP Tiers

Retrieves VIP tiers from Yotpo Loyalty & Referrals.

```
POST https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/fetch-vip-tiers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yotpo Loyalty & Referrals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/fetch-vip-tiers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/fetch-vip-tiers/run', {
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
      "couponReward": "string",
      "description": "string",
      "entryThreshold": {},
      "id": 1,
      "name": "Ava Chen",
      "pointsMultiplier": "string",
      "pointsReward": 1,
      "regainThreshold": {},
      "retainThreshold": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `couponReward` | string | Coupon reward associated with the tier when configured. |
| `description` | string | VIP tier description shown in Yotpo. |
| `entryThreshold` | object | Thresholds required to enter the tier. |
| `id` | number | VIP tier identifier. |
| `name` | string | VIP tier name. |
| `pointsMultiplier` | string | Points multiplier applied to the tier. |
| `pointsReward` | number | Points reward granted for entering the tier. |
| `regainThreshold` | object | Thresholds required to regain the tier after losing it. |
| `retainThreshold` | object | Thresholds required to retain the tier. |
| `type` | string | VIP tier type returned by Yotpo. |

## Native endpoint

Through the native Yotpo Loyalty & Referrals API, this operation is `GET /api/v2/vip_tiers` (base URL `https://loyalty.yotpo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-vip-tiers.md) for the provider-specific parameters and requirements.

