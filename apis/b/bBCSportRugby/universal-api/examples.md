# BBC Sport - Rugby Universal API Examples

These examples use the MindCloud API key and BBC Sport - Rugby connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Bath Rugby Headlines

Retrieves Bath rugby headlines from BBC Sport - Rugby.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bBCSportRugby/actions/list-bath-rugby-headlines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bBCSportRugby/actions/list-bath-rugby-headlines/run', {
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
      "description": {},
      "guid": "string",
      "link": "https://example.com",
      "pubDate": "2026-05-07T12:00:00.000Z",
      "title": {}
    }
  ],
  "meta": {}
}
```

See the full [List Bath Rugby Headlines action reference](actions/list-bath-rugby-headlines.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bBCSportRugby/latest/actions/list-bath-rugby-headlines).
