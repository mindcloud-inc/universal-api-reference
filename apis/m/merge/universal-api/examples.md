# Merge Universal API Examples

These examples use the MindCloud API key and Merge connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List HRIS Linked Accounts



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merge/actions/list-hris-linked-accounts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merge/actions/list-hris-linked-accounts/run', {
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
      "next": {},
      "previous": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List HRIS Linked Accounts action reference](actions/list-hris-linked-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/merge/latest/actions/list-hris-linked-accounts).
