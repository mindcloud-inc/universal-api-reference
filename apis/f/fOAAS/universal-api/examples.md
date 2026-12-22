# FOAAS Universal API Examples

These examples use the MindCloud API key and FOAAS connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Asshole



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fOAAS/actions/asshole/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fOAAS/actions/asshole/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string"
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
      "message": "string",
      "subtitle": "string"
    }
  ],
  "meta": {}
}
```

See the full [Asshole action reference](actions/asshole.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fOAAS/latest/actions/asshole).
