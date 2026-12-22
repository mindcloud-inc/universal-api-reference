# Abstract VAT Validator Universal API Examples

These examples use the MindCloud API key and Abstract VAT Validator connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate VAT Number

Validates a VAT number and returns company details from Abstract VAT Validator.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abstractVATValidator/actions/validate-vat-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vat_number": "SE556656688001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abstractVATValidator/actions/validate-vat-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vat_number": "SE556656688001"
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
      "company": {
        "address": "string",
        "name": "Ava Chen"
      },
      "country": {
        "code": "string",
        "name": "Ava Chen"
      },
      "valid": true,
      "vat_number": "string"
    }
  ],
  "meta": {}
}
```

See the full [Validate VAT Number action reference](actions/validate-vat-number.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/abstractVATValidator/latest/actions/validate-vat-number).
