# Ringg AI: Get Platform Analytics

Retrieves platform analytics from Ringg AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-platform-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-platform-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-platform-analytics/run', {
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
| `startDate` | string | no | Start date for analytics filter (YYYY-MM-DD format) |
| `endDate` | string | no | End date for analytics filter (YYYY-MM-DD format) |
| `agentId` | string | no | Filter by specific agent ID |
| `bulkListId` | string | no | Filter by specific bulk list/campaign ID |
| `voicemail` | boolean | no | Filter by voicemail status |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cached": true,
      "metricsSummary": {},
      "performanceMetrics": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cached` | boolean | Whether the response was served from cache |
| `metricsSummary` | object | Summary of key metrics |
| `performanceMetrics` | object | Performance metrics by different categories |

## Native endpoint

Through the native Ringg AI API, this operation is `GET /analytics/platform-analytics` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-platform-analytics.md) for the provider-specific parameters and requirements.

