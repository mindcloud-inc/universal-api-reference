# Referral Rock: List Rewards

Retrieves reward records from Referral Rock.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-rewards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Rock `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-rewards/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-rewards/run', {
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
| `dateFrom` | date | no | Show rewards created after this date. |
| `dateTo` | date | no | Show rewards created before this date. |
| `memberId` | string | no | ID of the member. |
| `programId` | string | no | ID of the program, program name, or program title. |
| `query` | string | no | Filter the recipient by email, ID, external ID, or member referral code. |
| `sort` | string | no | Column to sort by. |
| `status` | string | no | Filter rewards by status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "completeNote": "string",
      "createDate": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "eligibilityDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "issueDate": "2026-05-07T12:00:00.000Z",
      "memberId": "string",
      "paymentCode": "string",
      "paymentType": "string",
      "payoutDescription": "string",
      "payoutId": "string",
      "programId": "string",
      "programName": "Ava Chen",
      "recipientEmailAddress": "ava@example.com",
      "recipientExternalIdentifier": "string",
      "recipientId": "string",
      "recipientName": "Ava Chen",
      "status": "string",
      "transactionID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `completeNote` | string |  |
| `createDate` | date |  |
| `description` | string |  |
| `eligibilityDate` | date |  |
| `id` | string |  |
| `issueDate` | date |  |
| `memberId` | string |  |
| `paymentCode` | string |  |
| `paymentType` | string |  |
| `payoutDescription` | string |  |
| `payoutId` | string |  |
| `programId` | string |  |
| `programName` | string |  |
| `recipientEmailAddress` | string |  |
| `recipientExternalIdentifier` | string |  |
| `recipientId` | string |  |
| `recipientName` | string |  |
| `status` | string |  |
| `transactionID` | string |  |

## Native endpoint

Through the native Referral Rock API, this operation is `GET /api/rewards` (base URL `https://api.referralrock.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-rewards.md) for the provider-specific parameters and requirements.

