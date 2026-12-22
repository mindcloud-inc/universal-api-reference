# SportsData: NBA Referees

Retrieves NBA referees from SportsData.

```
POST https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-referees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SportsData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-referees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-referees/run', {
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
      "college": "string",
      "experience": 1,
      "name": "Ava Chen",
      "number": 1,
      "position": "string",
      "refereeID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `college` | string | College or prior affiliation. |
| `experience` | number | Years of NBA officiating experience. |
| `name` | string | Referee full name. |
| `number` | number | Uniform number. |
| `position` | string | Role or assignment slot when provided. |
| `refereeID` | number | SportsData referee identifier. |

## Native endpoint

Through the native SportsData API, this operation is `GET /v3/nba/scores/json/Referees` (base URL `https://api.sportsdata.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/nba-referees.md) for the provider-specific parameters and requirements.

