# Money Talks News Universal API Examples

These examples use the MindCloud API key and Money Talks News connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Site Feed Items



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moneyTalksNews/actions/list-site-feed-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moneyTalksNews/actions/list-site-feed-items/run', {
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
      "description": "string",
      "guid": "string",
      "link": "https://example.com",
      "pubDate": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Site Feed Items action reference](actions/list-site-feed-items.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/moneyTalksNews/latest/actions/list-site-feed-items).
