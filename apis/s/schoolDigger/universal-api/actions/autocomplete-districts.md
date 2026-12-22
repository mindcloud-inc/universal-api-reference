# SchoolDigger: Autocomplete Districts

Finds district matches in SchoolDigger by partial search text.

```
POST https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/autocomplete-districts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SchoolDigger `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/autocomplete-districts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/autocomplete-districts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Autocomplete search term. |
| `st` | string | no | Optional two-letter state code filter. |
| `returnCount` | number | no | Number of autocomplete matches to return, from 1 to 20. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "districtid": "string",
      "districtName": "Ava Chen",
      "hasBoundary": true,
      "highGrade": "string",
      "latitude": 1,
      "longitude": 1,
      "lowGrade": "string",
      "rank": 1,
      "rankOf": 1,
      "rankStars": 1,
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
| `city` | string |  |
| `districtid` | string |  |
| `districtName` | string |  |
| `hasBoundary` | boolean |  |
| `highGrade` | string |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `lowGrade` | string |  |
| `rank` | number |  |
| `rankOf` | number |  |
| `rankStars` | number |  |
| `state` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native SchoolDigger API, this operation is `GET /autocomplete/districts` (base URL `https://api.schooldigger.com/v2.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/autocomplete-districts.md) for the provider-specific parameters and requirements.

