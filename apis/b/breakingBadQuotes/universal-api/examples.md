# Breaking Bad Quotes Universal API Examples

These examples use the MindCloud API key and Breaking Bad Quotes connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Random Quote



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/breakingBadQuotes/actions/get-random-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/breakingBadQuotes/actions/get-random-quote/run', {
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
      "quote": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Random Quote action reference](actions/get-random-quote.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/breakingBadQuotes/latest/actions/get-random-quote).
