# All Things Considered Podcast: Get Embedded Player Metadata

Retrieves embedded player metadata from All Things Considered Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-embedded-player-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a All Things Considered Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-embedded-player-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storyId": "nx-s1-5803566",
    "mediaId": "nx-s1-9750301"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-embedded-player-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storyId": "nx-s1-5803566",
      "mediaId": "nx-s1-9750301"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storyId` | string | yes | Default: `nx-s1-5803566`. |
| `mediaId` | string | yes | Default: `nx-s1-9750301`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audioTitle": "string",
      "audioUrl": "https://example.com",
      "available": true,
      "duration": 1,
      "mediaId": "string",
      "seekable": true,
      "slug": "string",
      "slugUrl": "https://example.com",
      "storyId": "string",
      "storyUrl": "https://example.com",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioTitle` | string |  |
| `audioUrl` | string |  |
| `available` | boolean |  |
| `duration` | number |  |
| `mediaId` | string |  |
| `seekable` | boolean |  |
| `slug` | string |  |
| `slugUrl` | string |  |
| `storyId` | string |  |
| `storyUrl` | string |  |
| `title` | string |  |

## Native endpoint

Through the native All Things Considered Podcast API, this operation is `GET /player/embed/:storyId/:mediaId` (base URL `https://www.npr.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-embedded-player-metadata.md) for the provider-specific parameters and requirements.

