# SportsData: NBA Games By Date

Retrieves NBA games from SportsData by date.

```
POST https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-games-by-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SportsData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-games-by-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2026-APR-09"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-games-by-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "2026-APR-09"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | Game date for the NBA games feed. Example: `2026-APR-09`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendance": 1,
      "awayTeam": "string",
      "awayTeamID": 1,
      "awayTeamMoneyLine": 1,
      "awayTeamScore": 1,
      "channel": "string",
      "crewChiefID": 1,
      "dateTime": "2026-05-07T12:00:00.000Z",
      "dateTimeUTC": "2026-05-07T12:00:00.000Z",
      "day": "2026-05-07T12:00:00.000Z",
      "gameEndDateTime": "2026-05-07T12:00:00.000Z",
      "gameID": 1,
      "globalAwayTeamID": 1,
      "globalGameID": 1,
      "globalHomeTeamID": 1,
      "homeTeam": "string",
      "homeTeamID": 1,
      "homeTeamMoneyLine": 1,
      "homeTeamScore": 1,
      "inseasonTournament": true,
      "isClosed": true,
      "lastPlay": "string",
      "neutralVenue": true,
      "overUnder": 1,
      "pointSpread": 1,
      "quarters": [
        {}
      ],
      "refereeID": 1,
      "season": 1,
      "seasonType": 1,
      "stadiumID": 1,
      "status": "string",
      "umpireID": 1,
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendance` | number | Reported attendance. |
| `awayTeam` | string | Away team abbreviation. |
| `awayTeamID` | number | Away team identifier. |
| `awayTeamMoneyLine` | number | Away team moneyline. |
| `awayTeamScore` | number | Away team score. |
| `channel` | string | Broadcast channel. |
| `crewChiefID` | number | Crew chief identifier. |
| `dateTime` | date | Scheduled local game time. |
| `dateTimeUTC` | date | Scheduled UTC game time. |
| `day` | date | Calendar day for the game. |
| `gameEndDateTime` | date | Game end timestamp. |
| `gameID` | number | SportsData game identifier. |
| `globalAwayTeamID` | number | Global away team identifier. |
| `globalGameID` | number | Global game identifier. |
| `globalHomeTeamID` | number | Global home team identifier. |
| `homeTeam` | string | Home team abbreviation. |
| `homeTeamID` | number | Home team identifier. |
| `homeTeamMoneyLine` | number | Home team moneyline. |
| `homeTeamScore` | number | Home team score. |
| `inseasonTournament` | boolean | Whether the game is part of the in-season tournament. |
| `isClosed` | boolean | Whether the game is closed. |
| `lastPlay` | string | Most recent play summary. |
| `neutralVenue` | boolean | Whether the game is at a neutral venue. |
| `overUnder` | number | Over/under total. |
| `pointSpread` | number | Point spread for the game. |
| `quarters` | array<object> | Per-quarter scoring details when available. |
| `refereeID` | number | Referee identifier. |
| `season` | number | Season year for the game. |
| `seasonType` | number | SportsData season type code. |
| `stadiumID` | number | Venue identifier. |
| `status` | string | Current game status. |
| `umpireID` | number | Umpire identifier. |
| `updated` | date | Last provider update timestamp. |

## Native endpoint

Through the native SportsData API, this operation is `GET /v3/nba/scores/json/GamesByDate/:date` (base URL `https://api.sportsdata.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/nba-games-by-date.md) for the provider-specific parameters and requirements.

