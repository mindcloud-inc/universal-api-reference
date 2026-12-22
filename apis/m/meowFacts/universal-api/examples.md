# Meow Facts Universal API Examples

These examples use the MindCloud API key and Meow Facts connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get cat facts



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meowFacts/actions/get-cat-facts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meowFacts/actions/get-cat-facts/run', {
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
      "data": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get cat facts action reference](actions/get-cat-facts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/meowFacts/latest/actions/get-cat-facts).
