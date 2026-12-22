# WordsAPI Universal API Examples

These examples use the MindCloud API key and WordsAPI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Word

Retrieves full details for a word from WordsAPI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wordsAPI/actions/get-word/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "word": "soliloquy"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wordsAPI/actions/get-word/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "word": "soliloquy"
    }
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

See the full [Get Word action reference](actions/get-word.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wordsAPI/latest/actions/get-word).
