# Apple News and Music: List Top Music Videos (Top 100)

Retrieves the top 100 music videos from Apple Music charts.

```
POST https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/list-top-music-videos-top100/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apple News and Music `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/list-top-music-videos-top100/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/list-top-music-videos-top100/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "artistName": "Ava Chen",
      "artworkUrl100": "https://example.com",
      "genres": [
        {}
      ],
      "id": "string",
      "kind": "string",
      "name": "Ava Chen",
      "releaseDate": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `artistName` | string | Artist, author, publisher, or show name. |
| `artworkUrl100` | string | 100x100 artwork image URL. |
| `genres` | array<object> | Genres attached to the chart result. |
| `id` | string | Apple identifier for the chart result. |
| `kind` | string | Apple chart item type such as songs, albums, playlists, apps, books, podcasts, or audiobooks. |
| `name` | string | Title of the charted item. |
| `releaseDate` | date | Release or publish date when Apple includes one. |
| `url` | string | Apple URL for the chart result. |

## Native endpoint

Through the native Apple News and Music API, this operation is `GET https://rss.marketingtools.apple.com/api/v2/us/music/most-played/100/music-videos.json` (base URL `https://itunes.apple.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-top-music-videos-top100.md) for the provider-specific parameters and requirements.

