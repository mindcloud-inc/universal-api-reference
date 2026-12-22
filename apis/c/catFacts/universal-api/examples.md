# Cat Facts Universal API Examples

These examples use the MindCloud API key and Cat Facts connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Random Fact



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/catFacts/actions/get-random-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/catFacts/actions/get-random-fact/run', {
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
      "fact": "string",
      "length": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Random Fact action reference](actions/get-random-fact.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/catFacts/latest/actions/get-random-fact).
