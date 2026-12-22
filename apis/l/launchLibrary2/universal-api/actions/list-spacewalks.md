# Launch Library 2: List Spacewalks



```
POST https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-spacewalks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Launch Library 2 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-spacewalks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-spacewalks/run', {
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
      "duration": "string",
      "end": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "location": "string",
      "name": "Ava Chen",
      "response_mode": "string",
      "start": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | string |  |
| `end` | date |  |
| `id` | number |  |
| `location` | string |  |
| `name` | string |  |
| `response_mode` | string |  |
| `start` | date |  |
| `url` | string |  |

## Native endpoint

Through the native Launch Library 2 API, this operation is `GET spacewalks/` (base URL `https://ll.thespacedevs.com/2.3.0/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-spacewalks.md) for the provider-specific parameters and requirements.

