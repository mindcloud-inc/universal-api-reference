# OpenRegister Universal API Examples

These examples use the MindCloud API key and OpenRegister connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Advanced Company Search

Finds companies in OpenRegister using advanced filters.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/advanced-company-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/advanced-company-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
      "pagination": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Advanced Company Search action reference](actions/advanced-company-search.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openRegister/latest/actions/advanced-company-search).
