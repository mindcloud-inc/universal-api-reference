# Ringg AI: Download Call History

Downloads call history from Ringg AI as CSV.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/download-call-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/download-call-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/download-call-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `startDate` | date | no | Filter calls starting from this date (ISO 8601 format with timezone) |
| `endDate` | date | no | Filter calls up to this date (ISO 8601 format with timezone) |
| `agentId[]` | array<string> | no | Filter by agent ID(s) - can be repeated for multiple agents. |
| `status` | string | no | Filter by call status. |
| `includeAnalysis` | boolean | no | Include call analysis data (platform_analysis and client_analysis) in the export. |
| `callType` | string | no | Filter by call type. |
| `bulkListId` | string | no | Filter by bulk list ID. |
| `voicemail` | boolean | no | Filter by voicemail status. |
| `fromNumber` | string | no | Filter by caller phone number. |
| `toNumber` | string | no | Filter by callee phone number. |
| `callId` | string | no | Filter by specific call ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Success message when email format is used |

## Native endpoint

Through the native Ringg AI API, this operation is `POST /calling/history/download` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/download-call-history.md) for the provider-specific parameters and requirements.

