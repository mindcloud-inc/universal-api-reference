# Ron Swanson Quotes Universal API Examples

These examples use the MindCloud API key and Ron Swanson Quotes connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Quotes

Retrieves multiple Ron Swanson quotes.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ronSwansonQuotes/actions/get-quotes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "count": "2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ronSwansonQuotes/actions/get-quotes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "count": "2"
    }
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
      "quote": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Quotes action reference](actions/get-quotes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ronSwansonQuotes/latest/actions/get-quotes).
