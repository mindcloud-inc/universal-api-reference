# Email Domain Checker Universal API Examples

These examples use the MindCloud API key and Email Domain Checker connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Domain



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailDomainChecker/actions/check-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "mightora.io"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailDomainChecker/actions/check-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "mightora.io"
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
      "email_delivered_to": "ava@example.com",
      "email_delivered_to_array": [
        "ava@example.com"
      ],
      "message": "string",
      "message_from_developer": "string",
      "more_info": "https://example.com",
      "valid_email_domain": true
    }
  ],
  "meta": {}
}
```

See the full [Check Domain action reference](actions/check-domain.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/emailDomainChecker/latest/actions/check-domain).
