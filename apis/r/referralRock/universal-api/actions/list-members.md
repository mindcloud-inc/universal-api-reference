# Referral Rock: List Members

Retrieves referral program members from Referral Rock.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Rock `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-members/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-members/run', {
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
| `dateFrom` | date | no | Show members created after this date. |
| `dateTo` | date | no | Show members created before this date. |
| `programId` | string | no | ID of the program, program name, or program title. |
| `query` | string | no | Filter members by email, internal ID, external ID, or referral code. |
| `showDisabled` | boolean | no | Set true to include disabled members. |
| `sort` | string | no | Column to sort by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activatedDate": "2026-05-07T12:00:00.000Z",
      "createDt": "2026-05-07T12:00:00.000Z",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "externalIdentifier": "string",
      "firstName": "Ava",
      "id": "string",
      "lastActiveDate": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "memberUrl": "https://example.com",
      "programId": "string",
      "programName": "Ava Chen",
      "programTitle": "string",
      "referralCode": "string",
      "referralUrl": "https://example.com",
      "rewardAmountTotal": 1,
      "rewards": 1,
      "rewardsIssuedAmount": 1,
      "rewardsPendingAmount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activatedDate` | date |  |
| `createDt` | date |  |
| `displayName` | string |  |
| `email` | string |  |
| `externalIdentifier` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `lastActiveDate` | date |  |
| `lastName` | string |  |
| `memberUrl` | string |  |
| `programId` | string |  |
| `programName` | string |  |
| `programTitle` | string |  |
| `referralCode` | string |  |
| `referralUrl` | string |  |
| `rewardAmountTotal` | number |  |
| `rewards` | number |  |
| `rewardsIssuedAmount` | number |  |
| `rewardsPendingAmount` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Referral Rock API, this operation is `GET /api/members` (base URL `https://api.referralrock.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-members.md) for the provider-specific parameters and requirements.

