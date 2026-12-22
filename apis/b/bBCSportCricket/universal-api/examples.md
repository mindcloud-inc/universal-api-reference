# BBC Sport - Cricket Universal API Examples

These examples use the MindCloud API key and BBC Sport - Cricket connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Cricket Headlines

Retrieves latest BBC Sport cricket headlines.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bBCSportCricket/actions/list-cricket-headlines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bBCSportCricket/actions/list-cricket-headlines/run', {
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
      "id": "string",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Cricket Headlines action reference](actions/list-cricket-headlines.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bBCSportCricket/latest/actions/list-cricket-headlines).
