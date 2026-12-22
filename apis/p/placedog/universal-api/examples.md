# Placedog Universal API Examples

These examples use the MindCloud API key and Placedog connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Images

Retrieves available Placedog image IDs and attribution details.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placedog/actions/list-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/placedog/actions/list-images/run', {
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
      "attributionName": "Ava Chen",
      "attributionUrl": "https://example.com",
      "id": 1,
      "placeholderUrl": "https://example.com",
      "sampleImageUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Images action reference](actions/list-images.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/placedog/latest/actions/list-images).
