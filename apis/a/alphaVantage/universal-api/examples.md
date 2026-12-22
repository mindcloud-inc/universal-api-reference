# Alpha Vantage Universal API Examples

These examples use the MindCloud API key and Alpha Vantage connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Symbols

Finds symbols in Alpha Vantage by keywords.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/search-symbols/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keywords": "e.g. tesco"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/search-symbols/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keywords": "e.g. tesco"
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
      "Information": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Symbols action reference](actions/search-symbols.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/alphaVantage/latest/actions/search-symbols).
