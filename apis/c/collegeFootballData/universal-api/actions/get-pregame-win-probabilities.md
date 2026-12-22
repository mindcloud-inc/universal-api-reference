# College Football Data: List Pregame Win Probabilities

Retrieves pregame win probabilities from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-pregame-win-probabilities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-pregame-win-probabilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-pregame-win-probabilities/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `year` | number | no | Optional year filter |
| `week` | number | no | Optional week filter |
| `seasonType` | string | no | Optional season type filter |
| `team` | string | no | Optional team filter |

## Response

```json
{
  "success": true,
  "data": [
    {
      "awayTeam": "string",
      "gameId": 1,
      "homeTeam": "string",
      "homeWinProbability": 1,
      "season": 1,
      "seasonType": "string",
      "spread": 1,
      "week": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `awayTeam` | string |  |
| `gameId` | number |  |
| `homeTeam` | string |  |
| `homeWinProbability` | number |  |
| `season` | number |  |
| `seasonType` | string |  |
| `spread` | number |  |
| `week` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /metrics/wp/pregame` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pregame-win-probabilities.md) for the provider-specific parameters and requirements.

