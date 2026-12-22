# Logo.dev Universal API Examples

These examples use the MindCloud API key and Logo.dev connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Company Domains

Finds company domains in Logo.dev.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logodev/actions/search-company-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logodev/actions/search-company-domains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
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
      "domain": "string",
      "logo_url": "https://example.com",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Search Company Domains action reference](actions/search-company-domains.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/logodev/latest/actions/search-company-domains).
