# Finage Universal API Examples

These examples use the MindCloud API key and Finage connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Market Status

Retrieves market status from Finage.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finage/actions/get-market-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finage/actions/get-market-status/run', {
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

See the full [Get Market Status action reference](actions/get-market-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/finage/latest/actions/get-market-status).
