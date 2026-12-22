# College Football Data: List Coaches

Retrieves historical head coach records from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-coaches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-coaches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-coaches/run', {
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
| `firstName` | string | no | Optional first name filter |
| `lastName` | string | no | Optional last name filter |
| `team` | string | no | Optional team filter |
| `year` | number | no | Optional year filter |
| `minYear` | number | no | Optional start year range filter |
| `maxYear` | number | no | Optional end year range filter |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "hireDate": "string",
      "lastName": "Chen",
      "seasons": {
        "games": 1,
        "losses": 1,
        "postseasonRank": 1,
        "preseasonRank": 1,
        "school": "string",
        "spDefense": 1,
        "spOffense": 1,
        "spOverall": 1,
        "srs": 1,
        "ties": 1,
        "wins": 1,
        "year": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstName` | string |  |
| `hireDate` | string |  |
| `lastName` | string |  |
| `seasons.games` | number |  |
| `seasons.losses` | number |  |
| `seasons.postseasonRank` | number |  |
| `seasons.preseasonRank` | number |  |
| `seasons.school` | string |  |
| `seasons.spDefense` | number |  |
| `seasons.spOffense` | number |  |
| `seasons.spOverall` | number |  |
| `seasons.srs` | number |  |
| `seasons.ties` | number |  |
| `seasons.wins` | number |  |
| `seasons.year` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /coaches` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-coaches.md) for the provider-specific parameters and requirements.

