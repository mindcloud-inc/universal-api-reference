# All Things Considered Podcast Universal API Examples

These examples use the MindCloud API key and All Things Considered Podcast connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Stories

Retrieves recent stories from All Things Considered Podcast.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/list-stories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/list-stories/run', {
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
      "content:encoded": {
        "_cdata": "string"
      },
      "dc:creator": "string",
      "description": "string",
      "guid": "string",
      "link": "https://example.com",
      "pubDate": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Stories action reference](actions/list-stories.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/allThingsConsideredPodcast/latest/actions/list-stories).
