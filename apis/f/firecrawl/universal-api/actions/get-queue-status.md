# Firecrawl: Get Queue Status

Retrieves queue status from Firecrawl.

```
POST https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-queue-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firecrawl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-queue-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-queue-status/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "activeJobsInQueue": 1,
      "jobsInQueue": 1,
      "maxConcurrency": 1,
      "mostRecentSuccess": "2026-05-07T12:00:00.000Z",
      "waitingJobsInQueue": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeJobsInQueue` | number |  |
| `jobsInQueue` | number |  |
| `maxConcurrency` | number |  |
| `mostRecentSuccess` | date |  |
| `waitingJobsInQueue` | number |  |

## Native endpoint

Through the native Firecrawl API, this operation is `GET /team/queue-status` (base URL `https://api.firecrawl.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-queue-status.md) for the provider-specific parameters and requirements.

