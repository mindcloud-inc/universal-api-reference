# College Football Data: List S P

Retrieves SP+ ratings from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-sp/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-sp/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-sp/run', {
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
| `year` | number | no | Year filter, required if team not specified |
| `team` | string | no | Team filter, required if year not specified |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conference": "string",
      "defense": {
        "explosiveness": 1,
        "havoc": {
          "db": 1,
          "frontSeven": 1,
          "total": 1
        },
        "passing": 1,
        "passingDowns": 1,
        "ranking": 1,
        "rating": 1,
        "rushing": 1,
        "standardDowns": 1,
        "success": 1
      },
      "offense": {
        "explosiveness": 1,
        "pace": 1,
        "passing": 1,
        "passingDowns": 1,
        "ranking": 1,
        "rating": 1,
        "runRate": 1,
        "rushing": 1,
        "standardDowns": 1,
        "success": 1
      },
      "ranking": 1,
      "rating": 1,
      "secondOrderWins": 1,
      "sos": 1,
      "specialTeams": {
        "rating": 1
      },
      "team": "string",
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conference` | string |  |
| `defense.explosiveness` | number |  |
| `defense.havoc.db` | number |  |
| `defense.havoc.frontSeven` | number |  |
| `defense.havoc.total` | number |  |
| `defense.passing` | number |  |
| `defense.passingDowns` | number |  |
| `defense.ranking` | number |  |
| `defense.rating` | number |  |
| `defense.rushing` | number |  |
| `defense.standardDowns` | number |  |
| `defense.success` | number |  |
| `offense.explosiveness` | number |  |
| `offense.pace` | number |  |
| `offense.passing` | number |  |
| `offense.passingDowns` | number |  |
| `offense.ranking` | number |  |
| `offense.rating` | number |  |
| `offense.runRate` | number |  |
| `offense.rushing` | number |  |
| `offense.standardDowns` | number |  |
| `offense.success` | number |  |
| `ranking` | number |  |
| `rating` | number |  |
| `secondOrderWins` | number |  |
| `sos` | number |  |
| `specialTeams.rating` | number |  |
| `team` | string |  |
| `year` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /ratings/sp` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sp.md) for the provider-specific parameters and requirements.

