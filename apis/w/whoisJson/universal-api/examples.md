# WhoisJson Universal API Examples

These examples use the MindCloud API key and WhoisJson connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Whois Data

Retrieves WHOIS data for a domain from WhoisJson.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whoisJson/actions/get-whois-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whoisJson/actions/get-whois-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "example.com"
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
      "changed": "2026-05-07T12:00:00.000Z",
      "created": "2026-05-07T12:00:00.000Z",
      "expires": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "nameserver": [
        "Ava Chen"
      ],
      "registered": true,
      "registrar": {
        "name": "Ava Chen",
        "url": "https://example.com"
      },
      "status": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Whois Data action reference](actions/get-whois-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/whoisJson/latest/actions/get-whois-data).
