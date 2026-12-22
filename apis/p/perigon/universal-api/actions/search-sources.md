# Perigon: Search Sources

Finds media sources in Perigon by attributes and filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Perigon `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-sources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `domain` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `nytimes.com`. |
| `name` | string | no | Example: `New York Times`. |
| `sourceGroup` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `top100`. |
| `sortBy` | string | no | Example: `monthlyVisits`. |
| `page` | number | no | Example: `0`. |
| `size` | number | no | Example: `10`. |
| `minMonthlyVisits` | number | no | Example: `100000`. |
| `maxMonthlyVisits` | number | no | Example: `5000000`. |
| `country` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `us`. |
| `sourceCountry` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `us`. |
| `sourceState` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `ca`. |
| `sourceCity` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `San Francisco`. |
| `category` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `Tech`. |
| `topic` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `Artificial Intelligence`. |
| `label` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `Opinion`. |
| `paywall` | boolean | no |  |
| `showNumResults` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "numResults": 1,
      "results": [
        {}
      ],
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `numResults` | number |  |
| `results` | array<object> |  |
| `status` | number |  |

## Native endpoint

Through the native Perigon API, this operation is `GET /v1/sources/all` (base URL `https://api.perigon.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-sources.md) for the provider-specific parameters and requirements.

