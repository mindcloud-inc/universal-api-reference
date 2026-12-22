# College Football Data: List Player Season Stats

Retrieves player season statistics from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-player-season-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-player-season-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "year": "2025"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-player-season-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "year": "2025"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `year` | number | yes | Required year filter Default: `2025`. |
| `conference` | string | no | Optional conference filter |
| `team` | string | no | Optional team filter |
| `startWeek` | number | no | Optional starting week range |
| `endWeek` | number | no | Optional ending week range |
| `seasonType` | string | no | Optional season type filter |
| `category` | string | no | Optional category filter |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "conference": "string",
      "player": "string",
      "playerId": "string",
      "position": "string",
      "season": 1,
      "stat": "string",
      "statType": "string",
      "team": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `conference` | string |  |
| `player` | string |  |
| `playerId` | string |  |
| `position` | string |  |
| `season` | number |  |
| `stat` | string |  |
| `statType` | string |  |
| `team` | string |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /stats/player/season` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-player-season-stats.md) for the provider-specific parameters and requirements.

