# CampaignKit: Validate Emails

Validates one or more email addresses in CampaignKit.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignKit/actions/validate-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CampaignKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignKit/actions/validate-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emails[]": [
      "ava@example.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignKit/actions/validate-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emails[]": ["ava@example.com"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emails[]` | array<string> | yes | One to one hundred email addresses to validate in a single request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsUsed": 1,
      "results": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsUsed` | number |  |
| `results[]` | array<object> |  |
| `results[].contextId` | string |  |
| `results[].email` | string |  |
| `results[].result.classifier` | string |  |
| `results[].result.description[]` | array<string> |  |
| `results[].result.mailbox` | string |  |
| `results[].result.mx` | string |  |
| `results[].result.score` | number |  |
| `results[].result.smtpResponse` | string |  |
| `results[].result.syntax` | string |  |

## Native endpoint

Through the native CampaignKit API, this operation is `POST /v1/email/validate` (base URL `https://api.campaignkit.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-emails.md) for the provider-specific parameters and requirements.

