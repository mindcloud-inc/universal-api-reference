# CurrencyAPI Universal API Examples

These examples use the MindCloud API key and CurrencyAPI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get API Status

Retrieves current API quota status from CurrencyAPI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currencyAPI/actions/get-api-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currencyAPI/actions/get-api-status/run', {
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
      "accountId": 1,
      "quotas": {}
    }
  ],
  "meta": {}
}
```

See the full [Get API Status action reference](actions/get-api-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/currencyAPI/latest/actions/get-api-status).
