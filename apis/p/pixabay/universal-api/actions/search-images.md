# Pixabay: Search Images

Finds images in Pixabay.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixabay/actions/search-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pixabay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixabay/actions/search-images/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixabay/actions/search-images/run', {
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
| `q` | string | no | Search term to match against Pixabay images. |
| `page` | number | no | Page number for paginated results. |
| `perPage` | number | no | Number of results to return per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hits": [
        {}
      ],
      "total": 1,
      "totalHits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hits` | array<object> | Image results returned by Pixabay. |
| `total` | number | Total number of matches for the query. |
| `totalHits` | number | Number of accessible results available through the API. |

## Native endpoint

Through the native Pixabay API, this operation is `GET /api/` (base URL `https://pixabay.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-images.md) for the provider-specific parameters and requirements.

