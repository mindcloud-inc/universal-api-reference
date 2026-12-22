# BBC Sport - Football Universal API Examples

These examples use the MindCloud API key and BBC Sport - Football connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Football Africa Articles



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bBCSportFootball/actions/list-football-africa-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bBCSportFootball/actions/list-football-africa-articles/run', {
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
      "guid": "string",
      "link": "https://example.com",
      "publishedAt": "string",
      "thumbnailUrl": "https://example.com",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Football Africa Articles action reference](actions/list-football-africa-articles.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bBCSportFootball/latest/actions/list-football-africa-articles).
