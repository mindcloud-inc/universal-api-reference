# All Things Considered Podcast: List Archive Shows By Date

Retrieves archived shows by date from All Things Considered Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/list-archive-shows-by-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a All Things Considered Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/list-archive-shows-by-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2026-04-29"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/list-archive-shows-by-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "2026-04-29"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | Archive date to load, formatted as YYYY-MM-DD. Default: `2026-04-29`. Example: `2026-04-29`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliation": "string",
      "audioUrl": "https://example.com",
      "available": true,
      "duration": 1,
      "mediaId": "string",
      "program": "string",
      "slug": "string",
      "storyId": "string",
      "storyUrl": "https://example.com",
      "title": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliation` | string |  |
| `audioUrl` | string |  |
| `available` | boolean |  |
| `duration` | number |  |
| `mediaId` | string |  |
| `program` | string |  |
| `slug` | string |  |
| `storyId` | string |  |
| `storyUrl` | string |  |
| `title` | string |  |
| `uid` | string |  |

## Native endpoint

Through the native All Things Considered Podcast API, this operation is `GET /programs/all-things-considered/archive` (base URL `https://www.npr.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-archive-shows-by-date.md) for the provider-specific parameters and requirements.

