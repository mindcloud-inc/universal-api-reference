# MailboxValidator Universal API Examples

These examples use the MindCloud API key and MailboxValidator connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Free Email Provider



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailboxValidator/actions/check-free-email-provider/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailboxValidator/actions/check-free-email-provider/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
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
      "creditsAvailable": 1,
      "emailAddress": "ava@example.com",
      "isFree": true
    }
  ],
  "meta": {}
}
```

See the full [Check Free Email Provider action reference](actions/check-free-email-provider.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mailboxValidator/latest/actions/check-free-email-provider).
