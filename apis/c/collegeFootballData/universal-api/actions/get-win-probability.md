# College Football Data: List Win Probability

Retrieves play win probabilities from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-win-probability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-win-probability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gameId": "401756846"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-win-probability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gameId": "401756846"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gameId` | number | yes | Required game ID filter Default: `401756846`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "away": "string",
      "awayId": 1,
      "awayScore": 1,
      "distance": 1,
      "down": 1,
      "gameId": 1,
      "home": "string",
      "homeBall": true,
      "homeId": 1,
      "homeScore": 1,
      "homeWinProbability": 1,
      "playId": "string",
      "playNumber": 1,
      "playText": "string",
      "spread": 1,
      "yardLine": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `away` | string |  |
| `awayId` | number |  |
| `awayScore` | number |  |
| `distance` | number |  |
| `down` | number |  |
| `gameId` | number |  |
| `home` | string |  |
| `homeBall` | boolean |  |
| `homeId` | number |  |
| `homeScore` | number |  |
| `homeWinProbability` | number |  |
| `playId` | string |  |
| `playNumber` | number |  |
| `playText` | string |  |
| `spread` | number |  |
| `yardLine` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /metrics/wp` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-win-probability.md) for the provider-specific parameters and requirements.

