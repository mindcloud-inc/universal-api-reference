# Windsor.ai Universal API Examples

These examples use the MindCloud API key and Windsor.ai connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Co-User Linked Accounts

Retrieves co-user linked accounts from Windsor.ai.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/windsorai/actions/list-co-user-linked-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/windsorai/actions/list-co-user-linked-accounts/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [List Co-User Linked Accounts action reference](actions/list-co-user-linked-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/windsorai/latest/actions/list-co-user-linked-accounts).
