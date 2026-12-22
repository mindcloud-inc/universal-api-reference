# gyfti Universal API Examples

These examples use the MindCloud API key and gyfti connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Verify Credentials

Verifies gyfti API credentials with an access token.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/verify-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/verify-credentials/run', {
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
  "data": [
    {
      "state": "string",
      "user": {
        "_id": "string",
        "Company": "string",
        "Role": "string",
        "Status": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Verify Credentials action reference](actions/verify-credentials.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gyfti/latest/actions/verify-credentials).

## Add Contact to Email Campaign

Adds a contact to an email campaign in gyfti.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/add-contact-to-email-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign": "string",
    "contactEmail": "ava@example.com",
    "contactFirstname": "Ava",
    "contactLastname": "Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/add-contact-to-email-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaign": "string",
      "contactEmail": "ava@example.com",
      "contactFirstname": "Ava",
      "contactLastname": "Chen"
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
      "response": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Contact to Email Campaign action reference](actions/add-contact-to-email-campaign.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gyfti/latest/actions/add-contact-to-email-campaign).
