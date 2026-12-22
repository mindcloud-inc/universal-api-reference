# Abstract IP Intelligence Universal API Examples

These examples use the MindCloud API key and Abstract IP Intelligence connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get IP Intelligence

Retrieves IP intelligence from Abstract IP Intelligence.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abstractIPIntelligence/actions/get-ip-intelligence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abstractIPIntelligence/actions/get-ip-intelligence/run', {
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
      "asn": {},
      "company": {},
      "currency": {},
      "domains": {},
      "flag": {},
      "ip_address": "string",
      "location": {},
      "security": {},
      "timezone": {}
    }
  ],
  "meta": {}
}
```

See the full [Get IP Intelligence action reference](actions/get-ip-intelligence.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/abstractIPIntelligence/latest/actions/get-ip-intelligence).
