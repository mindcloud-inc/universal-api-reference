# Hey Reach: Add Leads To Campaign

Adds leads to a campaign in Hey Reach.

```
POST https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/add-leads-to-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hey Reach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/add-leads-to-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": 1,
    "accountLeadPairs[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/add-leads-to-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": 1,
      "accountLeadPairs[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | yes |  |
| `accountLeadPairs[]` | array<object> | yes |  |
| `resumeFinishedCampaign` | boolean | no |  |
| `resumePausedCampaign` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedLeadsCount": 1,
      "failedLeadsCount": 1,
      "updatedLeadsCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedLeadsCount` | number |  |
| `failedLeadsCount` | number |  |
| `updatedLeadsCount` | number |  |

## Native endpoint

Through the native Hey Reach API, this operation is `POST /api/public/campaign/AddLeadsToCampaignV2` (base URL `https://api.heyreach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-leads-to-campaign.md) for the provider-specific parameters and requirements.

