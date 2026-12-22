# CallTrackingMetrics: List Call Settings

Retrieves call settings for an account from CallTrackingMetrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-call-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallTrackingMetrics `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-call-settings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-call-settings/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "configs": [
        [
          {}
        ]
      ],
      "nextPage": 1,
      "page": 1,
      "perPage": 1,
      "previousPage": 1,
      "totalEntries": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configs[]` | array<object> |  |
| `configs[].accountId` | number |  |
| `configs[].calleridEnabled` | boolean |  |
| `configs[].createdAt` | date |  |
| `configs[].default` | boolean |  |
| `configs[].description` | string |  |
| `configs[].id` | string |  |
| `configs[].inboundRecordingsOn` | boolean |  |
| `configs[].name` | string |  |
| `configs[].outboundRecordingOn` | boolean |  |
| `configs[].playMessage` | string |  |
| `configs[].spamBlocking` | boolean |  |
| `configs[].transcription` | boolean |  |
| `configs[].updateAt` | date |  |
| `nextPage` | number |  |
| `page` | number |  |
| `perPage` | number |  |
| `previousPage` | number |  |
| `totalEntries` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native CallTrackingMetrics API, this operation is `GET /accounts/:accountId/call_settings.json` (base URL `https://api.calltrackingmetrics.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-call-settings.md) for the provider-specific parameters and requirements.

