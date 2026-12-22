# TVMaze Schedule: List Episode Guest Cast

Retrieves guest cast for a TVMaze episode.

```
POST https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-episode-guest-cast/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TVMaze Schedule `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-episode-guest-cast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-episode-guest-cast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Required TVmaze episode ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "character": {},
      "person": {},
      "self": true,
      "voice": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `character` | object | Character object. |
| `person` | object | Guest cast person object. |
| `self` | boolean | Whether the person appears as themself. |
| `voice` | boolean | Whether this is a voice role. |

## Native endpoint

Through the native TVMaze Schedule API, this operation is `GET /episodes/{{id}}/guestcast` (base URL `https://api.tvmaze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-episode-guest-cast.md) for the provider-specific parameters and requirements.

