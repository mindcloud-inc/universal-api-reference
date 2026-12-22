# AeroLeads Universal API Examples

These examples use the MindCloud API key and AeroLeads connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Company Email



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-company-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "John",
    "lastName": "Doe",
    "company": "Acme Inc"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-company-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstName": "John",
      "lastName": "Doe",
      "company": "Acme Inc"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Get Company Email action reference](actions/get-company-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aeroLeads/latest/actions/get-company-email).
