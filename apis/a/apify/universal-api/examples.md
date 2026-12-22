# Apify Universal API Examples

These examples use the MindCloud API key and Apify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Private User Data

Retrieves private user data from Apify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apify/actions/get-private-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apify/actions/get-private-user-data/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get Private User Data action reference](actions/get-private-user-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/apify/latest/actions/get-private-user-data).
