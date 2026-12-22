# Video Indexer (V2): Get Video Thumbnail

Retrieves a video thumbnail from Video Indexer (V2).

```
POST https://connect.mindcloud.co/v2/universal/apps/videoIndexerV2/actions/get-video-thumbnail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Video Indexer (V2) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/videoIndexerV2/actions/get-video-thumbnail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": "string",
    "accountId": "string",
    "videoId": "string",
    "thumbnailId": "string",
    "accessToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/videoIndexerV2/actions/get-video-thumbnail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "location": "string",
      "accountId": "string",
      "videoId": "string",
      "thumbnailId": "string",
      "accessToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | yes | Indicates the Azure region to which the call should be routed. |
| `accountId` | string | yes | Video Indexer account ID. |
| `videoId` | string | yes | The video ID. |
| `thumbnailId` | string | yes | The thumbnail ID. |
| `accessToken` | string | yes | An account access token with read permissions. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native Video Indexer (V2) API, this operation is `GET /:location/Accounts/:accountId/Videos/:videoId/Thumbnails/:thumbnailId` (base URL `https://api.videoindexer.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-thumbnail.md) for the provider-specific parameters and requirements.

