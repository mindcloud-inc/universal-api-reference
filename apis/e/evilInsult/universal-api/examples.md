# Evil Insult Universal API Examples

These examples use the MindCloud API key and Evil Insult connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate Insult (JSON)



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evilInsult/actions/generate-insult-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evilInsult/actions/generate-insult-json/run', {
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
      "active": "string",
      "comment": "string",
      "created": "string",
      "createdby": "string",
      "insult": "string",
      "language": "string",
      "number": "string",
      "shown": "string"
    }
  ],
  "meta": {}
}
```

See the full [Generate Insult (JSON) action reference](actions/generate-insult-json.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/evilInsult/latest/actions/generate-insult-json).
