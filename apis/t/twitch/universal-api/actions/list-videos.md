# Twitch: List Videos

Retrieves video records and metadata from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-videos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | An ID that identifies the video to get. Specify this parameter up to 100 times. Accepts multiple values as an array. |
| `userId` | string | no | The ID of the user who owns the video. |
| `gameId` | string | no | The ID of the game whose videos you want to get. |
| `language` | string | no | A filter to limit the response to videos in the specified language. |
| `period` | string | no | A filter that determines the period during which the video was created. |
| `sort` | string | no | Sort order for the results. Valid values are time, trending, and views. |
| `type` | string | no | Filter videos by type. Valid values are all, upload, archive, and highlight. |
| `first` | number | no | Maximum number of videos to return. Minimum 1, maximum 100. |
| `after` | string | no | Cursor for forward pagination. |
| `before` | string | no | Cursor for backward pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "description": "string",
      "duration": "string",
      "id": "string",
      "language": "string",
      "mutedSegments": {},
      "publishedAt": "string",
      "streamId": "string",
      "thumbnailUrl": "https://example.com",
      "title": "string",
      "type": "string",
      "url": "https://example.com",
      "userId": "string",
      "userLogin": "string",
      "userName": "Ava Chen",
      "viewable": "string",
      "viewCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `description` | string |  |
| `duration` | string |  |
| `id` | string |  |
| `language` | string |  |
| `mutedSegments` | object |  |
| `publishedAt` | string |  |
| `streamId` | string |  |
| `thumbnailUrl` | string |  |
| `title` | string |  |
| `type` | string |  |
| `url` | string |  |
| `userId` | string |  |
| `userLogin` | string |  |
| `userName` | string |  |
| `viewable` | string |  |
| `viewCount` | number |  |

## Native endpoint

Through the native Twitch API, this operation is `GET /videos` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-videos.md) for the provider-specific parameters and requirements.

