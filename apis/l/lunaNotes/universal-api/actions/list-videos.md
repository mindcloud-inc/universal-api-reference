# LunaNotes: List Videos

Retrieves videos from LunaNotes.

```
POST https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LunaNotes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-videos/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-videos/run', {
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
| `channelId` | string | no | Filter by YouTube channel ID. |
| `folderId` | string | no | Filter by folder ID. Use null for root videos. |
| `include` | string | no | Comma-separated list of related resources to include. |
| `v` | string | no | Filter by YouTube video ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelId": "string",
      "channelTitle": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "duration": 1,
      "folderId": "string",
      "id": "string",
      "metadata": {},
      "thumbnailUrl": "https://example.com",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": "string",
      "v": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelId` | string | YouTube channel ID. |
| `channelTitle` | string | YouTube channel title. |
| `createdAt` | date | Timestamp when the video record was created. |
| `duration` | number | Video duration in seconds. |
| `folderId` | string | Folder ID when the video is organized in a folder. |
| `id` | string | Unique identifier for the video. |
| `metadata` | object | Provider metadata for the video. |
| `thumbnailUrl` | string | Thumbnail URL when available. |
| `title` | string | Video title. |
| `updatedAt` | date | Timestamp when the video record was last updated. |
| `userId` | string | Owner user ID. |
| `v` | string | Associated YouTube video ID. |

## Native endpoint

Through the native LunaNotes API, this operation is `GET /v1/videos` (base URL `https://api.lunanotes.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-videos.md) for the provider-specific parameters and requirements.

