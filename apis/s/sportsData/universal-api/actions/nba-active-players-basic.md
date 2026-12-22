# SportsData: NBA Active Players Basic

Retrieves active NBA player profiles from SportsData.

```
POST https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-active-players-basic/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SportsData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-active-players-basic/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-active-players-basic/run', {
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
      "birthCity": "string",
      "birthCountry": "string",
      "birthDate": "2026-05-07T12:00:00.000Z",
      "birthState": "string",
      "firstName": "Ava",
      "globalTeamID": 1,
      "height": 1,
      "jersey": 1,
      "lastName": "Chen",
      "playerID": 1,
      "position": "string",
      "positionCategory": "string",
      "sportsDataID": "string",
      "status": "string",
      "team": "string",
      "teamID": 1,
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `birthCity` | string | Birth city. |
| `birthCountry` | string | Birth country. |
| `birthDate` | date | Player birth date. |
| `birthState` | string | Birth state or region. |
| `firstName` | string | Player first name. |
| `globalTeamID` | number | Global team identifier. |
| `height` | number | Player height in inches. |
| `jersey` | number | Jersey number. |
| `lastName` | string | Player last name. |
| `playerID` | number | SportsData player identifier. |
| `position` | string | Roster position. |
| `positionCategory` | string | Broad position group. |
| `sportsDataID` | string | Provider SportsData string identifier. |
| `status` | string | Roster status. |
| `team` | string | Team abbreviation. |
| `teamID` | number | Team identifier. |
| `weight` | number | Player weight. |

## Native endpoint

Through the native SportsData API, this operation is `GET /v3/nba/scores/json/PlayersActiveBasic` (base URL `https://api.sportsdata.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/nba-active-players-basic.md) for the provider-specific parameters and requirements.

