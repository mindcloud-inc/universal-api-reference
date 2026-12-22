# Referral Factory: Search Issued Rewards

Finds issued rewards in Referral Factory by metric.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralFactory/actions/search-issued-rewards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Factory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralFactory/actions/search-issued-rewards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "metric": "coupon"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralFactory/actions/search-issued-rewards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "metric": "coupon"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `metric` | string | yes | Issued reward dashboard metric to search. Example: `coupon`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "coupon": "string",
      "id": 1,
      "issued_at": "2026-05-07T12:00:00.000Z",
      "recipient_id": 1,
      "reward_id": 1,
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Reward count when the reward metric is not coupon. |
| `coupon` | string | Coupon code when the reward metric is coupon. |
| `id` | number | Referral Factory issued reward identifier. |
| `issued_at` | date | Date the reward was issued. |
| `recipient_id` | number | Recipient user identifier. |
| `reward_id` | number | Reward definition identifier. |
| `status` | string | Issued reward status. |
| `total` | number | Reward total when the reward metric is not coupon. |

## Native endpoint

Through the native Referral Factory API, this operation is `POST /rewards/issued/:metric/search` (base URL `https://referral-factory.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-issued-rewards.md) for the provider-specific parameters and requirements.

