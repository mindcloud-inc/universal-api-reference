# Lusha Connect Universal API Examples

These examples use the MindCloud API key and Lusha Connect connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Usage

Retrieves account usage statistics from Lusha Connect.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lushaConnect/actions/get-account-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lushaConnect/actions/get-account-usage/run', {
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
      "usage": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Account Usage action reference](actions/get-account-usage.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lushaConnect/latest/actions/get-account-usage).
