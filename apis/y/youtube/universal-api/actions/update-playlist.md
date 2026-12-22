# YouTube: Update Playlist

Updates an existing playlist in YouTube.

```
POST https://connect.mindcloud.co/v2/universal/apps/youtube/actions/update-playlist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YouTube `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youtube/actions/update-playlist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "part": "string",
    "playlistId": "string",
    "title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youtube/actions/update-playlist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "part": "string",
      "playlistId": "string",
      "title": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `part` | string | yes | Comma-separated playlist resource parts to include in the response and update. |
| `playlistId` | string | yes | Playlist ID. |
| `title` | string | yes | Playlist title. |
| `description` | string | no | Playlist description. |
| `privacyStatus` | string | no | Playlist visibility status. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `onBehalfOfContentOwner` | string | no | Content owner ID when acting on behalf of a CMS user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentDetails": {
        "itemCount": 1
      },
      "etag": "string",
      "id": "string",
      "kind": "string",
      "player": {
        "embedHtml": "string"
      },
      "snippet": {
        "channelTitle": "string",
        "description": "string",
        "title": "string"
      },
      "status": {
        "privacyStatus": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentDetails.itemCount` | number |  |
| `etag` | string |  |
| `id` | string |  |
| `kind` | string |  |
| `player.embedHtml` | string |  |
| `snippet.channelTitle` | string |  |
| `snippet.description` | string |  |
| `snippet.title` | string |  |
| `status.privacyStatus` | string |  |

## Native endpoint

Through the native YouTube API, this operation is `PUT /youtube/v3/playlists` (base URL `https://www.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-playlist.md) for the provider-specific parameters and requirements.

