# RandomFox Universal API Examples

These examples use the MindCloud API key and RandomFox connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Random Fox



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-fox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-fox/run', {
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
      "image": "string",
      "link": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Get Random Fox action reference](actions/get-random-fox.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/randomFox/latest/actions/get-random-fox).
