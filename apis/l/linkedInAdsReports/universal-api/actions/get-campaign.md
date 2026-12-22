# LinkedIn Ads Reports: Get Campaign

Retrieves a campaign from LinkedIn Ads Reports.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedIn Ads Reports `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "adAccountId": "123456",
    "campaignId": "123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "adAccountId": "123456",
      "campaignId": "123456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `adAccountId` | string | yes | LinkedIn numeric ad account ID. Default: `123456`. |
| `campaignId` | string | yes | LinkedIn numeric sponsored campaign ID. Default: `123456`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignGroup": "string",
      "dailyBudget": {},
      "id": "string",
      "name": "Ava Chen",
      "runSchedule": {},
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignGroup` | string |  |
| `dailyBudget` | object |  |
| `id` | string |  |
| `name` | string |  |
| `runSchedule` | object |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native LinkedIn Ads Reports API, this operation is `GET /rest/adAccounts/{{adAccountId}}/adCampaigns/{{campaignId}}` (base URL `https://api.linkedin.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign.md) for the provider-specific parameters and requirements.

