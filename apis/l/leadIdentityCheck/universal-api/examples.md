# Lead Identity Check Universal API Examples

These examples use the MindCloud API key and Lead Identity Check connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Authenticate Connection



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadIdentityCheck/actions/authenticate-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadIdentityCheck/actions/authenticate-connection/run', {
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
      "email": "ava@example.com"
    }
  ],
  "meta": {}
}
```

See the full [Authenticate Connection action reference](actions/authenticate-connection.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/leadIdentityCheck/latest/actions/authenticate-connection).
