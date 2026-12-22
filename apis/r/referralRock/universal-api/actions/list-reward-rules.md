# Referral Rock: List Reward Rules

Retrieves member reward rules from Referral Rock.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-reward-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Rock `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-reward-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "programId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-reward-rules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "programId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `programId` | string | yes | ID of the program. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deliveryDelay": 1,
      "deliveryType": "string",
      "description": "string",
      "isEnabled": true,
      "payoutDescription": "string",
      "payoutId": "string",
      "payoutType": "string",
      "programId": "string",
      "reward": {},
      "ruleEndDate": "2026-05-07T12:00:00.000Z",
      "ruleId": "string",
      "ruleStartDate": "2026-05-07T12:00:00.000Z",
      "trigger": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deliveryDelay` | number |  |
| `deliveryType` | string |  |
| `description` | string |  |
| `isEnabled` | boolean |  |
| `payoutDescription` | string |  |
| `payoutId` | string |  |
| `payoutType` | string |  |
| `programId` | string |  |
| `reward` | object |  |
| `ruleEndDate` | date |  |
| `ruleId` | string |  |
| `ruleStartDate` | date |  |
| `trigger` | object |  |

## Native endpoint

Through the native Referral Rock API, this operation is `GET /api/rewardrules` (base URL `https://api.referralrock.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reward-rules.md) for the provider-specific parameters and requirements.

