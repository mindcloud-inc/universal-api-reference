# All Things Considered Podcast: Get Story Details

Retrieves story details from All Things Considered Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-story-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a All Things Considered Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-story-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "year": "2026",
    "month": "04",
    "day": "29",
    "storyId": "nx-s1-5803566",
    "slug": "musk-continued-his-testimony-from-yesterday-in-lawsuit-against-openai"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-story-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "year": "2026",
      "month": "04",
      "day": "29",
      "storyId": "nx-s1-5803566",
      "slug": "musk-continued-his-testimony-from-yesterday-in-lawsuit-against-openai"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `year` | string | yes | Default: `2026`. |
| `month` | string | yes | Default: `04`. |
| `day` | string | yes | Default: `29`. |
| `storyId` | string | yes | Default: `nx-s1-5803566`. |
| `slug` | string | yes | Default: `musk-continued-his-testimony-from-yesterday-in-lawsuit-against-openai`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audioUrl": "https://example.com",
      "author": "string",
      "canonicalUrl": "https://example.com",
      "description": "string",
      "duration": 1,
      "imageUrl": "https://example.com",
      "mediaId": "string",
      "publishDateTime": "string",
      "storyId": "string",
      "title": "string",
      "topic": "string",
      "transcriptUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioUrl` | string |  |
| `author` | string |  |
| `canonicalUrl` | string |  |
| `description` | string |  |
| `duration` | number |  |
| `imageUrl` | string |  |
| `mediaId` | string |  |
| `publishDateTime` | string |  |
| `storyId` | string |  |
| `title` | string |  |
| `topic` | string |  |
| `transcriptUrl` | string |  |

## Native endpoint

Through the native All Things Considered Podcast API, this operation is `GET /:year/:month/:day/:storyId/:slug` (base URL `https://www.npr.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-story-details.md) for the provider-specific parameters and requirements.

