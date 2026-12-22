# OpenPLZ Universal API Examples

These examples use the MindCloud API key and OpenPLZ connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Full Text Search Austria



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/full-text-search-austria/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchTerm": "Wien Stephansplatz"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/full-text-search-austria/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchTerm": "Wien Stephansplatz"
    },
    limit: 25,
    offset: 0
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
      "district": {},
      "federalProvince": {},
      "key": "string",
      "locality": "string",
      "municipality": {},
      "name": "Ava Chen",
      "postalCode": "string"
    }
  ],
  "meta": {}
}
```

See the full [Full Text Search Austria action reference](actions/full-text-search-austria.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openPLZ/latest/actions/full-text-search-austria).
