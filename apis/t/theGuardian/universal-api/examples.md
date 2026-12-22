# The Guardian Universal API Examples

These examples use the MindCloud API key and The Guardian connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Editions

Finds matching editions in The Guardian.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-editions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-editions/run', {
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
      "apiUrl": "https://example.com",
      "edition": "string",
      "id": "string",
      "path": "string",
      "webTitle": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Editions action reference](actions/list-editions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/theGuardian/latest/actions/list-editions).
