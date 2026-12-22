# Referral Rock: Get Member Statistics

Retrieves member sharing and reward statistics from Referral Rock.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-member-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Rock `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-member-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string",
    "timePeriod": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-member-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string",
      "timePeriod": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | A member email address, ID, external ID, or referral code. |
| `timePeriod` | string | yes | One of All, MonthToDate, LastMonth, Last7Days, or Last30Days. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activatedDate": "2026-05-07T12:00:00.000Z",
      "lastActiveDate": "2026-05-07T12:00:00.000Z",
      "memberShares": 1,
      "memberViews": 1,
      "referralsApproved": 1,
      "referralsCount": 1,
      "referralsPending": 1,
      "referralsQualified": 1,
      "rewardAmountTotal": 1,
      "rewardsCount": 1,
      "rewardsIssuedAmount": 1,
      "rewardsPendingAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activatedDate` | date |  |
| `lastActiveDate` | date |  |
| `memberShares` | number |  |
| `memberViews` | number |  |
| `referralsApproved` | number |  |
| `referralsCount` | number |  |
| `referralsPending` | number |  |
| `referralsQualified` | number |  |
| `rewardAmountTotal` | number |  |
| `rewardsCount` | number |  |
| `rewardsIssuedAmount` | number |  |
| `rewardsPendingAmount` | number |  |

## Native endpoint

Through the native Referral Rock API, this operation is `GET /api/memberstats/getsingle` (base URL `https://api.referralrock.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member-statistics.md) for the provider-specific parameters and requirements.

