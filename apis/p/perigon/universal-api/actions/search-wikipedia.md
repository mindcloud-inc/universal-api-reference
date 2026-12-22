# Perigon: Search Wikipedia

Finds Wikipedia pages through Perigon by text or metadata.

```
POST https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-wikipedia/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Perigon `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-wikipedia/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-wikipedia/run', {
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
| `q` | string | no | Example: `machine learning`. |
| `title` | string | no | Example: `Artificial intelligence`. |
| `category` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `Computer science`. |
| `wikidataId` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `Q11660`. |
| `wikidataInstanceOfLabel` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `technology`. |
| `wikiCode` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `enwiki`. |
| `pageviewsFrom` | number | no | Example: `100`. |
| `pageviewsTo` | number | no | Example: `100000`. |
| `withPageviews` | boolean | no |  |
| `sortBy` | string | no | Example: `relevance`. |
| `size` | number | no | Example: `10`. |
| `page` | number | no | Example: `0`. |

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

Through the native Perigon API, this operation is `GET /v1/wikipedia/all` (base URL `https://api.perigon.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-wikipedia.md) for the provider-specific parameters and requirements.

