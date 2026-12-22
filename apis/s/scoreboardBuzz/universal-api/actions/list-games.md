# Scoreboard Buzz: List Games

Retrieves games from Scoreboard Buzz.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-games/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoreboard Buzz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-games/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-games/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Scoreboard Buzz game ID. |
| `name` | string | Game name. |

## Native endpoint

Through the native Scoreboard Buzz API, this operation is `GET /games` (base URL `https://api.scoreboardbuzz.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-games.md) for the provider-specific parameters and requirements.

