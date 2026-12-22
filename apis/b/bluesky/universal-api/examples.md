# Bluesky Universal API Examples

These examples use the MindCloud API key and Bluesky connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Session

Retrieves the current Bluesky session details.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-session/run', {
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
      "active": true,
      "did": "string",
      "didDoc": {},
      "email": "ava@example.com",
      "emailAuthFactor": true,
      "emailConfirmed": true,
      "handle": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Session action reference](actions/get-session.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bluesky/latest/actions/get-session).
