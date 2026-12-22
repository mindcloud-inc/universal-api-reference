# College Football Data: List Roster

Retrieves historical team rosters from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-roster/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-roster/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-roster/run', {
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
| `team` | string | no | Optional team filter |
| `year` | number | no | Optional year filter, defaults to 2025 |
| `classification` | string | no | Optional filter to only include players from FBS or FCS teams |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "height": 1,
      "homeCity": "string",
      "homeCountry": "string",
      "homeCountyFIPS": "string",
      "homeLatitude": 1,
      "homeLongitude": 1,
      "homeState": "string",
      "id": "string",
      "jersey": 1,
      "lastName": "Chen",
      "position": "string",
      "recruitIds": [
        "string"
      ],
      "team": "string",
      "weight": 1,
      "year": 1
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
| `homeCity` | string |  |
| `homeCountry` | string |  |
| `homeCountyFIPS` | string |  |
| `homeLatitude` | number |  |
| `homeLongitude` | number |  |
| `homeState` | string |  |
| `id` | string |  |
| `jersey` | number |  |
| `lastName` | string |  |
| `position` | string |  |
| `recruitIds` | array<string> |  |
| `team` | string |  |
| `weight` | number |  |
| `year` | number |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /roster` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-roster.md) for the provider-specific parameters and requirements.

