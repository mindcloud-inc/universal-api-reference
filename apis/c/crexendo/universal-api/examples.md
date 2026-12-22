# Crexendo Universal API Examples

These examples use the MindCloud API key and Crexendo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Domains

Retrieves domains from Crexendo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/list-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/list-domains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "count-users-configured": 1,
      "description": "string",
      "domain": "string",
      "domain-type": "string",
      "reseller": "string",
      "time-zone": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Domains action reference](actions/list-domains.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/crexendo/latest/actions/list-domains).
