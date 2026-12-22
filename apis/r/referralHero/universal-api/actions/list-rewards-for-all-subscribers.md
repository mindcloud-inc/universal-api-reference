# ReferralHero: List Rewards for All Subscribers

Retrieves all subscriber rewards for a list in ReferralHero.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralHero/actions/list-rewards-for-all-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ReferralHero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralHero/actions/list-rewards-for-all-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralHero/actions/list-rewards-for-all-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | no | Optional reward status filter. |
| `uuid` | string | yes | ReferralHero list UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "couponCode": "string",
      "couponGroup": "string",
      "createdAt": 1,
      "id": 1,
      "imageUrl": "https://example.com",
      "name": "Ava Chen",
      "recurringCount": 1,
      "referral": "string",
      "referrals": 1,
      "referralsType": "string",
      "sentDate": 1,
      "signupType": "string",
      "status": "string",
      "subscriberEmail": "ava@example.com",
      "subscriberId": "string",
      "total": "string",
      "unlockedDate": 1,
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `couponCode` | string |  |
| `couponGroup` | string |  |
| `createdAt` | number |  |
| `id` | number |  |
| `imageUrl` | string |  |
| `name` | string |  |
| `recurringCount` | number |  |
| `referral` | string |  |
| `referrals` | number |  |
| `referralsType` | string |  |
| `sentDate` | number |  |
| `signupType` | string |  |
| `status` | string |  |
| `subscriberEmail` | string |  |
| `subscriberId` | string |  |
| `total` | string |  |
| `unlockedDate` | number |  |
| `value` | number |  |

## Native endpoint

Through the native ReferralHero API, this operation is `GET /lists/:uuid/rewards` (base URL `https://app.referralhero.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-rewards-for-all-subscribers.md) for the provider-specific parameters and requirements.

