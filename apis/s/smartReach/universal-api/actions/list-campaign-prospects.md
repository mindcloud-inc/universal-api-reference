# SmartReach: List Campaign Prospects

Retrieves campaign prospects from SmartReach.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/list-campaign-prospects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/list-campaign-prospects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/list-campaign-prospects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | ID of campaign to return |
| `olderThan` | number | no | timestamp in unix epoch milliseconds |
| `newerThan` | number | no | timestamp in unix epoch milliseconds |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign_prospects": [
        {
          "prospect_status_in_campaign": {
            "campaign_id": "string"
          },
          "prospect": {
            "emails": [
              {
                "email": "ava@example.com"
              }
            ],
            "id": "string"
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign_prospects[].prospect_status_in_campaign.campaign_id` | string |  |
| `campaign_prospects[].prospect.emails[].email` | string |  |
| `campaign_prospects[].prospect.id` | string |  |

## Native endpoint

Through the native SmartReach API, this operation is `GET /campaigns/:campaign_id/prospects` (base URL `https://api.smartreach.io/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaign-prospects.md) for the provider-specific parameters and requirements.

