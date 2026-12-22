# Tophhie Cloud Universal API Examples

These examples use the MindCloud API key and Tophhie Cloud connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check IP



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/check-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/check-ip/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "string"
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
      "ipVersion": 1,
      "mapsUrl": {},
      "metadata": {},
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check IP action reference](actions/check-ip.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tophhieCloud/latest/actions/check-ip).
