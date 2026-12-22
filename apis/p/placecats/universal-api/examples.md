# Placecats Universal API Examples

These examples use the MindCloud API key and Placecats connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Grayscale Cat Placeholder



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placecats/actions/get-grayscale-cat-placeholder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "width": 1,
    "height": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/placecats/actions/get-grayscale-cat-placeholder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "width": 1,
      "height": 1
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
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Grayscale Cat Placeholder action reference](actions/get-grayscale-cat-placeholder.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/placecats/latest/actions/get-grayscale-cat-placeholder).
