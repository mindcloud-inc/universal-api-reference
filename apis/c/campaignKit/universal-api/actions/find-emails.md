# CampaignKit: Find Emails

Finds professional email addresses in CampaignKit by name and domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignKit/actions/find-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CampaignKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignKit/actions/find-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entries[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignKit/actions/find-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entries[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entries[]` | array<object> | yes | Up to 20 entries with name or firstName/lastName plus domain. |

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
| `results[].domain` | string |  |
| `results[].email` | string |  |
| `results[].found` | boolean |  |
| `results[].name` | string |  |

## Native endpoint

Through the native CampaignKit API, this operation is `POST /v1/email/find` (base URL `https://api.campaignkit.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-emails.md) for the provider-specific parameters and requirements.

