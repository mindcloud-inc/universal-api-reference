# Invidious: Add Video To Auth Playlist



```
POST https://connect.mindcloud.co/v2/universal/apps/invidious/actions/add-video-to-auth-playlist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invidious `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invidious/actions/add-video-to-auth-playlist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "IVPAAAAAAA",
    "videoId": "dQw4w9WgXcQ"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invidious/actions/add-video-to-auth-playlist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "IVPAAAAAAA",
      "videoId": "dQw4w9WgXcQ"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Authenticated playlist ID. Example: `IVPAAAAAAA`. |
| `videoId` | string | yes | Video ID to add to the playlist. Example: `dQw4w9WgXcQ`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "playlistId": "string",
      "success": true,
      "videoId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `playlistId` | string |  |
| `success` | boolean |  |
| `videoId` | string |  |

## Native endpoint

Through the native Invidious API, this operation is `POST /auth/playlists/:id/videos` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-video-to-auth-playlist.md) for the provider-specific parameters and requirements.

