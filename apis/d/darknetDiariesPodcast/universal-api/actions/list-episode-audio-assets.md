# Darknet Diaries Podcast: List Episode Audio Assets

Retrieves episode audio assets from Darknet Diaries Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/darknetDiariesPodcast/actions/list-episode-audio-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Darknet Diaries Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/darknetDiariesPodcast/actions/list-episode-audio-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/darknetDiariesPodcast/actions/list-episode-audio-assets/run', {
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
      "audioLengthBytes": 1,
      "audioType": "string",
      "audioUrl": "https://example.com",
      "episodeNumber": 1,
      "episodeTitle": "string",
      "guid": "string",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioLengthBytes` | number |  |
| `audioType` | string |  |
| `audioUrl` | string |  |
| `episodeNumber` | number |  |
| `episodeTitle` | string |  |
| `guid` | string |  |
| `publishedAt` | date |  |
| `title` | string |  |

## Native endpoint

Through the native Darknet Diaries Podcast API, this operation is `GET /` (base URL `https://podcast.darknetdiaries.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-episode-audio-assets.md) for the provider-specific parameters and requirements.

