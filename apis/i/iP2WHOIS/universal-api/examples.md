# IP2WHOIS Universal API Examples

These examples use the MindCloud API key and IP2WHOIS connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Lookup Domain WHOIS

Retrieves domain WHOIS details from IP2WHOIS.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2WHOIS/actions/lookup-domain-whois/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iP2WHOIS/actions/lookup-domain-whois/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "example.com"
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
      "admin": {
        "city": "string",
        "country": "string",
        "email": "ava@example.com",
        "fax": "string",
        "name": "Ava Chen",
        "organization": "string",
        "phone": "string",
        "region": "string",
        "streetAddress": "string",
        "zipCode": "string"
      },
      "billing": {
        "city": "string",
        "country": "string",
        "email": "ava@example.com",
        "fax": "string",
        "name": "Ava Chen",
        "organization": "string",
        "phone": "string",
        "region": "string",
        "streetAddress": "string",
        "zipCode": "string"
      },
      "createDate": "2026-05-07T12:00:00.000Z",
      "domain": "string",
      "domainAge": 1,
      "domainId": "string",
      "expireDate": "2026-05-07T12:00:00.000Z",
      "nameservers": [
        "Ava Chen"
      ],
      "registrant": {
        "city": "string",
        "country": "string",
        "email": "ava@example.com",
        "fax": "string",
        "name": "Ava Chen",
        "organization": "string",
        "phone": "string",
        "region": "string",
        "streetAddress": "string",
        "zipCode": "string"
      },
      "registrar": {
        "ianaId": "string",
        "name": "Ava Chen",
        "url": "https://example.com"
      },
      "status": "string",
      "tech": {
        "city": "string",
        "country": "string",
        "email": "ava@example.com",
        "fax": "string",
        "name": "Ava Chen",
        "organization": "string",
        "phone": "string",
        "region": "string",
        "streetAddress": "string",
        "zipCode": "string"
      },
      "updateDate": "2026-05-07T12:00:00.000Z",
      "whoisServer": "string"
    }
  ],
  "meta": {}
}
```

See the full [Lookup Domain WHOIS action reference](actions/lookup-domain-whois.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iP2WHOIS/latest/actions/lookup-domain-whois).
