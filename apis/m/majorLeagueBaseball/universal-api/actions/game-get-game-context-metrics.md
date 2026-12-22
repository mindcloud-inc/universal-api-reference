# Major League Baseball: Get the context metrics for this game based on its current state



```
POST https://connect.mindcloud.co/v2/universal/apps/majorLeagueBaseball/actions/game-get-game-context-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Major League Baseball `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/majorLeagueBaseball/actions/game-get-game-context-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/majorLeagueBaseball/actions/game-get-game-context-metrics/run', {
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
      "gameData": "string",
      "gamePk": "string",
      "link": "https://example.com",
      "liveData": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `gameData` | string |  |
| `gamePk` | string |  |
| `link` | string |  |
| `liveData` | string |  |

## Native endpoint

Through the native Major League Baseball API, this operation is `GET /v1/game/{gamePk}/contextMetrics` (base URL `https://statsapi.mlb.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/game-get-game-context-metrics.md) for the provider-specific parameters and requirements.

