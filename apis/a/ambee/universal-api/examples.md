# Ambee Universal API Examples

These examples use the MindCloud API key and Ambee connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Geocode By Place

Retrieves location coordinates in Ambee by place name.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ambee/actions/geocode-by-place/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "place": "new york"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ambee/actions/geocode-by-place/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "place": "new york"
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

See the full [Geocode By Place action reference](actions/geocode-by-place.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ambee/latest/actions/geocode-by-place).
