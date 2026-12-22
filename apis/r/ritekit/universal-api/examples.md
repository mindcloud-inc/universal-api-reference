# Ritekit Universal API Examples

These examples use the MindCloud API key and Ritekit connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Trending Hashtags

Retrieves trending hashtags from Ritekit.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/list-trending-hashtags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/list-trending-hashtags/run', {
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
      "code": 1,
      "message": "string",
      "result": true,
      "tags": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Trending Hashtags action reference](actions/list-trending-hashtags.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ritekit/latest/actions/list-trending-hashtags).
