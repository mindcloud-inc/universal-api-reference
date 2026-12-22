# TVMaze Schedule: Get Person With Guest Cast Credits

Retrieves a TVMaze person with embedded guest cast credits.

```
POST https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-person-with-guest-cast-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TVMaze Schedule `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-person-with-guest-cast-credits/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-person-with-guest-cast-credits/run', {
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
| `id` | number | yes | TVMaze person ID. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_embedded": {},
      "_links": {},
      "birthday": "string",
      "country": {},
      "deathday": "string",
      "gender": "string",
      "id": 1,
      "image": {},
      "name": "Ava Chen",
      "updated": 1,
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
| `birthday` | string |  |
| `country` | object |  |
| `deathday` | string |  |
| `gender` | string |  |
| `id` | number |  |
| `image` | object |  |
| `name` | string |  |
| `updated` | number |  |
| `url` | string |  |

## Native endpoint

Through the native TVMaze Schedule API, this operation is `GET /people/{{id}}` (base URL `https://api.tvmaze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person-with-guest-cast-credits.md) for the provider-specific parameters and requirements.

