# Datagma Universal API Examples

These examples use the MindCloud API key and Datagma connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Credit

Retrieves account credit details from Datagma.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datagma/actions/get-credit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datagma/actions/get-credit/run', {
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
      "id": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Credit action reference](actions/get-credit.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/datagma/latest/actions/get-credit).
