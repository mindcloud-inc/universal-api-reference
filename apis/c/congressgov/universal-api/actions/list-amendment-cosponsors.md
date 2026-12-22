# Congress.gov: List Amendment Cosponsors

Retrieves cosponsors for an amendment from Congress.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/list-amendment-cosponsors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Congress.gov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/list-amendment-cosponsors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "congress": "118",
    "amendmentType": "samdt",
    "amendmentNumber": "2137"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/list-amendment-cosponsors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "congress": "118",
      "amendmentType": "samdt",
      "amendmentNumber": "2137"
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
| `congress` | number | yes | The congress number. For example, 118. Example: `118`. |
| `amendmentType` | string | yes | The amendment type. Values include hamdt, samdt, or suamdt. Example: `samdt`. |
| `amendmentNumber` | number | yes | The amendment's assigned number. For example, 2137. Example: `2137`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cosponsors": [
        {}
      ],
      "pagination": {},
      "request": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cosponsors` | array<object> |  |
| `pagination` | object |  |
| `request` | object |  |

## Native endpoint

Through the native Congress.gov API, this operation is `GET /amendment/:congress/:amendmentType/:amendmentNumber/cosponsors` (base URL `https://api.congress.gov/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-amendment-cosponsors.md) for the provider-specific parameters and requirements.

