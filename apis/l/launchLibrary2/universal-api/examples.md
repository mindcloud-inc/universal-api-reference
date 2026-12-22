# Launch Library 2 Universal API Examples

These examples use the MindCloud API key and Launch Library 2 connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Agency



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/get-agency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "121"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/get-agency/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "121"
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
      "abbrev": "string",
      "country": [
        {}
      ],
      "description": "string",
      "featured": true,
      "founding_year": 1,
      "id": 1,
      "name": "Ava Chen",
      "type": {
        "name": "Ava Chen"
      },
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Get Agency action reference](actions/get-agency.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/launchLibrary2/latest/actions/get-agency).
