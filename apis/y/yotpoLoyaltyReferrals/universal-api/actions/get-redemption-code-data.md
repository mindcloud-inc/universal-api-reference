# Yotpo Loyalty & Referrals: Get Redemption Code Data

Retrieves redemption code data from Yotpo Loyalty & Referrals.

```
POST https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/get-redemption-code-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yotpo Loyalty & Referrals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/get-redemption-code-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/get-redemption-code-data/run', {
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
| `thirdPartyId` | string | no | Third-party unique identifier for the redemption code. |
| `code` | string | no | Discount code to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "email": "ava@example.com",
      "id": 1,
      "pointRedemptionId": 1,
      "thirdPartyId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Generated redemption code. |
| `email` | string | Email address associated with the redemption code. |
| `id` | number | Unique identifier of the redemption-code record. |
| `pointRedemptionId` | number | Point redemption identifier associated with the code. |
| `thirdPartyId` | string | Third-party identifier for the code, when available. |

## Native endpoint

Through the native Yotpo Loyalty & Referrals API, this operation is `GET /api/v2/redemption_codes` (base URL `https://loyalty.yotpo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-redemption-code-data.md) for the provider-specific parameters and requirements.

