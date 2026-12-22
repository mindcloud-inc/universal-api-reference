# WebinarGeek: List Broadcasts



```
POST https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-broadcasts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebinarGeek `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-broadcasts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-broadcasts/run', {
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
      "cancelled": true,
      "date": 1,
      "hasEnded": true,
      "id": 1,
      "publicReplayLink": "https://example.com",
      "replayAvailable": true,
      "startedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelled` | boolean |  |
| `date` | number |  |
| `hasEnded` | boolean |  |
| `id` | number |  |
| `publicReplayLink` | string |  |
| `replayAvailable` | boolean |  |
| `startedAt` | number |  |

## Native endpoint

Through the native WebinarGeek API, this operation is `GET /broadcasts` (base URL `https://app.webinargeek.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-broadcasts.md) for the provider-specific parameters and requirements.

