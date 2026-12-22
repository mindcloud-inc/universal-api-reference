# Orderry Universal API Examples

These examples use the MindCloud API key and Orderry connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Company Settings



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderry/actions/get-company-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderry/actions/get-company-settings/run', {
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
      "success": true,
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Company Settings action reference](actions/get-company-settings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/orderry/latest/actions/get-company-settings).
