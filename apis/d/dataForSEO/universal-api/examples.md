# DataForSEO Universal API Examples

These examples use the MindCloud API key and DataForSEO connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Bulk Keyword Difficulty

Retrieves bulk keyword difficulty from DataForSEO.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-bulk-keyword-difficulty/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keywords[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-bulk-keyword-difficulty/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keywords[]": ["string"]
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
      "keyword": "string",
      "keywordDifficulty": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Bulk Keyword Difficulty action reference](actions/get-bulk-keyword-difficulty.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataForSEO/latest/actions/get-bulk-keyword-difficulty).
