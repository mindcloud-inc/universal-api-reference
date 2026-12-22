# ValidEmail Universal API Examples

These examples use the MindCloud API key and ValidEmail connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Verify Email

Verifies an email address with ValidEmail.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/validEmail/actions/verify-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "name@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/validEmail/actions/verify-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "name@example.com"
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
      "AcceptAll": true,
      "Disposable": true,
      "Domain": "string",
      "Email": "ava@example.com",
      "EmailAdditionalInfo": [
        {}
      ],
      "Free": true,
      "IsValid": true,
      "MXRecord": "string",
      "Reason": "string",
      "Role": true,
      "Score": 1,
      "State": "string",
      "Tag": true
    }
  ],
  "meta": {}
}
```

See the full [Verify Email action reference](actions/verify-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/validEmail/latest/actions/verify-email).
