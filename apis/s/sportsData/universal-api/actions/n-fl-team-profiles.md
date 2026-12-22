# SportsData: NFL Team Profiles

Retrieves active NFL team profiles from SportsData.

```
POST https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/n-fl-team-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SportsData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/n-fl-team-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/n-fl-team-profiles/run', {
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
      "averageDraftPosition": 1,
      "averageDraftPosition2QB": 1,
      "averageDraftPositionDynasty": 1,
      "averageDraftPositionPPR": 1,
      "byeWeek": 1,
      "city": "string",
      "conference": "string",
      "defensiveCoordinator": "string",
      "defensiveScheme": "string",
      "division": "string",
      "draftKingsName": "Ava Chen",
      "draftKingsPlayerID": 1,
      "fanDuelName": "Ava Chen",
      "fanDuelPlayerID": 1,
      "fantasyDraftName": "Ava Chen",
      "fantasyDraftPlayerID": 1,
      "fullName": "Ava Chen",
      "globalTeamID": 1,
      "headCoach": "string",
      "key": "string",
      "name": "Ava Chen",
      "offensiveCoordinator": "string",
      "offensiveScheme": "string",
      "playerID": 1,
      "primaryColor": "string",
      "quaternaryColor": "string",
      "secondaryColor": "string",
      "specialTeamsCoach": "string",
      "stadiumDetails": {
        "capacity": 1,
        "city": "string",
        "country": "string",
        "geoLat": 1,
        "geoLong": 1,
        "name": "Ava Chen",
        "playingSurface": "string",
        "stadiumID": 1,
        "state": "string",
        "type": "string"
      },
      "stadiumID": 1,
      "teamID": 1,
      "tertiaryColor": "string",
      "upcomingDraftKingsSalary": 1,
      "upcomingFanDuelSalary": 1,
      "upcomingOpponent": "string",
      "upcomingOpponentPositionRank": 1,
      "upcomingOpponentRank": 1,
      "upcomingSalary": 1,
      "upcomingYahooSalary": 1,
      "wikipediaLogoUrl": "https://example.com",
      "wikipediaWordMarkUrl": "https://example.com",
      "yahooName": "Ava Chen",
      "yahooPlayerID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `averageDraftPosition` | number |  |
| `averageDraftPosition2QB` | number |  |
| `averageDraftPositionDynasty` | number |  |
| `averageDraftPositionPPR` | number |  |
| `byeWeek` | number |  |
| `city` | string |  |
| `conference` | string |  |
| `defensiveCoordinator` | string |  |
| `defensiveScheme` | string |  |
| `division` | string |  |
| `draftKingsName` | string |  |
| `draftKingsPlayerID` | number |  |
| `fanDuelName` | string |  |
| `fanDuelPlayerID` | number |  |
| `fantasyDraftName` | string |  |
| `fantasyDraftPlayerID` | number |  |
| `fullName` | string |  |
| `globalTeamID` | number |  |
| `headCoach` | string |  |
| `key` | string |  |
| `name` | string |  |
| `offensiveCoordinator` | string |  |
| `offensiveScheme` | string |  |
| `playerID` | number |  |
| `primaryColor` | string |  |
| `quaternaryColor` | string |  |
| `secondaryColor` | string |  |
| `specialTeamsCoach` | string |  |
| `stadiumDetails.capacity` | number |  |
| `stadiumDetails.city` | string |  |
| `stadiumDetails.country` | string |  |
| `stadiumDetails.geoLat` | number |  |
| `stadiumDetails.geoLong` | number |  |
| `stadiumDetails.name` | string |  |
| `stadiumDetails.playingSurface` | string |  |
| `stadiumDetails.stadiumID` | number |  |
| `stadiumDetails.state` | string |  |
| `stadiumDetails.type` | string |  |
| `stadiumID` | number |  |
| `teamID` | number |  |
| `tertiaryColor` | string |  |
| `upcomingDraftKingsSalary` | number |  |
| `upcomingFanDuelSalary` | number |  |
| `upcomingOpponent` | string |  |
| `upcomingOpponentPositionRank` | number |  |
| `upcomingOpponentRank` | number |  |
| `upcomingSalary` | number |  |
| `upcomingYahooSalary` | number |  |
| `wikipediaLogoUrl` | string |  |
| `wikipediaWordMarkUrl` | string |  |
| `yahooName` | string |  |
| `yahooPlayerID` | number |  |

## Native endpoint

Through the native SportsData API, this operation is `GET /v3/nfl/scores/json/Teams` (base URL `https://api.sportsdata.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/n-fl-team-profiles.md) for the provider-specific parameters and requirements.

