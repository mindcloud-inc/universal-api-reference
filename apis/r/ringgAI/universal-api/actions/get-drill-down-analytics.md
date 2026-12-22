# Ringg AI: Get Drill-Down Analytics

Retrieves drill-down analytics from Ringg AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-drill-down-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-drill-down-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bulkListId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-drill-down-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bulkListId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bulkListId` | string | yes | (Required) Bulk list/campaign ID to get drill-down analytics for |
| `startDate` | string | no | Start date for analytics filter (YYYY-MM-DD format) |
| `endDate` | string | no | End date for analytics filter (YYYY-MM-DD format) |
| `agentId` | string | no | Filter by specific agent ID |
| `voicemail` | boolean | no | Filter by voicemail status |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cached": true,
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
| `performanceMetrics` | object | Detailed performance metrics for the bulk list |

## Native endpoint

Through the native Ringg AI API, this operation is `GET /analytics/drill-down-analytics` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-drill-down-analytics.md) for the provider-specific parameters and requirements.

