# Facebook: List Daily Ad Insights

Retrieves daily spend, clicks, and conversion events for Meta ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/facebook/actions/list-daily-ad-insights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Facebook `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/facebook/actions/list-daily-ad-insights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "adAccountId": "act_1234567890",
    "endDate": "YYYY-MM-DD",
    "startDate": "YYYY-MM-DD"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/facebook/actions/list-daily-ad-insights/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "adAccountId": "act_1234567890",
      "endDate": "YYYY-MM-DD",
      "startDate": "YYYY-MM-DD"
    },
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
| `adAccountId` | string | yes | Enter the Meta ad account ID including the act_ prefix. Example: `act_1234567890`. |
| `endDate` | string | yes | Use YYYY-MM-DD. The date is included in the report. Example: `YYYY-MM-DD`. |
| `startDate` | string | yes | Use YYYY-MM-DD. The date is included in the report. Example: `YYYY-MM-DD`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountCurrency": "string",
      "actions": [
        {
          "actionType": "string",
          "value": "string"
        }
      ],
      "adId": "string",
      "adName": "Ava Chen",
      "clicks": "string",
      "dateStart": "string",
      "dateStop": "string",
      "spend": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountCurrency` | string |  |
| `actions[].actionType` | string |  |
| `actions[].value` | string |  |
| `adId` | string |  |
| `adName` | string |  |
| `clicks` | string |  |
| `dateStart` | string |  |
| `dateStop` | string |  |
| `spend` | string |  |

## Native endpoint

Through the native Facebook API, this operation is `GET :adAccountId/insights` (base URL `https://graph.facebook.com/v25.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-daily-ad-insights.md) for the provider-specific parameters and requirements.

