# SportsData: NBA Stadiums

Retrieves NBA stadiums from SportsData.

```
POST https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-stadiums/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SportsData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-stadiums/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nba-stadiums/run', {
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
      "active": true,
      "address": "string",
      "capacity": 1,
      "city": "string",
      "country": "string",
      "geoLat": 1,
      "geoLong": 1,
      "name": "Ava Chen",
      "stadiumID": 1,
      "state": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the venue is active. |
| `address` | string | Street address. |
| `capacity` | number | Venue capacity. |
| `city` | string | City. |
| `country` | string | Country. |
| `geoLat` | number | Latitude. |
| `geoLong` | number | Longitude. |
| `name` | string | Stadium name. |
| `stadiumID` | number | SportsData stadium identifier. |
| `state` | string | State or region. |
| `zip` | string | Postal code. |

## Native endpoint

Through the native SportsData API, this operation is `GET /v3/nba/scores/json/Stadiums` (base URL `https://api.sportsdata.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/nba-stadiums.md) for the provider-specific parameters and requirements.

