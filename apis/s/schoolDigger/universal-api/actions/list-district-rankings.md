# SchoolDigger: List District Rankings

Retrieves district rankings from SchoolDigger.

```
POST https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/list-district-rankings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SchoolDigger `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/list-district-rankings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "st": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/list-district-rankings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "st": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `st` | string | yes | Two-letter state code for the ranking list. |
| `year` | number | no | Ranking year. Defaults to the most recent year when omitted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "districtID": "string",
      "districtName": "Ava Chen",
      "districtYearlyDetails": [
        {}
      ],
      "numberHighSchools": 1,
      "numberMiddleSchools": 1,
      "numberPrimarySchools": 1,
      "numberTotalSchools": 1,
      "rankHistory": [
        {}
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `districtID` | string |  |
| `districtName` | string |  |
| `districtYearlyDetails` | array<object> |  |
| `numberHighSchools` | number |  |
| `numberMiddleSchools` | number |  |
| `numberPrimarySchools` | number |  |
| `numberTotalSchools` | number |  |
| `rankHistory` | array<object> |  |
| `url` | string |  |

## Native endpoint

Through the native SchoolDigger API, this operation is `GET /rankings/districts/:st` (base URL `https://api.schooldigger.com/v2.3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-district-rankings.md) for the provider-specific parameters and requirements.

