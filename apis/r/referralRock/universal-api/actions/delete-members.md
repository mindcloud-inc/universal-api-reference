# Referral Rock: Delete Members

Deletes existing members from Referral Rock.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/delete-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Rock `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/delete-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "items[].query": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/delete-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "items[].query": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `items[]` | array<object> | no |  |
| `items[].query.primaryInfo.memberId` | string | no |  |
| `items[].query.primaryInfo.referralCode` | string | no |  |
| `items[].query.secondaryInfo.email` | string | no |  |
| `items[].query.secondaryInfo.externalIdentifier` | string | no |  |
| `items[].query.tertiaryInfo.programId` | string | no |  |
| `items[].query.tertiaryInfo.programName` | string | no |  |
| `items[].query.tertiaryInfo.programTitle` | string | no |  |
| `items[].query` | object | yes |  |
| `items[].query.primaryInfo` | object | no |  |
| `items[].query.secondaryInfo` | object | no |  |
| `items[].query.tertiaryInfo` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "query": {
        "primaryInfo": {
          "memberId": "string",
          "referralCode": {}
        },
        "secondaryInfo": {},
        "tertiaryInfo": {}
      },
      "resultInfo": {
        "message": {},
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `query.primaryInfo.memberId` | string |  |
| `query.primaryInfo.referralCode` | object |  |
| `query.secondaryInfo` | object |  |
| `query.tertiaryInfo` | object |  |
| `resultInfo.message` | object |  |
| `resultInfo.status` | string |  |

## Native endpoint

Through the native Referral Rock API, this operation is `POST /api/members/remove` (base URL `https://api.referralrock.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-members.md) for the provider-specific parameters and requirements.

