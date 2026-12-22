# Official Joke API Universal API Examples

These examples use the MindCloud API key and Official Joke API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Joke by ID



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officialJokeAPI/actions/get-joke-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officialJokeAPI/actions/get-joke-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
      "id": 1,
      "punchline": "string",
      "setup": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Joke by ID action reference](actions/get-joke-by-id.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/officialJokeAPI/latest/actions/get-joke-by-id).
