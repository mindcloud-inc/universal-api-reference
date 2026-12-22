# Implisense Universal API Examples

These examples use the MindCloud API key and Implisense connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Lookup Companies

Finds companies in Implisense API by known attributes.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/lookup-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/lookup-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
      "active": true,
      "city": "string",
      "id": "string",
      "name": "Ava Chen",
      "profile": "string",
      "street": "string",
      "url": "https://example.com",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

See the full [Lookup Companies action reference](actions/lookup-companies.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/implisenseAPI/latest/actions/lookup-companies).
