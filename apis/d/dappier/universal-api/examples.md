# Dappier Universal API Examples

These examples use the MindCloud API key and Dappier connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Real Time Data

Retrieves a real-time AI search response from Dappier.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dappier/actions/search-real-time-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "aiModelId": "am_01j06ytn18ejftedz6dyhz2b15",
    "query": "What is the weather in Austin today?"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dappier/actions/search-real-time-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "aiModelId": "am_01j06ytn18ejftedz6dyhz2b15",
      "query": "What is the weather in Austin today?"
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

See the full [Search Real Time Data action reference](actions/search-real-time-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dappier/latest/actions/search-real-time-data).
