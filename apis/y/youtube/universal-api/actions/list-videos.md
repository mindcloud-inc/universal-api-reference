# YouTube: List Videos

Retrieves one or more videos from YouTube.

```
POST https://connect.mindcloud.co/v2/universal/apps/youtube/actions/list-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YouTube `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youtube/actions/list-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "part": "snippet,contentDetails,statistics"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youtube/actions/list-videos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "part": "snippet,contentDetails,statistics"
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
| `part` | string | yes | Required response parts. Default: `snippet,contentDetails,statistics`. |
| `chart` | string | no | Video chart to retrieve, for example mostPopular. Do not combine with Video ID or My Rating. |
| `id` | string | no | Comma-separated video IDs. Accepts multiple values in one string, delimited by `,`. |
| `myRating` | string | no | Filter by your rating (like/dislike). |
| `regionCode` | string | no | ISO 3166-1 alpha-2 region code. Use with Chart requests such as mostPopular. |
| `videoCategoryId` | string | no | Filter by video category ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentDetails": {
        "duration": "string"
      },
      "etag": "string",
      "id": "string",
      "kind": "string",
      "snippet": {
        "channelTitle": "string",
        "description": "string",
        "publishedAt": "2026-05-07T12:00:00.000Z",
        "title": "string"
      },
      "statistics": {
        "likeCount": "string",
        "viewCount": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentDetails.duration` | string |  |
| `etag` | string |  |
| `id` | string |  |
| `kind` | string |  |
| `snippet.channelTitle` | string |  |
| `snippet.description` | string |  |
| `snippet.publishedAt` | date |  |
| `snippet.title` | string |  |
| `statistics.likeCount` | string |  |
| `statistics.viewCount` | string |  |

## Native endpoint

Through the native YouTube API, this operation is `GET /youtube/v3/videos` (base URL `https://www.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-videos.md) for the provider-specific parameters and requirements.

