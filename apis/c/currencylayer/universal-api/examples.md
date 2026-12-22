# Currencylayer Universal API Examples

These examples use the MindCloud API key and Currencylayer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Supported Currencies

Retrieves supported currencies from Currencylayer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/list-supported-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/list-supported-currencies/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [List Supported Currencies action reference](actions/list-supported-currencies.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/currencylayer/latest/actions/list-supported-currencies).
