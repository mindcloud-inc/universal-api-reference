# Wayback Machine Universal API Examples

These examples use the MindCloud API key and Wayback Machine connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check URL Availability

Retrieves archived snapshot availability for a URL in Wayback Machine.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waybackMachine/actions/check-url-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waybackMachine/actions/check-url-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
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
      "archived_snapshots": {},
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Check URL Availability action reference](actions/check-url-availability.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/waybackMachine/latest/actions/check-url-availability).
