# Referral Rock: Get Referral

Retrieves a referral from Referral Rock by email, referral ID, or external ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-referral/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Rock `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-referral/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/get-referral/run', {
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
| `email` | string | no | The email address of the referral. |
| `externalId` | string | no | The external identifier of the referral. |
| `referralId` | string | no | The unique identifier of the referral. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "createDate": "2026-05-07T12:00:00.000Z",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "externalIdentifier": "string",
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "memberReferralCode": "string",
      "note": "string",
      "programId": "string",
      "programName": "Ava Chen",
      "programTitle": "string",
      "referringMemberId": "string",
      "referringMemberName": "Ava Chen",
      "status": "string",
      "updateDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `createDate` | date |  |
| `displayName` | string |  |
| `email` | string |  |
| `externalIdentifier` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `memberReferralCode` | string |  |
| `note` | string |  |
| `programId` | string |  |
| `programName` | string |  |
| `programTitle` | string |  |
| `referringMemberId` | string |  |
| `referringMemberName` | string |  |
| `status` | string |  |
| `updateDate` | date |  |

## Native endpoint

Through the native Referral Rock API, this operation is `GET /api/referral/single` (base URL `https://api.referralrock.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-referral.md) for the provider-specific parameters and requirements.

