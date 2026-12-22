# College Football Data: Search Players

Finds players in College Football Data by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/search-players/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/search-players/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchTerm": "Alabama"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/search-players/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchTerm": "Alabama"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchTerm` | string | yes | Search term for matching player name Default: `Alabama`. |
| `year` | number | no | Optional year filter |
| `team` | string | no | Optional team filter |
| `position` | string | no | Optional position abbreviation filter |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "height": 1,
      "hometown": "string",
      "id": "string",
      "jersey": 1,
      "lastName": "Chen",
      "name": "Ava Chen",
      "position": "string",
      "team": "string",
      "teamColor": "string",
      "teamColorSecondary": "string",
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstName` | string |  |
| `height` | number |  |
| `hometown` | string |  |
| `id` | string |  |
| `jersey` | number |  |
| `lastName` | string |  |
| `name` | string |  |
| `position` | string |  |
| `team` | string |  |
| `teamColor` | string |  |
| `teamColorSecondary` | string |  |
| `weight` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /player/search` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-players.md) for the provider-specific parameters and requirements.

