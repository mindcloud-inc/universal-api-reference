# Invidious: Remove Video From Auth Playlist



```
POST https://connect.mindcloud.co/v2/universal/apps/invidious/actions/remove-video-from-auth-playlist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invidious `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invidious/actions/remove-video-from-auth-playlist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "IVPAAAAAAA",
    "index": "playlist-index-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invidious/actions/remove-video-from-auth-playlist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "IVPAAAAAAA",
      "index": "playlist-index-id"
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
| `index` | string | yes | Playlist video indexId to remove. Example: `playlist-index-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "index": "string",
      "message": "string",
      "playlistId": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `index` | string |  |
| `message` | string |  |
| `playlistId` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Invidious API, this operation is `DELETE /auth/playlists/:id/videos/:index` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-video-from-auth-playlist.md) for the provider-specific parameters and requirements.

