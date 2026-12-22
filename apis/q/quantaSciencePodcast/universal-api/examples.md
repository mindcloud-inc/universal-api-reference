# Quanta Science Podcast Universal API Examples

These examples use the MindCloud API key and Quanta Science Podcast connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Podcast Episodes



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantaSciencePodcast/actions/list-podcast-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantaSciencePodcast/actions/list-podcast-episodes/run', {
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
      "articleUrl": "https://example.com",
      "audioLength": 1,
      "audioType": "string",
      "audioUrl": "https://example.com",
      "author": "string",
      "description": "string",
      "descriptionHtml": "string",
      "duration": "string",
      "episodeType": "string",
      "guid": "string",
      "imageUrl": "https://example.com",
      "link": "https://example.com",
      "pubDate": "2026-05-07T12:00:00.000Z",
      "season": 1,
      "source": "string",
      "subtitle": "string",
      "summary": "string",
      "summaryHtml": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Podcast Episodes action reference](actions/list-podcast-episodes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/quantaSciencePodcast/latest/actions/list-podcast-episodes).
