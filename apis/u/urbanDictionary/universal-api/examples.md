# Urban Dictionary Universal API Examples

These examples use the MindCloud API key and Urban Dictionary connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Look Up Definitions



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urbanDictionary/actions/look-up-definitions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "e.g., yeet"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/urbanDictionary/actions/look-up-definitions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "e.g., yeet"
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
      "author": "string",
      "current_vote": "string",
      "defid": 1,
      "definition": "string",
      "example": "string",
      "permalink": "https://example.com",
      "sound_urls": [
        "https://example.com"
      ],
      "thumbs_down": 1,
      "thumbs_up": 1,
      "word": "string",
      "written_on": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [Look Up Definitions action reference](actions/look-up-definitions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/urbanDictionary/latest/actions/look-up-definitions).
