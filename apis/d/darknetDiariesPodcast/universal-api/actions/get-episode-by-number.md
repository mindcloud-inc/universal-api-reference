# Darknet Diaries Podcast: Get Episode By Number

Retrieves a podcast episode by episode number from Darknet Diaries Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/darknetDiariesPodcast/actions/get-episode-by-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Darknet Diaries Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/darknetDiariesPodcast/actions/get-episode-by-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "episodeNumber": "172"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/darknetDiariesPodcast/actions/get-episode-by-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "episodeNumber": "172"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `episodeNumber` | number | yes | Episode number from the podcast feed. Example: `172`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audioLengthBytes": 1,
      "audioType": "string",
      "audioUrl": "https://example.com",
      "author": "string",
      "contentHtml": "string",
      "descriptionHtml": "string",
      "duration": "string",
      "episodeNumber": 1,
      "episodeTitle": "string",
      "episodeType": "string",
      "explicit": true,
      "guid": "string",
      "imageUrl": "https://example.com",
      "link": "https://example.com",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "seasonNumber": 1,
      "summary": "string",
      "title": "string",
      "transcriptType": "string",
      "transcriptUrl": "https://example.com"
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
| `author` | string |  |
| `contentHtml` | string |  |
| `descriptionHtml` | string |  |
| `duration` | string |  |
| `episodeNumber` | number |  |
| `episodeTitle` | string |  |
| `episodeType` | string |  |
| `explicit` | boolean |  |
| `guid` | string |  |
| `imageUrl` | string |  |
| `link` | string |  |
| `publishedAt` | date |  |
| `seasonNumber` | number |  |
| `summary` | string |  |
| `title` | string |  |
| `transcriptType` | string |  |
| `transcriptUrl` | string |  |

## Native endpoint

Through the native Darknet Diaries Podcast API, this operation is `GET /` (base URL `https://podcast.darknetdiaries.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-episode-by-number.md) for the provider-specific parameters and requirements.

