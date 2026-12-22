# Curator: List Posts

Retrieves posts for a feed in Curator.

```
POST https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Curator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feedId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feedId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `feedId` | string | yes | ID of the feed whose posts should be listed. |
| `limit` | number | no | Optional page size. |
| `after` | string | no | Pagination cursor for the next page. |
| `before` | string | no | Pagination cursor for the previous page. |
| `networkId` | number | no | Optional network filter. |
| `sourceType` | number | no | Optional source type filter. |
| `status` | string | no | Optional post status filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ads": [
        {}
      ],
      "cache": {},
      "networks": [
        1
      ],
      "pagination": {},
      "postCount": 1,
      "posts": [
        {}
      ],
      "sources": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ads` | array<object> |  |
| `cache` | object |  |
| `networks` | array<number> |  |
| `pagination` | object |  |
| `postCount` | number |  |
| `posts` | array<object> |  |
| `sources` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native Curator API, this operation is `GET /v1/feeds/:FEED_ID/posts` (base URL `https://api.curator.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-posts.md) for the provider-specific parameters and requirements.

