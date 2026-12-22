# Cloudmersive Security Universal API Examples

These examples use the MindCloud API key and Cloudmersive Security connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check IP Bot Status

Checks an IP address for bot threats in Cloudmersive Security.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/check-ip-bot-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ipAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/check-ip-bot-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ipAddress": "string"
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
      "IsBot": true
    }
  ],
  "meta": {}
}
```

See the full [Check IP Bot Status action reference](actions/check-ip-bot-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloudmersiveSecurity/latest/actions/check-ip-bot-status).
