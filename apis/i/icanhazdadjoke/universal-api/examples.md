# icanhazdadjoke Universal API Examples

These examples use the MindCloud API key and icanhazdadjoke connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Fetch Dad Joke

Retrieves a specific dad joke from icanhazdadjoke.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/icanhazdadjoke/actions/fetch-dad-joke/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jokeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/icanhazdadjoke/actions/fetch-dad-joke/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jokeId": "string"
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
      "id": "string",
      "joke": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Fetch Dad Joke action reference](actions/fetch-dad-joke.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/icanhazdadjoke/latest/actions/fetch-dad-joke).
