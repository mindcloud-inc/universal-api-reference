# Hard Fork Podcast Universal API Examples

These examples use the MindCloud API key and Hard Fork Podcast connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Episodes

Retrieves podcast episodes from Hard Fork Podcast.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hardForkPodcast/actions/list-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hardForkPodcast/actions/list-episodes/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "content:encoded": {},
      "description": {},
      "enclosure": {},
      "guid": "string",
      "itunes:duration": "string",
      "itunes:episode": "string",
      "itunes:episodeType": "string",
      "itunes:explicit": "string",
      "itunes:subtitle": "string",
      "itunes:summary": "string",
      "link": "https://example.com",
      "pubDate": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Episodes action reference](actions/list-episodes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hardForkPodcast/latest/actions/list-episodes).
