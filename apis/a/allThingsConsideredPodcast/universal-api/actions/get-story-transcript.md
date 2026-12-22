# All Things Considered Podcast: Get Story Transcript

Retrieves a story transcript from All Things Considered Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-story-transcript/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a All Things Considered Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-story-transcript/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storyId": "nx-s1-5803566"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/get-story-transcript/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storyId": "nx-s1-5803566"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "storyId": "string",
      "title": "string",
      "transcriptText": "string",
      "transcriptUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `storyId` | string |  |
| `title` | string |  |
| `transcriptText` | string |  |
| `transcriptUrl` | string |  |

## Native endpoint

Through the native All Things Considered Podcast API, this operation is `GET /transcripts/:storyId` (base URL `https://www.npr.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-story-transcript.md) for the provider-specific parameters and requirements.

