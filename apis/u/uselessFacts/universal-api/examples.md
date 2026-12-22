# Useless Facts Universal API Examples

These examples use the MindCloud API key and Useless Facts connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Fetch Random Useless Fact



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uselessFacts/actions/fetch-random-useless-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uselessFacts/actions/fetch-random-useless-fact/run', {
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
      "id": "string",
      "language": "string",
      "permalink": "https://example.com",
      "source": "string",
      "source_url": "https://example.com",
      "text": "string"
    }
  ],
  "meta": {}
}
```

See the full [Fetch Random Useless Fact action reference](actions/fetch-random-useless-fact.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uselessFacts/latest/actions/fetch-random-useless-fact).
