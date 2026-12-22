# eCFR Universal API Examples

These examples use the MindCloud API key and eCFR connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Titles

Retrieves a list of titles from eCFR.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/list-titles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/list-titles/run', {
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
      "meta": {},
      "titles": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Titles action reference](actions/list-titles.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eCFR/latest/actions/list-titles).
