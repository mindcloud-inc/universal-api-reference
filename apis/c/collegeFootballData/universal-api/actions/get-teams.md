# College Football Data: List Teams

Retrieves team information from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-teams/run', {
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
| `conference` | string | no | Optional conference abbreviation filter |
| `year` | number | no | Optional year filter to get historical conference affiliations |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abbreviation": "string",
      "alternateColor": "string",
      "alternateNames": [
        "Ava Chen"
      ],
      "classification": "string",
      "color": "string",
      "conference": "string",
      "division": "string",
      "id": 1,
      "location": {
        "capacity": 1,
        "city": "string",
        "constructionYear": 1,
        "countryCode": "string",
        "dome": true,
        "elevation": "string",
        "grass": true,
        "id": 1,
        "latitude": 1,
        "longitude": 1,
        "name": "Ava Chen",
        "state": "string",
        "timezone": "string",
        "zip": "string"
      },
      "logos": [
        "string"
      ],
      "mascot": "string",
      "school": "string",
      "twitter": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abbreviation` | string |  |
| `alternateColor` | string |  |
| `alternateNames` | array<string> |  |
| `classification` | string |  |
| `color` | string |  |
| `conference` | string |  |
| `division` | string |  |
| `id` | number |  |
| `location.capacity` | number |  |
| `location.city` | string |  |
| `location.constructionYear` | number |  |
| `location.countryCode` | string |  |
| `location.dome` | boolean |  |
| `location.elevation` | string |  |
| `location.grass` | boolean |  |
| `location.id` | number |  |
| `location.latitude` | number |  |
| `location.longitude` | number |  |
| `location.name` | string |  |
| `location.state` | string |  |
| `location.timezone` | string |  |
| `location.zip` | string |  |
| `logos` | array<string> |  |
| `mascot` | string |  |
| `school` | string |  |
| `twitter` | string |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /teams` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-teams.md) for the provider-specific parameters and requirements.

