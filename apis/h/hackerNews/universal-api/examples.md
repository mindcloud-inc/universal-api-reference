# Hacker News Universal API Examples

These examples use the MindCloud API key and Hacker News connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Max Item ID

Retrieves the maximum item ID from Hacker News.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-max-item-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-max-item-id/run', {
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
      "value": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Max Item ID action reference](actions/get-max-item-id.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hackerNews/latest/actions/get-max-item-id).
