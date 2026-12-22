# Launch Library 2: List Upcoming Launches



```
POST https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-upcoming-launches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Launch Library 2 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-upcoming-launches/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-upcoming-launches/run', {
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
      "id": "string",
      "last_updated": "2026-05-07T12:00:00.000Z",
      "launch_designator": "string",
      "launch_service_provider": {
        "name": "Ava Chen"
      },
      "name": "Ava Chen",
      "net": "2026-05-07T12:00:00.000Z",
      "response_mode": "string",
      "slug": "string",
      "status": {
        "name": "Ava Chen"
      },
      "url": "https://example.com",
      "window_end": "2026-05-07T12:00:00.000Z",
      "window_start": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `last_updated` | date |  |
| `launch_designator` | string |  |
| `launch_service_provider.name` | string |  |
| `name` | string |  |
| `net` | date |  |
| `response_mode` | string |  |
| `slug` | string |  |
| `status.name` | string |  |
| `url` | string |  |
| `window_end` | date |  |
| `window_start` | date |  |

## Native endpoint

Through the native Launch Library 2 API, this operation is `GET launches/upcoming/` (base URL `https://ll.thespacedevs.com/2.3.0/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-upcoming-launches.md) for the provider-specific parameters and requirements.

