# College Football Data: List Adjusted Player Passing Stats

Retrieves opponent-adjusted player passing statistics from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-adjusted-player-passing-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-adjusted-player-passing-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-adjusted-player-passing-stats/run', {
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
| `team` | string | no | Optional team filter |
| `conference` | string | no | Optional conference abbreviation filter |
| `position` | string | no | Optional position abbreviation filter |

## Response

```json
{
  "success": true,
  "data": [
    {
      "athleteId": "string",
      "athleteName": "Ava Chen",
      "conference": "string",
      "plays": 1,
      "position": "string",
      "team": "string",
      "wepa": 1,
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `athleteId` | string |  |
| `athleteName` | string |  |
| `conference` | string |  |
| `plays` | number |  |
| `position` | string |  |
| `team` | string |  |
| `wepa` | number |  |
| `year` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /wepa/players/passing` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-adjusted-player-passing-stats.md) for the provider-specific parameters and requirements.

