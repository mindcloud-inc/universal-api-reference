# College Football Data: List Rankings

Retrieves historical poll rankings from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-rankings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-rankings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-rankings/run', {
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
| `seasonType` | string | no | Optional season type filter |
| `week` | number | no | Optional week filter |

## Response

```json
{
  "success": true,
  "data": [
    {
      "polls": {
        "poll": "string",
        "ranks": {
          "conference": "string",
          "firstPlaceVotes": 1,
          "points": 1,
          "rank": 1,
          "school": "string",
          "teamId": 1
        }
      },
      "season": 1,
      "seasonType": "string",
      "week": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `polls.poll` | string |  |
| `polls.ranks.conference` | string |  |
| `polls.ranks.firstPlaceVotes` | number |  |
| `polls.ranks.points` | number |  |
| `polls.ranks.rank` | number |  |
| `polls.ranks.school` | string |  |
| `polls.ranks.teamId` | number |  |
| `season` | number |  |
| `seasonType` | string |  |
| `week` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /rankings` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rankings.md) for the provider-specific parameters and requirements.

