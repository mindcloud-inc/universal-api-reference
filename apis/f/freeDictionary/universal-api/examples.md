# Free Dictionary Universal API Examples

These examples use the MindCloud API key and Free Dictionary connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Word Entries



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freeDictionary/actions/get-word-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language": "string",
    "word": "example: hello"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freeDictionary/actions/get-word-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language": "string",
      "word": "example: hello"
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
      "license": {},
      "meanings": [
        {}
      ],
      "origin": "string",
      "phonetic": "string",
      "phonetics": [
        {}
      ],
      "sourceUrls": [
        "https://example.com"
      ],
      "word": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Word Entries action reference](actions/get-word-entries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/freeDictionary/latest/actions/get-word-entries).
