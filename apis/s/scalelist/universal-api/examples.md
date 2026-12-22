# Scalelist Universal API Examples

These examples use the MindCloud API key and Scalelist connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Find Email

Finds a contact email in Scalelist.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-email/run', {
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
      "_id": "string",
      "companyDomain": "string",
      "email": "ava@example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Find Email action reference](actions/find-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scalelist/latest/actions/find-email).
