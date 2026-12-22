# AddressZen Universal API Examples

These examples use the MindCloud API key and AddressZen connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Email Validation

Retrieves email validation details from AddressZen.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addressZen/actions/email-validation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "test@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addressZen/actions/email-validation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "test@example.com"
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
      "catchall": true,
      "deliverable": true,
      "disposable": true,
      "free": true,
      "result": "string",
      "role": true,
      "suggestions": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Email Validation action reference](actions/email-validation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/addressZen/latest/actions/email-validation).
