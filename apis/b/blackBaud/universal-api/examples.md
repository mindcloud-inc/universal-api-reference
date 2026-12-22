# BlackBaud Universal API Examples

These examples use the MindCloud API key and BlackBaud connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Execute Ad-hoc Query Inline



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/execute-ad-hoc-query-inline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query_view_id": "string",
    "select_fields[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/execute-ad-hoc-query-inline/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query_view_id": "string",
      "select_fields[]": ["string"]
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

See the full [Execute Ad-hoc Query Inline action reference](actions/execute-ad-hoc-query-inline.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blackBaud/latest/actions/execute-ad-hoc-query-inline).
