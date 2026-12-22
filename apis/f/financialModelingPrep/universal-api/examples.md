# Financial Modeling Prep Universal API Examples

These examples use the MindCloud API key and Financial Modeling Prep connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Stock Symbols

Finds stock symbols in Financial Modeling Prep by search query.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/search-stock-symbols/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "AAPL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/search-stock-symbols/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "AAPL"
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
      "currency": "string",
      "exchange": "string",
      "exchangeFullName": "Ava Chen",
      "name": "Ava Chen",
      "symbol": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Stock Symbols action reference](actions/search-stock-symbols.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/financialModelingPrep/latest/actions/search-stock-symbols).
