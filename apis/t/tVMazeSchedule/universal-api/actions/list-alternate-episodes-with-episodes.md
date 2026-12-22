# TVMaze Schedule: List Alternate Episodes With Episodes

Retrieves alternate episodes with episode details from TVMaze.

```
POST https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-alternate-episodes-with-episodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TVMaze Schedule `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-alternate-episodes-with-episodes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-alternate-episodes-with-episodes/run', {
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
| `id` | number | yes | TVMaze alternate list ID. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_embedded": {},
      "_links": {},
      "airdate": "string",
      "airstamp": "string",
      "airtime": "string",
      "id": 1,
      "image": {},
      "name": "Ava Chen",
      "number": 1,
      "rating": {},
      "runtime": 1,
      "season": 1,
      "summary": "string",
      "type": "string",
      "url": "https://example.com"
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
| `airdate` | string |  |
| `airstamp` | string |  |
| `airtime` | string |  |
| `id` | number |  |
| `image` | object |  |
| `name` | string |  |
| `number` | number |  |
| `rating` | object |  |
| `runtime` | number |  |
| `season` | number |  |
| `summary` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native TVMaze Schedule API, this operation is `GET /alternatelists/{{id}}/alternateepisodes` (base URL `https://api.tvmaze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alternate-episodes-with-episodes.md) for the provider-specific parameters and requirements.

