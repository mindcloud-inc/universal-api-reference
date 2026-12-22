# Companies House Universal API Examples

These examples use the MindCloud API key and Companies House connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Company Profile

Retrieves a company profile from Companies House.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyNumber": "00000006"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyNumber": "00000006"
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
      "accounts": {},
      "can_file": true,
      "company_name": "Ava Chen",
      "company_number": "string",
      "company_status": "string",
      "confirmation_statement": {},
      "date_of_creation": "string",
      "etag": "string",
      "has_been_liquidated": true,
      "has_charges": true,
      "has_insolvency_history": true,
      "has_super_secure_pscs": true,
      "jurisdiction": "string",
      "links": {},
      "registered_office_address": {},
      "sic_codes": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Company Profile action reference](actions/get-company-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/companiesHouse/latest/actions/get-company-profile).
