# Xkcd Universal API Examples

These examples use the MindCloud API key and Xkcd connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Atom Feed

Retrieves the Atom comic feed from Xkcd.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-atom-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-atom-feed/run', {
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
      "entry": [
        {}
      ],
      "id": "string",
      "link": "https://example.com",
      "summary": "string",
      "title": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Atom Feed action reference](actions/get-atom-feed.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/xkcd/latest/actions/get-atom-feed).
