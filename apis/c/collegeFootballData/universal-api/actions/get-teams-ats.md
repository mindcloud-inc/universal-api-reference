# College Football Data: List Teams A T S

Retrieves team ATS summaries from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-teams-ats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-teams-ats/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-teams-ats/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "atsLosses": 1,
      "atsPushes": 1,
      "atsWins": 1,
      "avgCoverMargin": 1,
      "conference": "string",
      "games": 1,
      "team": "string",
      "teamId": 1,
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `atsLosses` | number |  |
| `atsPushes` | number |  |
| `atsWins` | number |  |
| `avgCoverMargin` | number |  |
| `conference` | string |  |
| `games` | number |  |
| `team` | string |  |
| `teamId` | number |  |
| `year` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /teams/ats` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-teams-ats.md) for the provider-specific parameters and requirements.

