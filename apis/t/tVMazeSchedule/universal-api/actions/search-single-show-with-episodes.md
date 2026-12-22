# TVMaze Schedule: Search Single Show With Episodes

Finds a single TVMaze show by name with episodes.

```
POST https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/search-single-show-with-episodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TVMaze Schedule `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/search-single-show-with-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "girls"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/search-single-show-with-episodes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "girls"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Show name query to search for. Example: `girls`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_embedded": {},
      "_links": {},
      "averageRuntime": 1,
      "ended": "string",
      "externals": {},
      "genres": [
        "string"
      ],
      "id": 1,
      "image": {},
      "language": "string",
      "name": "Ava Chen",
      "network": {},
      "officialSite": "string",
      "premiered": "string",
      "rating": {},
      "runtime": 1,
      "schedule": {},
      "status": "string",
      "summary": "string",
      "type": "string",
      "updated": 1,
      "url": "https://example.com",
      "webChannel": {},
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_embedded` | object | Embedded episodes collection. |
| `_links` | object | HAL links. |
| `averageRuntime` | number | Average episode runtime in minutes. |
| `ended` | string | End date. |
| `externals` | object | External identifiers. |
| `genres` | array<string> | Show genres. |
| `id` | number | TVMaze show ID. |
| `image` | object | Image URLs. |
| `language` | string | Primary language. |
| `name` | string | Show name. |
| `network` | object | Network details. |
| `officialSite` | string | Official site URL. |
| `premiered` | string | Premiere date. |
| `rating` | object | Rating details. |
| `runtime` | number | Episode runtime in minutes. |
| `schedule` | object | Airtime and days. |
| `status` | string | Show status. |
| `summary` | string | HTML summary. |
| `type` | string | Show type. |
| `updated` | number | Last update timestamp. |
| `url` | string | TVMaze show URL. |
| `webChannel` | object | Web channel details. |
| `weight` | number | TVMaze weight. |

## Native endpoint

Through the native TVMaze Schedule API, this operation is `GET /singlesearch/shows` (base URL `https://api.tvmaze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-single-show-with-episodes.md) for the provider-specific parameters and requirements.

