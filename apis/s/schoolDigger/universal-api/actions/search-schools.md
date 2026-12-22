# SchoolDigger: Search Schools

Finds schools in SchoolDigger by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/search-schools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SchoolDigger `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/search-schools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "st": "WA"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/search-schools/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "st": "WA"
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
| `city` | string | no | Filter schools by city. |
| `districtID` | string | no | Filter schools to a SchoolDigger district ID. |
| `q` | string | no | School name or city search term. Default: `Lincoln`. |
| `st` | string | yes | Two-letter state code, such as WA or NJ. Default: `WA`. |
| `zip` | string | no | Filter schools by five-digit ZIP code. |
| `level` | list | no | School level filter. One of: `0`, `1`, `2`, `3`, `4`, `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "county": {},
      "district": {},
      "highGrade": "string",
      "isPrivate": true,
      "lowGrade": "string",
      "phone": "string",
      "rankHistory": [
        {}
      ],
      "schoolid": "string",
      "schoolLevel": "string",
      "schoolName": "Ava Chen",
      "schoolYearlyDetails": [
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
| `county` | object |  |
| `district` | object |  |
| `highGrade` | string |  |
| `isPrivate` | boolean |  |
| `lowGrade` | string |  |
| `phone` | string |  |
| `rankHistory` | array<object> |  |
| `schoolid` | string | SchoolDigger school ID. |
| `schoolLevel` | string |  |
| `schoolName` | string |  |
| `schoolYearlyDetails` | array<object> |  |
| `url` | string |  |

## Native endpoint

Through the native SchoolDigger API, this operation is `GET /schools` (base URL `https://api.schooldigger.com/v2.3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-schools.md) for the provider-specific parameters and requirements.

