# SportsData: NBA Current Season

Retrieves the current NBA season from SportsData.

```
POST https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-current-season/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SportsData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-current-season/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-current-season/run', {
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
      "apiSeason": "string",
      "description": "string",
      "endYear": 1,
      "postSeasonStartDate": "2026-05-07T12:00:00.000Z",
      "regularSeasonStartDate": "2026-05-07T12:00:00.000Z",
      "season": 1,
      "seasonType": "string",
      "startYear": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiSeason` | string | Provider API season token. |
| `description` | string | Season label. |
| `endYear` | number | Season end year. |
| `postSeasonStartDate` | date | Postseason start date. |
| `regularSeasonStartDate` | date | Regular season start date. |
| `season` | number | Season year. |
| `seasonType` | string | Season type code. |
| `startYear` | number | Season start year. |

## Native endpoint

Through the native SportsData API, this operation is `GET /v3/nba/scores/json/CurrentSeason` (base URL `https://api.sportsdata.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/nba-current-season.md) for the provider-specific parameters and requirements.

