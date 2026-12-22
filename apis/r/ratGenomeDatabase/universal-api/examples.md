# Rat Genome Database Universal API Examples

These examples use the MindCloud API key and Rat Genome Database connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Species Types



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-species-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-species-types/run', {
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

See the full [Get Species Types action reference](actions/get-species-types.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ratGenomeDatabase/latest/actions/get-species-types).
