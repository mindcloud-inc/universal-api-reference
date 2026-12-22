# Loqate Universal API Examples

These examples use the MindCloud API key and Loqate connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Find Addresses

Finds addresses in Loqate by search text.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/find-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Loqate"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/find-addresses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Loqate"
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
      "description": "string",
      "highlight": "string",
      "id": "string",
      "text": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Find Addresses action reference](actions/find-addresses.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/loqate/latest/actions/find-addresses).
