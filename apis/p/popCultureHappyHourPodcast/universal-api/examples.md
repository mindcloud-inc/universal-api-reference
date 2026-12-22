# Pop Culture Happy Hour Podcast Universal API Examples

These examples use the MindCloud API key and Pop Culture Happy Hour Podcast connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Recent Episodes

Retrieves recent podcast episodes from Pop Culture Happy Hour Podcast.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/popCultureHappyHourPodcast/actions/list-recent-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/popCultureHappyHourPodcast/actions/list-recent-episodes/run', {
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
      "description": "string",
      "duration": 1,
      "enclosure": {},
      "encoded": "string",
      "episodeType": "string",
      "explicit": "string",
      "guid": "string",
      "image": {},
      "link": "https://example.com",
      "pubDate": "2026-05-07T12:00:00.000Z",
      "thumbnail": {},
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Recent Episodes action reference](actions/list-recent-episodes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/popCultureHappyHourPodcast/latest/actions/list-recent-episodes).
