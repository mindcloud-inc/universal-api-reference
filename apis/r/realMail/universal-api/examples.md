# RealMail Universal API Examples

These examples use the MindCloud API key and RealMail connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate Email

Validates an email address with RealMail.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realMail/actions/validate-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "email@domain.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/realMail/actions/validate-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "email@domain.com"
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
      "email": "ava@example.com",
      "free_email_provider": true,
      "has_active_website": true,
      "is_disposable": true,
      "is_suspected_role": true,
      "mx_found": true,
      "reason_code": "string",
      "reason_message": "string",
      "remaining_validations": 1,
      "suggestion": "string",
      "valid": true,
      "valid_email_format": true
    }
  ],
  "meta": {}
}
```

See the full [Validate Email action reference](actions/validate-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/realMail/latest/actions/validate-email).
