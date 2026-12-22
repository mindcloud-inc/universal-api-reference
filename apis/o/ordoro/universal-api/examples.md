# Ordoro Universal API Examples

These examples use the MindCloud API key and Ordoro connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Authentication Status

Retrieves the authentication status from Ordoro.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/check-authentication-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/check-authentication-status/run', {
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
      "id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check Authentication Status action reference](actions/check-authentication-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ordoro/latest/actions/check-authentication-status).
