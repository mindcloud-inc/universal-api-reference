# Feedbin: List Feed Entries

Retrieves entries for a specific feed from Feedbin.

```
POST https://connect.mindcloud.co/v2/universal/apps/feedbin/actions/list-feed-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feedbin `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feedbin/actions/list-feed-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feed_id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feedbin/actions/list-feed-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feed_id": 1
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
| `feed_id` | number | yes | Feedbin feed ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `since` | date | no | Return entries created after this ISO 8601 timestamp. |
| `read` | boolean | no | Filter entries by read state. |
| `starred` | boolean | no | Filter entries by starred state. |
| `mode` | string | no | Use extended to include additional entry metadata. |
| `includeOriginal` | boolean | no | Include original entry data if the entry has been updated. |
| `includeEnclosure` | boolean | no | Include podcast/RSS enclosure data. |
| `includeContentDiff` | boolean | no | Include an HTML diff of changed content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "content": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "extracted_content_url": "https://example.com",
      "feed_id": 1,
      "id": 1,
      "published": "2026-05-07T12:00:00.000Z",
      "summary": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `content` | string |  |
| `created_at` | date |  |
| `extracted_content_url` | string |  |
| `feed_id` | number |  |
| `id` | number |  |
| `published` | date |  |
| `summary` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Feedbin API, this operation is `GET feeds/[:feed_id]/entries.json` (base URL `https://api.feedbin.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-feed-entries.md) for the provider-specific parameters and requirements.

