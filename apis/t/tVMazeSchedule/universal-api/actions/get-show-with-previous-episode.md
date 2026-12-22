# TVMaze Schedule: Get Show With Previous Episode

Retrieves a TVMaze show with its previous episode.

```
POST https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-show-with-previous-episode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TVMaze Schedule `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-show-with-previous-episode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-show-with-previous-episode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | TVMaze show ID. Example: `1`. |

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
      "webChannel": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_embedded` | object |  |
| `_links` | object |  |
| `averageRuntime` | number |  |
| `ended` | string |  |
| `externals` | object |  |
| `genres` | array<string> |  |
| `id` | number |  |
| `image` | object |  |
| `language` | string |  |
| `name` | string |  |
| `network` | object |  |
| `officialSite` | string |  |
| `premiered` | string |  |
| `rating` | object |  |
| `runtime` | number |  |
| `schedule` | object |  |
| `status` | string |  |
| `summary` | string |  |
| `type` | string |  |
| `updated` | number |  |
| `url` | string |  |
| `webChannel` | object |  |

## Native endpoint

Through the native TVMaze Schedule API, this operation is `GET /shows/{{id}}` (base URL `https://api.tvmaze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-show-with-previous-episode.md) for the provider-specific parameters and requirements.

