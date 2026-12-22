# PoetryDB Universal API Examples

These examples use the MindCloud API key and PoetryDB connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Poems by Author



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poetryDB/actions/get-poems-by-author/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "author": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poetryDB/actions/get-poems-by-author/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "author": "string"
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
      "linecount": "string",
      "lines": [
        "string"
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Poems by Author action reference](actions/get-poems-by-author.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/poetryDB/latest/actions/get-poems-by-author).
