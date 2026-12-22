# Modern Treasury Universal API Examples

These examples use the MindCloud API key and Modern Treasury connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Internal Accounts

Retrieves internal accounts from Modern Treasury.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-internal-accounts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-internal-accounts/run', {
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
      "accountCapabilities": {},
      "accountDetails": [
        {}
      ],
      "accountType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "liveMode": true,
      "name": "Ava Chen",
      "object": "string",
      "partyAddress": {},
      "partyName": "Ava Chen",
      "partyType": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [List Internal Accounts action reference](actions/list-internal-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/modernTreasury/latest/actions/list-internal-accounts).
