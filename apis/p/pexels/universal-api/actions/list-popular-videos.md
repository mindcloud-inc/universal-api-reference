# Pexels: List Popular Videos

Retrieves popular video results from Pexels.

```
POST https://connect.mindcloud.co/v2/universal/apps/pexels/actions/list-popular-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pexels `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pexels/actions/list-popular-videos/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pexels/actions/list-popular-videos/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `minWidth` | number | no | Minimum width in pixels of returned videos. |
| `minHeight` | number | no | Minimum height in pixels of returned videos. |
| `minDuration` | number | no | Minimum duration in seconds of returned videos. |
| `maxDuration` | number | no | Maximum duration in seconds of returned videos. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "next_page": "string",
      "page": 1,
      "per_page": 1,
      "prev_page": "string",
      "total_results": 1,
      "url": "https://example.com",
      "videos": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `next_page` | string | Next page URL when available. |
| `page` | number | Current page number. |
| `per_page` | number | Number of results returned per page. |
| `prev_page` | string | Previous page URL when available. |
| `total_results` | number | Total number of matching results. |
| `url` | string | Pexels URL for popular videos. |
| `videos` | array<object> | Popular video results returned by Pexels. |

## Native endpoint

Through the native Pexels API, this operation is `GET /v1/videos/popular` (base URL `https://api.pexels.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-popular-videos.md) for the provider-specific parameters and requirements.

