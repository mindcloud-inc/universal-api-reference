# API Labz Universal API Examples

These examples use the MindCloud API key and API Labz connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Email Validator

Validates an email address with API Labz.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/email-validator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/email-validator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "ava@example.com"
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
      "autocorrect": "string",
      "deliverability": "string",
      "email": "ava@example.com",
      "isCatchallEmail": {
        "text": "ava@example.com",
        "value": true
      },
      "isDisposableEmail": {
        "text": "ava@example.com",
        "value": true
      },
      "isFreeEmail": {
        "text": "ava@example.com",
        "value": true
      },
      "isMxFound": {
        "text": "string",
        "value": true
      },
      "isRoleEmail": {
        "text": "ava@example.com",
        "value": true
      },
      "isSmtpValid": {
        "text": "string",
        "value": true
      },
      "isValidFormat": {
        "text": "string",
        "value": true
      },
      "qualityScore": "string"
    }
  ],
  "meta": {}
}
```

See the full [Email Validator action reference](actions/email-validator.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aPILabz/latest/actions/email-validator).
